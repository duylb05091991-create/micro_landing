# Domain:
Daily transaction banking

## Daily transaction banking

**What it is.** This prototype’s bounded context is retail credit transfers that a customer initiates during the banking day, on domestic rails, with same-day or near-real-time posting. “Transaction banking” here means that daily transfer activity — not lending, cards, treasury, or corporate cash-management (TXB as a product line).

**In / out boundary.** In: book-to-book transfers inside VCB, interbank transfers via NAPAS, the daily volume/quantity caps that constrain those transfers, and inquiry of those transfers. Out: anything that is not a same-day domestic credit transfer initiated by the customer (see Out of scope).

**Actors and systems.** Customer (initiator); core banking (ledger); NAPAS switch (interbank rail); a daily-limit store; a transaction-history store. Fees, OTP, multi-currency, and per-rail extra caps are not specified.

**Happy path.** Customer submits a transfer for today → shared daily-limit gate passes → system routes to the internal or NAPAS rail → posting completes → history shows the result.

**Reject / fail / edge cases.** “Daily” is a **bank business day** window, not calendar midnight UTC. Limits reset and history “today” queries use that same window. A transfer submitted at 23:50 vs 00:10 may fall on different business days depending on the bank’s cut-off — both counters and history must use one shared clock.

**Why it matters for modeling.** Context and container diagrams must show one bounded context with two posting rails and shared limit/history, not four unrelated products. Sequence diagrams must use the bank business day as the time unit for limit and history, not an implicit UTC day.

# Scope:
- Internal transaction
- External transaction (NAPAS)
- Daily limit: volume, quantity
- Transaction history

## Internal transaction

**What it is.** A same-bank credit transfer (VCB → VCB). Debit of the source account and credit of the beneficiary stay inside core banking. There is no external payment switch.

**In / out boundary.** In: VCB source and VCB beneficiary, account validation, sufficient funds, the shared daily-limit gate, core two-legged posting, history write. Out: beneficiary at another bank (that is NAPAS), cards, cash, SWIFT. Internal is a **rail**, not a separate product — it consumes the same daily volume and quantity counters as NAPAS.

**Actors and systems.** Customer; core banking (account master and ledger); daily-limit store; history store. NAPAS is not a participant.

**Happy path.**

1. Customer initiates a transfer to a VCB account.
2. Validate source/beneficiary accounts and available balance.
3. Shared daily-limit gate: volume and quantity both pass; counters are reserved.
4. Core banking posts debit and credit.
5. History is written `Completed`.

**Reject / fail / edge cases.** Invalid account, closed account, or insufficient funds → reject, no posting, limits not consumed. Limit gate fail → reject before core posting. Core posting fail after reservation → release the limit reservation; history may show `Failed`. Duplicate submit of the same instruction must not post twice (see Idempotency).

**Why it matters for modeling.** Sequence diagrams for this rail must not include the NAPAS switch. They must still include the shared limit gate before core posting. The transaction boundary is inside core banking (debit+credit as one business post).

## External transaction (NAPAS)

**What it is.** An interbank credit transfer via NAPAS (Vietnam’s national payment switch). VCB debits the source account in core banking and sends the credit instruction to the beneficiary bank through the switch.

**In / out boundary.** In: VCB source, other-bank beneficiary, shared limit gate, core debit, NAPAS send/response, pending state, timeout, compensation if the switch fails after debit, history with `Pending` then `Completed` or `Failed`. Out: VCB-to-VCB (internal rail), SWIFT/international, cards. This rail **shares** the daily-limit gate with internal; it does not have a private daily budget unless product later adds an extra rail-specific cap (not specified here).

**Actors and systems.** Customer; core banking; NAPAS switch; daily-limit store; history store. Beneficiary bank is behind the switch, not called directly.

**Happy path.**

1. Customer initiates a transfer to another bank.
2. Validate account and available balance.
3. Shared daily-limit gate passes; counters reserved.
4. History written `Initiated` then `Pending`.
5. Core banking debits the source.
6. NAPAS accepts and the beneficiary bank is credited via the switch.
7. History updated `Completed`.

**Reject / fail / edge cases.** Limit or funds fail → reject, no debit, no NAPAS call. NAPAS timeout or reject **after** debit → compensation/reversal of the core debit; release or finalize the limit reservation per product rule; history `Failed`. While the switch has not answered, the transfer occupies the daily limit (intent is committed). Retry of the same instruction must not debit or increment limits again.

**Why it matters for modeling.** This rail needs extra participants (switch), a `Pending` window, timeout, and a compensation path that the internal rail does not have. Do not draw internal and NAPAS as the same sequence with a different label.

```mermaid
flowchart TD
  init[Customer initiates transfer]
  gate[Daily limit gate volume and quantity]
  route{Beneficiary bank}
  core[Core Banking debit credit]
  napas[Core debit then NAPAS switch]
  hist[Transaction history]
  init --> gate
  gate -->|fail| reject[Reject no posting]
  gate -->|pass| route
  route -->|VCB| core
  route -->|other bank| napas
  core --> hist
  napas --> hist
```

## Daily limit: volume, quantity

**What it is.** A per-subject cap for the bank business day, applied before money moves. **Volume** is the sum of amounts today. **Quantity** is the count of transactions today. Both rails consume the same pair of counters.

**In / out boundary.** In: shared gate in front of internal and NAPAS; two independent counters; reservation on pass; release on rail failure where the transfer does not complete. Out: staff-approval thresholds, fraud scores, per-rail extra caps (not specified), lifetime or monthly limits.

**Actors and systems.** Customer (subject of the cap — customer or account; the prototype requires one shared key, not two); daily-limit store; payment orchestration that calls the gate before routing; both posting rails as consumers, not owners, of the counters.

**Happy path.** Orchestration asks the gate with `(subject, businessDay, amount)`. Gate checks volume and quantity; if both pass, it atomically reserves `amount` on volume and `+1` on quantity, then the chosen rail runs.

**Reject / fail / edge cases.** The two counters are independent **AND** checks: either one can block the next transfer.

Illustrative example only (caps are not product numbers): daily volume cap 50,000,000 VND, quantity cap 10. Used so far: 48,000,000 VND across 9 transfers.

| Next transfer | Volume check | Quantity check | Result |
|---|---|---|---|
| Internal 1,000,000 VND | 48M + 1M = 49M ≤ 50M | 9 + 1 = 10 ≤ 10 | Pass |
| NAPAS 3,000,000 VND | 48M + 3M = 51M > 50M | 10 ≤ 10 | Fail on volume |
| Internal 500,000 VND after the 10th already posted | amount OK | 10 + 1 = 11 > 10 | Fail on quantity |

A 100 VND 11th transfer still fails: quantity is exhausted even if volume is almost unused. A single 50,000,001 VND first transfer fails on volume even if quantity is 0.

Check-then-post without reservation is a race: two parallel transfers can both see quantity = 9 and both pass. Reserve atomically at the gate. On rail failure, release the reservation (or keep it until a final fail — product not specified; architecture must show an explicit release/finalize step). Gate-rejected transfers must not increment counters. A NAPAS transfer still `Pending` usually **does** occupy the limit until it fails and is reversed.

**Why it matters for modeling.** Limit is one application/domain service on the command path of both `InternalTransfer` and `NAPASTransfer`, not a field inside only the NAPAS adapter. Diagrams must show the gate **before** rail choice, two fields (`usedVolume`, `usedQuantity`), and the same business-day key for both rails.

## Transaction history

**What it is.** Customer-facing inquiry of daily transfers: amount, counterpart, rail (internal vs NAPAS), timestamp, and status. It is how the customer sees what the write path did — not a second ledger.

**In / out boundary.** In: list and detail of in-scope transfers for a business day (or a date range that still belongs to this domain). Out: card authorizations, SWIFT, cash tickets, EOD settlement files, staff work queues. History is a **read model** projected from posting writes, not the system of record for balances.

**Actors and systems.** Customer (query); history store (read); payment/core/NAPAS write path (source of status changes). Core banking remains the ledger.

**Happy path.** A transfer is accepted → a history row is created `Initiated` → rail progress updates the same row → customer lists or opens it and sees the current status.

**Reject / fail / edge cases.** Status set for this prototype:

| Status | Meaning |
|---|---|
| `Initiated` | Accepted by the channel; rail not finished |
| `Pending` | NAPAS in flight (internal rail typically does not stay here) |
| `Completed` | Posted successfully |
| `Failed` | Rejected or reversed; no successful credit |

Gate-rejects may appear as `Failed` (or equivalent rejected) **without** incrementing volume/quantity. `PendingApproval` is not used — staff approval is out of scope. Many technical retries still map to **one** history row (see Idempotency).

**Why it matters for modeling.** C4/component views should separate the command (posting) from the query (history). Sequence diagrams for inquiry are reads against the history store, not a replay of core+NAPAS posting. State diagrams must include `Pending` for NAPAS.

# Out of scope:
- Cards
- SWIFT / international transfer
- Cash
- Scheduled / future-dated payment
- Staff approval
- Fraud as a product feature
- EOD reconciliation as a customer-facing capability

Each item below is excluded from this prototype. Do not add it to context, sequence, or C4 diagrams unless the domain sketch is explicitly extended.

## Cards

**What it is.** Card issuing/acquiring: authorizations, clearing, and settlement on card networks.

**Why excluded.** Different rail and different domain objects (PAN, auth code, merchant). It is not a book-to-book or NAPAS credit transfer.

**Modeling pitfall.** Do not draw a card scheme or POS/ATM acquirer on the daily-transfer sequence, and do not reuse card “authorization” as a transfer status.

## SWIFT / international transfer

**What it is.** Cross-border payment over SWIFT (or equivalent), usually with FX and correspondent banks.

**Why excluded.** Different network, different cut-off and compliance path. NAPAS is domestic interbank, not international.

**Modeling pitfall.** Do not treat NAPAS and SWIFT as one “external” participant. External in this file means NAPAS only.

## Cash

**What it is.** Branch or ATM cash-in / cash-out against an account.

**Why excluded.** No beneficiary account credit transfer; cash handling, till, and ATM networks are a different bounded context.

**Modeling pitfall.** Do not model teller/ATM cash as an internal transaction just because the customer’s account is debited or credited.

## Scheduled / future-dated payment

**What it is.** An instruction captured today to execute on a later business day.

**Why excluded.** This prototype is same-day execution. Future execution would consume a **future** day’s limits, not today’s, and would break “daily” counter semantics if mixed with immediate posting.

**Modeling pitfall.** Do not add a scheduler or `valueDate > today` on the happy path. Standing orders and bill-pay calendars are out.

## Staff approval

**What it is.** Human four-eyes / high-value workflow (maker-checker) before posting.

**Why excluded.** After the limit gate, this prototype is straight-through. There is no bank-staff actor on the transfer path.

**Modeling pitfall.** Do not add `PendingApproval`, a staff channel, or an approval queue. Use `Pending` only for NAPAS in flight.

## Fraud as a product feature

**What it is.** Real-time screening (rules/ML) that can block or hold a transfer.

**Why excluded.** Screening may exist in the bank, but it is not a capability this prototype models (unlike the DigiBank lab brief, which includes a Fraud Engine).

**Modeling pitfall.** Do not add a fraud participant, hold state, or case-management flow. Limit reject is not fraud reject.

## EOD reconciliation as a customer-facing capability

**What it is.** Operations matching of NAPAS (or core) settlement files at end of day to find mismatches and repair.

**Why excluded.** It is an ops/settlement concern, not a customer history screen. Customer history is inquiry of the customer’s own transfers.

**Modeling pitfall.** Do not fold reconciliation reports into transaction history, or show the customer as an actor on EOD matching. Settlement/compensation **during** a NAPAS timeout (on the posting path) is in scope; the EOD file-matching product is not.

# Architecture implications:
- Two posting paths: internal is core-only; NAPAS adds switch, timeout, and settlement/compensation
- Limit check is a shared gate before both rails; volume and quantity are independent counters
- History is a read model (not only the write path); status covers initiated / completed / failed (and pending for NAPAS)
- Idempotency required, especially on NAPAS retries, so quantity/volume are not double-counted

## Two posting paths

**What it is.** After the shared limit gate, the system chooses a rail from the beneficiary: VCB → internal (core debit and credit); other bank → NAPAS (core debit, then switch).

**In / out boundary.** In: two different participant sets, two different failure modes, NAPAS-only `Pending` and compensation. Out: a third rail (cards, SWIFT, cash).

**Actors and systems.** Internal: core banking only after the gate. NAPAS: core banking, NAPAS switch, timeout handling, reversal/compensation.

**Happy path.** Internal: one business post (two legs inside core), then `Completed`. NAPAS: debit, switch accept, then `Completed`.

**Reject / fail / edge cases.** Internal failure is a core posting fail (no switch to wait on). NAPAS failure includes switch timeout or reject **after** debit — the architecture must show compensation (reverse the debit) and a pending window the internal path does not have. Do not hide that window by drawing both rails as a single “Payment Service posts” step.

**Why it matters for modeling.** C4 and sequence diagrams need **two** posting paths, not one path with a stereotype. Transaction boundary: internal is inside core; NAPAS spans core and the switch, so consistency is eventual until the switch answers.

## Limit check is a shared gate

**What it is.** One yes/no control in front of **both** rails. The gate runs before the system posts to core or calls NAPAS. Volume and quantity are independent counters on the same subject and business day.

**In / out boundary.** In: shared service, atomic reserve of both counters, consume on success, release on unsuccessful rail outcome, no private NAPAS vs internal daily budget (unless later specified). Out: embedding a NAPAS-only max in the switch adapter and a different max only in core posting — that would let a customer spend the daily budget twice.

**Actors and systems.** Payment orchestration (caller); limit service/store (authority on `usedVolume` / `usedQuantity`); both rails (must not increment counters themselves).

**Happy path.**

```
Customer initiates transfer
        │
        ▼
┌─────────────────────┐
│  Daily limit check  │  ← shared gate
│  (volume + quantity)│
└─────────────────────┘
        │
   pass │ fail → reject, no posting
        ▼
   internal? ──► Core Banking debit/credit
   NAPAS?    ──► Core debit + NAPAS switch
```

Gate rule:

```
IF (today_volume + amount) > volume_cap  → reject (VOLUME_EXCEEDED)
IF (today_quantity + 1)    > quantity_cap → reject (QUANTITY_EXCEEDED)
ELSE → reserve both counters, then route to the rail
```

**Reject / fail / edge cases.** Passing volume does not waive quantity, and vice versa. Parallel requests need atomic reservation or both can pass on a stale read. NAPAS retry must not increment again (idempotency key / bank xref). `Pending` NAPAS occupies the limit until final fail+release. Same clock and same owner key for both rails or the gate is not actually shared.

**Why it matters for modeling.** Show the limit component once, on the command path **before** rail choice. Show two attributes, not one “limit” number. Show reservation and release on the sequence, not only a boolean check.

## History is a read model

**What it is.** Queryable projection of transfer outcomes for the customer. Posting services own the write (commands); history is updated from those writes and served to list/detail queries. This is CQRS-lite, not a second ledger.

**In / out boundary.** In: statuses `Initiated`, `Pending` (NAPAS in flight), `Completed`, `Failed`; rail type; amount; counterpart; business-day timestamp. Out: using history balances to authorize the next transfer; treating history as core banking; `PendingApproval`.

**Actors and systems.** Write: orchestration / core / NAPAS outcomes. Read: history store and channel (mobile/web). Core remains source of truth for money.

**Happy path.** Command completes a state change → the same business transaction’s history row is updated → customer query returns that row without calling NAPAS.

**Reject / fail / edge cases.** History can lag the ledger briefly; inquiry diagrams should not require the switch to be up. Gate-rejects may still be stored for the customer to see, without affecting counters. One business transaction, one history identity, even if the switch is retried.

**Why it matters for modeling.** Separate write and read in C4 (Payment/limit/core vs History/query). Do not model GET history as a posting sequence. State machine must include NAPAS `Pending`.

## Idempotency

**What it is.** The same customer (or channel) instruction, retried, must produce one business outcome: at most one post, one history row, and one increment of volume and of quantity.

**In / out boundary.** In: client retries, gateway timeouts, NAPAS timeouts/retries, duplicate submits of the same xref / `idempotencyKey`. Out: a **new** instruction from the customer (different key) — that is a second transaction and should consume limits again.

**Actors and systems.** Channel (sends a stable key); orchestration (deduplicates); limit store (must not double-reserve); core banking (must not double-post); NAPAS (safe retry of the same switch message); history (one row).

**Happy path.** First request reserves limits, posts, records history. Retry with the same key returns the original outcome (or current status) without a second debit or `quantity + 1`.

**Reject / fail / edge cases.** NAPAS timeout is the hard case: the switch may have accepted while the bank saw a timeout. Retry must be a **status poll or identical switch retry**, not a new transfer. If compensation already reversed the debit, a blind retry must not start a second debit. Limit reservation is part of the same idempotent unit as posting.

**Why it matters for modeling.** Sequence diagrams need an idempotency key (or bank xref) on the first call and on retries. Alt/opt fragments should show “duplicate detected → return existing status” vs “new instruction.” Limit and history models must key off that same business identity so quantity/volume are not double-counted.
