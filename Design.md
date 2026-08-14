# Tài Liệu Thiết Kế Chi Tiết - Hệ Thống Micro Lending

## 1. Tổng Quan

Tài liệu này mô tả thiết kế chi tiết cho hệ thống Micro Lending, cung cấp hai sản phẩm cho khách hàng cá nhân **đang đi làm hưởng lương** và **là khách hàng hiện hữu của ngân hàng**: **Tín chấp (Unsecured Loan)** và **Thấu chi (Overdraft)**. Thiết kế được chia thành 6 phần chính: **Data**, **App**, **Infrastructure**, **Storage**, **Securities Design**, và **Configuration Design**.

---

# PHẦN A: DATA

## A.1 Mô Hình Dữ Liệu Tổng Quan

### A.1.1 Sơ Đồ ERD (Entity Relationship Diagram)

```
┌─────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│    Customer     │ 1    N│  CreditScore     │ 1    N│   Application    │
│─────────────────│───────│──────────────────│───────│──────────────────│
│ id (PK)         │       │ id (PK)          │       │ id (PK)          │
│ name            │       │ customer_id (FK) │       │ customer_id (FK) │
│ salary          │       │ score            │       │ type             │
│ employment_status│      │ source           │       │ amount           │
│ credit_score    │       │ calculated_at    │       │ term             │
│ blacklist_flag  │       │ status           │       │ status           │
│ whitelist_flag  │       └──────────────────┘       │ created_at       │
│ created_at      │                                  │ updated_at       │
│ updated_at      │                                  └────────┬─────────┘
└────────┬────────┘                                           │
         │ 1                                                  │ N
         │                                                    │
         │ 1                                                  │ 1
┌────────▼────────┐                                  ┌────────▼─────────┐
│  Blacklist      │                                  │     Approval     │
│─────────────────│                                  │──────────────────│
│ id (PK)         │                                  │ id (PK)          │
│ customer_id (FK)│                                  │ application_id(FK)│
│ reason          │                                  │ rule_result      │
│ added_by        │                                  │ approver         │
│ added_at        │                                  │ authority_level  │
└─────────────────┘                                  │ decision         │
                                                     │ timestamp        │
┌─────────────────┐                                  │ dual_control     │
│  Whitelist      │                                  └──────────────────┘
│─────────────────│
│ id (PK)         │       ┌──────────────────┐       ┌──────────────────┐
│ customer_id (FK)│       │      Loan        │       │ OverdraftLimit   │
│ reason          │       │──────────────────│       │──────────────────│
│ added_by        │       │ id (PK)          │       │ id (PK)          │
│ added_at        │       │ application_id(FK)│      │ application_id(FK)│
└─────────────────┘       │ customer_id (FK) │       │ customer_id (FK) │
                          │ amount           │       │ limit_amount     │
                          │ interest_rate    │       │ interest_rate    │
                          │ term             │       │ status           │
                          │ start_date       │       │ activated_at     │
                          │ end_date         │       │ created_at       │
                          │ status           │       └────────┬─────────┘
                          └────────┬─────────┘                │
                                   │ 1                        │ 1
                                   │ N                        │ N
                          ┌────────▼─────────┐       ┌────────▼─────────┐
                          │ RepaymentSchedule│       │ RepaymentSchedule│
                          │──────────────────│       │──────────────────│
                          │ id (PK)          │       │ id (PK)          │
                          │ loan_id (FK)     │       │ overdraft_id (FK)│
                          │ due_date         │       │ due_date         │
                          │ amount           │       │ amount           │
                          │ status           │       │ status           │
                          └────────┬─────────┘       └────────┬─────────┘
                                   │ 1                        │ 1
                                   │ N                        │ N
                          ┌────────▼─────────┐       ┌────────▼─────────┐
                          │     Payment      │       │     Payment      │
                          │──────────────────│       │──────────────────│
                          │ id (PK)          │       │ id (PK)          │
                          │ schedule_id (FK) │       │ schedule_id (FK) │
                          │ amount           │       │ amount           │
                          │ date             │       │ date             │
                          │ status           │       │ status           │
                          │ idempotency_key  │       │ idempotency_key  │
                          └──────────────────┘       └──────────────────┘

┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│ LimitIncrease    │       │   AuditLog       │       │  Notification    │
│ Proposal         │       │──────────────────│       │──────────────────│
│──────────────────│       │ id (PK)          │       │ id (PK)          │
│ id (PK)          │       │ customer_id (FK) │       │ customer_id (FK) │
│ customer_id (FK) │       │ action           │       │ type             │
│ proposed_limit   │       │ resource         │       │ status           │
│ status           │       │ timestamp        │       │ sent_at          │
│ created_at       │       │ ip_address       │       │ channel          │
│ accepted_at      │       │ user_agent       │       │ content          │
│ rejected_at      │       │ result           │       └──────────────────┘
└──────────────────┘       └──────────────────┘
```

### A.1.2 Nguyên Tắc Thiết Kế Dữ Liệu

| Nguyên tắc | Mô tả | Implementation |
|-----------|------|-----------------|
| **Database per Service** | Mỗi service sở hữu database riêng | 6 database riêng biệt |
| **ACID Compliance** | Đảm bảo toàn vẹn giao dịch tài chính | PostgreSQL transactions |
| **Normalization (3NF)** | Tránh redundancy dữ liệu | Thiết kế chuẩn hóa |
| **Indexing** | Tối ưu hiệu suất truy vấn | Index trên cột truy vấn thường xuyên |
| **Idempotency** | Đảm bảo xử lý thanh toán một lần | Idempotency key |
| **Audit Trail** | Ghi log mọi giao dịch | AuditLog table |
| **Encryption at Rest** | Mã hóa dữ liệu nhạy cảm | AES-256 |

---

## A.2 Chi Tiết Schema Dữ Liệu

### A.2.1 Database 1: Application DB (Service: Application Service)

```sql
-- Bảng: customers
CREATE TABLE customers (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name              VARCHAR(255) NOT NULL,
    salary            DECIMAL(15,2) NOT NULL CHECK (salary > 0),
    employment_status VARCHAR(50) NOT NULL,  -- 'SALARIED', 'UNEMPLOYED'
    credit_score      INTEGER,
    blacklist_flag    BOOLEAN DEFAULT FALSE,
    whitelist_flag    BOOLEAN DEFAULT FALSE,
    created_at        TIMESTAMPTZ DEFAULT NOW(),
    updated_at        TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_customers_salary ON customers(salary);
CREATE INDEX idx_customers_credit_score ON customers(credit_score);
CREATE INDEX idx_customers_blacklist ON customers(blacklist_flag);
CREATE INDEX idx_customers_whitelist ON customers(whitelist_flag);

-- Bảng: applications
CREATE TABLE applications (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL REFERENCES customers(id),
    type          VARCHAR(20) NOT NULL,  -- 'UNSECURED_LOAN', 'OVERDRAFT'
    amount        DECIMAL(15,2) NOT NULL CHECK (amount > 0),
    term          INTEGER,               -- Tháng, chỉ cho tín chấp
    status        VARCHAR(30) NOT NULL DEFAULT 'DRAFT',
    -- Status flow: DRAFT → BLACKLIST_CHECKED → CREDIT_SCORED → RULE_EVALUATED
    --              → PENDING_APPROVAL → APPROVED → DISBURSED/ACTIVATED
    --              → REJECTED
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT chk_amount_max CHECK (amount <= 100000000),  -- Max 100M VND
    CONSTRAINT chk_term_max CHECK (term IS NULL OR term <= 84)  -- Max 7 năm
);

-- Indexes
CREATE INDEX idx_applications_customer ON applications(customer_id);
CREATE INDEX idx_applications_status ON applications(status);
CREATE INDEX idx_applications_created ON applications(created_at);

-- Bảng: loans (Tín chấp)
CREATE TABLE loans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    application_id  UUID NOT NULL REFERENCES applications(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    amount          DECIMAL(15,2) NOT NULL CHECK (amount > 0),
    interest_rate   DECIMAL(5,4) NOT NULL,  -- Ví dụ: 0.0150 = 1.5%/tháng
    term            INTEGER NOT NULL CHECK (term <= 84),
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'PENDING_DISBURSEMENT',
    -- Status: PENDING_DISBURSEMENT → ACTIVE → PAID_OFF → DEFAULTED
    disbursed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_loans_customer ON loans(customer_id);
CREATE INDEX idx_loans_status ON loans(status);
CREATE INDEX idx_loans_dates ON loans(start_date, end_date);

-- Bảng: overdraft_limits (Thấu chi)
CREATE TABLE overdraft_limits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    application_id  UUID NOT NULL REFERENCES applications(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    limit_amount    DECIMAL(15,2) NOT NULL CHECK (limit_amount > 0),
    interest_rate   DECIMAL(5,4) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'PENDING_ACTIVATION',
    -- Status: PENDING_ACTIVATION → ACTIVE → SUSPENDED → CLOSED
    activated_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT chk_limit_max CHECK (limit_amount <= 100000000)  -- Max 100M VND
);

-- Indexes
CREATE INDEX idx_overdraft_customer ON overdraft_limits(customer_id);
CREATE INDEX idx_overdraft_status ON overdraft_limits(status);
```

### A.2.2 Database 2: Credit DB (Service: Credit Scoring Service)

```sql
-- Bảng: credit_scores
CREATE TABLE credit_scores (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id    UUID NOT NULL,
    score          INTEGER NOT NULL CHECK (score BETWEEN 300 AND 850),
    source         VARCHAR(30) NOT NULL,  -- 'CREDIT_SCORING', 'CIC'
    calculated_at  TIMESTAMPTZ DEFAULT NOW(),
    status         VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- Status: ACTIVE, SUPERSEDED
    created_at     TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_credit_scores_customer ON credit_scores(customer_id);
CREATE INDEX idx_credit_scores_calculated ON credit_scores(calculated_at);

-- Bảng: credit_score_history
CREATE TABLE credit_score_history (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id    UUID NOT NULL,
    score          INTEGER NOT NULL,
    source         VARCHAR(30) NOT NULL,
    calculated_at  TIMESTAMPTZ DEFAULT NOW(),
    notes          TEXT
);

-- Indexes
CREATE INDEX idx_credit_history_customer ON credit_score_history(customer_id);
CREATE INDEX idx_credit_history_time ON credit_score_history(calculated_at);

-- Bảng: dti_calculations (Tỷ lệ nợ trên thu nhập)
CREATE TABLE dti_calculations (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id    UUID NOT NULL,
    application_id UUID NOT NULL,
    total_debt     DECIMAL(15,2) NOT NULL,
    monthly_income DECIMAL(15,2) NOT NULL,
    dti_ratio      DECIMAL(5,4) NOT NULL,  -- Ví dụ: 0.35 = 35%
    threshold      DECIMAL(5,4) NOT NULL,  -- Ngưỡng cho phép
    passed         BOOLEAN NOT NULL,
    calculated_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_dti_customer ON dti_calculations(customer_id);
CREATE INDEX idx_dti_application ON dti_calculations(application_id);

-- Bảng: pricing_tiers (Ánh xạ điểm → hạn mức & lãi suất)
CREATE TABLE pricing_tiers (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    min_score         INTEGER NOT NULL,
    max_score         INTEGER NOT NULL,
    max_limit         DECIMAL(15,2) NOT NULL,
    interest_rate     DECIMAL(5,4) NOT NULL,
    product_type      VARCHAR(20) NOT NULL,  -- 'UNSECURED_LOAN', 'OVERDRAFT'
    effective_from    DATE NOT NULL,
    effective_to      DATE,
    created_at        TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_pricing_tiers_score ON pricing_tiers(min_score, max_score);
CREATE INDEX idx_pricing_tiers_product ON pricing_tiers(product_type);
```

### A.2.3 Database 3: Approval DB (Service: Approval Service)

```sql
-- Bảng: approvals
CREATE TABLE approvals (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    application_id   UUID NOT NULL,
    rule_result      VARCHAR(20) NOT NULL,  -- 'PASS', 'FAIL'
    rule_details     JSONB,                 -- Chi tiết kết quả quy tắc
    approver         UUID,
    authority_level  INTEGER,
    decision         VARCHAR(20),           -- 'APPROVED', 'REJECTED'
    decision_note    TEXT,
    dual_control     BOOLEAN DEFAULT FALSE,
    dual_control_by  UUID,
    timestamp        TIMESTAMPTZ DEFAULT NOW(),
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- Status: PENDING → RULE_EVALUATED → PENDING_AUTHORITY → APPROVED/REJECTED
    --         → ESCALATED
    created_at       TIMESTAMPTZ DEFAULT NOW(),
    updated_at       TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_approvals_application ON approvals(application_id);
CREATE INDEX idx_approvals_approver ON approvals(approver);
CREATE INDEX idx_approvals_status ON approvals(status);
CREATE INDEX idx_approvals_timestamp ON approvals(timestamp);

-- Bảng: approval_rules
CREATE TABLE approval_rules (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rule_name     VARCHAR(100) NOT NULL,
    description   TEXT,
    condition     JSONB NOT NULL,   -- Điều kiện quy tắc (ví dụ: {"field": "dti", "op": "<=", "value": 0.4})
    action        VARCHAR(20) NOT NULL,  -- 'APPROVE', 'REJECT', 'ESCALATE'
    priority      INTEGER NOT NULL DEFAULT 100,
    is_active     BOOLEAN DEFAULT TRUE,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: approver_authority
CREATE TABLE approver_authority (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    approver_id     UUID NOT NULL,
    authority_level INTEGER NOT NULL,  -- 1: ≤ 20M, 2: ≤ 50M, 3: ≤ 100M
    max_limit       DECIMAL(15,2) NOT NULL,
    requires_dual   BOOLEAN DEFAULT FALSE,  -- Kiểm soát kép
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_approver_authority_approver ON approver_authority(approver_id);
CREATE INDEX idx_approver_authority_level ON approver_authority(authority_level);

-- Bảng: approval_escalations
CREATE TABLE approval_escalations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    approval_id     UUID NOT NULL REFERENCES approvals(id),
    reason          TEXT NOT NULL,
    escalated_to    UUID,
    escalated_at    TIMESTAMPTZ DEFAULT NOW(),
    resolved_at     TIMESTAMPTZ,
    resolution      VARCHAR(20)  -- 'ASSIGNED', 'RESOLVED'
);

-- Indexes
CREATE INDEX idx_escalations_approval ON approval_escalations(approval_id);
```

### A.2.4 Database 4: List DB (Service: White/Black List Service)

```sql
-- Bảng: blacklist
CREATE TABLE blacklist (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL,
    reason        TEXT NOT NULL,
    added_by      UUID NOT NULL,   -- Nhân viên có thẩm quyền
    added_at      TIMESTAMPTZ DEFAULT NOW(),
    is_active     BOOLEAN DEFAULT TRUE,
    removed_by    UUID,
    removed_at    TIMESTAMPTZ
);

-- Indexes
CREATE INDEX idx_blacklist_customer ON blacklist(customer_id);
CREATE INDEX idx_blacklist_active ON blacklist(is_active);

-- Bảng: whitelist
CREATE TABLE whitelist (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL,
    reason        TEXT NOT NULL,
    added_by      UUID NOT NULL,
    added_at      TIMESTAMPTZ DEFAULT NOW(),
    is_active     BOOLEAN DEFAULT TRUE,
    removed_by    UUID,
    removed_at    TIMESTAMPTZ
);

-- Indexes
CREATE INDEX idx_whitelist_customer ON whitelist(customer_id);
CREATE INDEX idx_whitelist_active ON whitelist(is_active);

-- Bảng: list_audit_log
CREATE TABLE list_audit_log (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    action        VARCHAR(20) NOT NULL,  -- 'ADD', 'UPDATE', 'DELETE'
    list_type     VARCHAR(20) NOT NULL,  -- 'BLACKLIST', 'WHITELIST'
    customer_id   UUID NOT NULL,
    performed_by  UUID NOT NULL,
    reason        TEXT,
    timestamp     TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_list_audit_customer ON list_audit_log(customer_id);
CREATE INDEX idx_list_audit_timestamp ON list_audit_log(timestamp);
```

### A.2.5 Database 5: Loan Management DB (Service: Loan Management Service)

```sql
-- Bảng: repayment_schedules
CREATE TABLE repayment_schedules (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    loan_id       UUID,
    overdraft_id  UUID,
    due_date      DATE NOT NULL,
    amount        DECIMAL(15,2) NOT NULL,
    principal     DECIMAL(15,2) NOT NULL,
    interest      DECIMAL(15,2) NOT NULL,
    status        VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- Status: PENDING → PAID → PARTIALLY_PAID → OVERDUE → WAIVED
    paid_amount   DECIMAL(15,2) DEFAULT 0,
    paid_at       TIMESTAMPTZ,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT chk_schedule_loan CHECK (
        (loan_id IS NOT NULL AND overdraft_id IS NULL) OR
        (loan_id IS NULL AND overdraft_id IS NOT NULL)
    )
);

-- Indexes
CREATE INDEX idx_schedules_loan ON repayment_schedules(loan_id);
CREATE INDEX idx_schedules_overdraft ON repayment_schedules(overdraft_id);
CREATE INDEX idx_schedules_due_date ON repayment_schedules(due_date);
CREATE INDEX idx_schedules_status ON repayment_schedules(status);

-- Bảng: payments
CREATE TABLE payments (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    schedule_id      UUID NOT NULL REFERENCES repayment_schedules(id),
    amount           DECIMAL(15,2) NOT NULL,
    date             TIMESTAMPTZ DEFAULT NOW(),
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- Status: PENDING → PROCESSING → SUCCESS → FAILED
    idempotency_key  VARCHAR(100) NOT NULL UNIQUE,  -- Đảm bảo xử lý một lần
    reference_number VARCHAR(50),
    failure_reason   TEXT,
    created_at       TIMESTAMPTZ DEFAULT NOW(),
    updated_at       TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_payments_schedule ON payments(schedule_id);
CREATE INDEX idx_payments_idempotency ON payments(idempotency_key);
CREATE INDEX idx_payments_status ON payments(status);

-- Bảng: payment_history
CREATE TABLE payment_history (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    loan_id       UUID,
    overdraft_id  UUID,
    amount        DECIMAL(15,2) NOT NULL,
    date          TIMESTAMPTZ DEFAULT NOW(),
    type          VARCHAR(20) NOT NULL,  -- 'SCHEDULED', 'EARLY', 'PARTIAL'
    status        VARCHAR(20) NOT NULL,
    created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_payment_history_loan ON payment_history(loan_id);
CREATE INDEX idx_payment_history_overdraft ON payment_history(overdraft_id);
CREATE INDEX idx_payment_history_date ON payment_history(date);

-- Bảng: limit_increase_proposals
CREATE TABLE limit_increase_proposals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL,
    proposed_limit  DECIMAL(15,2) NOT NULL,
    current_limit   DECIMAL(15,2) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- Status: PENDING → ACCEPTED → REJECTED → EXPIRED
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    accepted_at     TIMESTAMPTZ,
    rejected_at     TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ NOT NULL
);

-- Indexes
CREATE INDEX idx_limit_proposals_customer ON limit_increase_proposals(customer_id);
CREATE INDEX idx_limit_proposals_status ON limit_increase_proposals(status);
```

### A.2.6 Database 6: Notification DB (Service: Notification Service)

```sql
-- Bảng: notifications
CREATE TABLE notifications (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL,
    type          VARCHAR(30) NOT NULL,  -- 'PAYMENT_REMINDER', 'OVERDUE_REMINDER', 'LIMIT_INCREASE'
    channel       VARCHAR(20) NOT NULL,  -- 'SMS', 'PUSH', 'EMAIL'
    status        VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- Status: PENDING → SENT → DELIVERED → FAILED
    content       TEXT NOT NULL,
    sent_at       TIMESTAMPTZ,
    delivered_at  TIMESTAMPTZ,
    created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_notifications_customer ON notifications(customer_id);
CREATE INDEX idx_notifications_status ON notifications(status);
CREATE INDEX idx_notifications_type ON notifications(type);

-- Bảng: notification_queue
CREATE TABLE notification_queue (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_id UUID NOT NULL REFERENCES notifications(id),
    scheduled_for   TIMESTAMPTZ NOT NULL,
    processed_at    TIMESTAMPTZ,
    retry_count     INTEGER DEFAULT 0,
    max_retries     INTEGER DEFAULT 3,
    status          VARCHAR(20) NOT NULL DEFAULT 'QUEUED'
);

-- Indexes
CREATE INDEX idx_notification_queue_scheduled ON notification_queue(scheduled_for);
CREATE INDEX idx_notification_queue_status ON notification_queue(status);
```

---

## A.3 Quy Tắc Nghiệp Vụ Dữ Liệu (Business Rules)

### A.3.1 Quy Tắc Hạn Mức

```
Hạn mức tín chấp = MIN(Score-based limit, Income-based limit, 100,000,000 VND)
Hạn mức thấu chi = MIN(Score-based limit, Income-based limit, 100,000,000 VND)

Trong đó:
- Score-based limit: Tra cứu từ pricing_tiers theo điểm tín dụng
- Income-based limit: Dựa trên lương hàng tháng × hệ số (ví dụ: 10× lương)
- DTI check: Tổng nợ / Thu nhập hàng tháng ≤ Ngưỡng (ví dụ: 40%)
  - Vượt ngưỡng → Từ chối hoặc hạ hạn mức
```

### A.3.2 Quy Tắc Lãi Suất

```
Lãi suất = Tra cứu từ pricing_tiers theo điểm tín dụng
- Điểm càng cao → Lãi suất càng thấp
- Điểm càng thấp → Lãi suất càng cao
- Lãi suất cố định tại thời điểm phê duyệt
- Điểm thay đổi khi xem xét lại → Lãi suất mới cho lần vay mới
```

### A.3.3 Quy Tắc Tính Lãi

```
Tín chấp (Lãi trên dư nợ):
  Lãi kỳ = Dư nợ gốc × Lãi suất tháng × Số ngày trong kỳ / 30

Thấu chi (Lãi trên số tiền sử dụng):
  Lãi kỳ = Số dư âm bình quân × Lãi suất tháng × Số ngày / 30
```

### A.3.4 Quy Tắc Phê Duyệt

```
Giai đoạn 1 - Đánh giá theo quy tắc:
  - Quy tắc không thông qua → Tự động từ chối
  - Quy tắc thông qua → Chuyển sang giai đoạn 2

Giai đoạn 2 - Phê duyệt theo phân quyền:
  - Định tuyến đến người phê duyệt có thẩm quyền
  - Người phê duyệt thiếu phân quyền → Không thể phê duyệt
  - Kiểm soát kép cho hạn mức cao (≥ 50M VND)
  - Không có người phê duyệt → Leo thang
```

### A.3.5 Quy Tắc Danh Sách Trắng & Đen

```
Kiểm tra danh sách (cổng chặn đầu luồng):
  - Trùng danh sách đen → Từ chối (bất kể điểm tín dụng)
  - Trùng danh sách trắng → Ưu tiên xử lý (không bỏ qua chấm điểm)
  - Không trùng → Xử lý bình thường
```

### A.3.6 Quy Tắc Nâng Hạn Mức

```
Điều kiện tạo đề xuất:
  - Lịch sử thanh toán đúng hạn ổn định (≥ 6 tháng)
  - Không có khoản trễ hạn nào
  - Đề xuất là lời mời (không tự động nâng hạn mức)
  - Khách hàng chấp nhận → Áp dụng hạn mức mới
  - Khách hàng từ chối → Không áp dụng
```

---

## A.4 Chiến Lược Cache Dữ Liệu

### A.4.1 Cache Keys & TTL

| Cache Key | Nội dung | TTL | Invalidation |
|-----------|---------|-----|-------------|
| `customer:{id}:score` | Điểm tín dụng | 1 ngày | Khi score mới |
| `customer:{id}:blacklist` | Trạng thái danh sách đen | 1 giờ | Khi cập nhật danh sách |
| `customer:{id}:whitelist` | Trạng thái danh sách trắng | 1 giờ | Khi cập nhật danh sách |
| `loan:{id}` | Thông tin khoản vay | 5 phút | Khi cập nhật |
| `pricing:tier:{score}` | Bảng giá theo điểm | 1 ngày | Khi cập nhật bảng giá |
| `application:{id}` | Thông tin hồ sơ | 5 phút | Khi cập nhật |

### A.4.2 Cache Invalidation Strategy

```
1. TTL-based: Tự động hết hạn sau thời gian TTL
2. Event-based: Invalidate khi có sự kiện cập nhật
   - Credit score mới → Xóa cache score cũ
   - Cập nhật danh sách → Xóa cache danh sách
   - Thanh toán → Xóa cache khoản vay
3. Manual: Xóa cache sau thao tác quản trị
```

---

# PHẦN B: APP

## B.1 Kiến Trúc Ứng Dụng (Application Architecture)

### B.1.1 Tổng Quan Các Service

```
┌─────────────────────────────────────────────────────────────────────┐
│                        API Gateway (Kong)                           │
│              (Rate Limiting, Auth, Routing, SSL/TLS)                │
└───────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────┘
        │          │          │          │          │          │
   ┌────▼───┐ ┌────▼────┐ ┌───▼────┐ ┌───▼────┐ ┌──▼─────┐ ┌──▼──────┐
   │Application│ │ Credit  │ │Approval│ │White/  │ │ Loan   │ │Notification│
   │ Service   │ │ Scoring │ │Service │ │Black   │ │Mgmt    │ │ Service    │
   │ (Loan/OD) │ │ Service │ │        │ │List    │ │Service │ │            │
   │           │ │         │ │        │ │Service │ │        │ │            │
   └─────┬─────┘ └────┬────┘ └───┬────┘ └───┬────┘ └──┬─────┘ └────┬──────┘
         │            │          │          │         │            │
   ┌─────▼─────┐ ┌────▼────┐ ┌───▼────┐ ┌───▼────┐ ┌──▼─────┐ ┌───▼──────┐
   │ app_db    │ │ credit_db│ │approval│ │ list_db│ │ loan_db│ │notif_db  │
   │(PostgreSQL)│ │(PostgreSQL)│ │  db    │ │(PostgreSQL)│ │(PostgreSQL)│ │(PostgreSQL)│
   └───────────┘ └─────────┘ └────────┘ └────────┘ └────────┘ └──────────┘

   ┌──────────────────────────────────────────────────────────────────┐
   │                    Message Queue (Kafka)                         │
   │  (Events: ApplicationSubmitted, CreditScored, Approved,          │
   │   PaymentProcessed, NotificationRequested, LimitProposed)        │
   └──────────────────────────────────────────────────────────────────┘

   ┌──────────────────────────────────────────────────────────────────┐
   │                    Cache Layer (Redis)                           │
   │  (Credit Score Cache, Blacklist/Whitelist Cache, Rate Limits)    │
   └──────────────────────────────────────────────────────────────────┘

External Integrations:
   ┌────────────────┐  ┌──────────────┐  ┌─────────────────┐
   │ Core Banking   │  │ Credit       │  │ CIC             │
   │ (Ledger,       │  │ Scoring      │  │ (Credit Info    │
   │  Salary Data)  │  │ System       │  │  Center)        │
   └────────────────┘  └──────────────┘  └─────────────────┘
```

### B.1.2 Chi Tiết Từng Service

#### Service 1: Application Service (Loan/Overdraft)

**Trách nhiệm:**
- Đăng ký khoản vay tín chấp & hạn mức thấu chi
- Xác thực khách hàng hiện hữu & hưởng lương
- Tính hạn mức (tối đa 100 triệu VND) và thời hạn (tối đa 7 năm)
- Tính lãi suất cá nhân hóa
- Giải ngân & kích hoạt hạn mức

**APIs:**
```
POST   /api/v1/applications/apply
GET    /api/v1/applications/:id
GET    /api/v1/applications/customer/:customer_id
POST   /api/v1/loans/:id/disburse
POST   /api/v1/overdrafts/:id/activate
```

**Luồng xử lý đăng ký:**
```
1. Nhận yêu cầu đăng ký
2. Xác thực khách hàng (Core Banking)
3. Kiểm tra danh sách trắng/đen (White/Black List Service)
4. Tích hợp điểm tín dụng (Credit Scoring Service)
5. Tính hạn mức & lãi suất
6. Gửi sự kiện ApplicationSubmitted → Kafka
7. Chuyển sang Approval Service
```

#### Service 2: Credit Scoring Service

**Trách nhiệm:**
- Tích hợp điểm tín dụng từ Credit Scoring và CIC
- Lấy dữ liệu lương và lịch sử tín dụng từ ngân hàng lõi
- Ánh xạ điểm số sang hạn mức và lãi suất
- Kiểm tra DTI (Debt-to-Income Ratio)

**APIs:**
```
POST   /api/v1/credit-score/calculate
GET    /api/v1/credit-score/:customer_id
POST   /api/v1/credit-score/refresh
```

**Luồng xử lý chấm điểm:**
```
1. Nhận yêu cầu chấm điểm
2. Lấy dữ liệu lương từ Core Banking
3. Gọi Credit Scoring System API (đồng bộ)
4. Gọi CIC API (đồng bộ)
5. Tính điểm tổng hợp
6. Kiểm tra DTI
7. Ánh xạ điểm → hạn mức & lãi suất (pricing_tiers)
8. Lưu kết quả & gửi sự kiện CreditScored → Kafka
9. Fail-closed nếu Credit Scoring/CIC down
```

#### Service 3: Approval Service

**Trách nhiệm:**
- Đánh giá theo quy tắc (rule-based)
- Định tuyến phê duyệt theo phân quyền
- Kiểm tra phân quyền người phê duyệt
- Ghi nhận kết quả phê duyệt/từ chối
- Kiểm soát kép cho hạn mức cao

**APIs:**
```
POST   /api/v1/approvals/evaluate
POST   /api/v1/approvals/:id/approve
POST   /api/v1/approvals/:id/reject
GET    /api/v1/approvals/:id
GET    /api/v1/approvals/queue/:approver_id
```

**Luồng xử lý phê duyệt:**
```
1. Nhận hồ sơ từ Application Service
2. Đánh giá theo quy tắc (approval_rules)
3. Quy tắc không thông qua → Tự động từ chối
4. Quy tắc thông qua → Kiểm tra phân quyền
5. Định tuyến đến người phê duyệt có thẩm quyền
6. Kiểm soát kép nếu hạn mức ≥ 50M VND
7. Ghi nhận kết quả & gửi sự kiện Approved/Rejected → Kafka
```

#### Service 4: White/Black List Service

**Trách nhiệm:**
- Quản lý danh sách trắng & danh sách đen
- Kiểm tra danh sách khi đăng ký (cổng chặn)
- Từ chối khách hàng trong danh sách đen
- Ưu tiên khách hàng trong danh sách trắng

**APIs:**
```
POST   /api/v1/lists/blacklist
POST   /api/v1/lists/whitelist
DELETE /api/v1/lists/blacklist/:customer_id
DELETE /api/v1/lists/whitelist/:customer_id
GET    /api/v1/lists/check/:customer_id
```

**Luồng xử lý kiểm tra danh sách:**
```
1. Nhận yêu cầu kiểm tra
2. Kiểm tra cache (Redis)
3. Cache miss → Truy vấn database
4. Trùng danh sách đen → Trả về BLACKLISTED
5. Trùng danh sách trắng → Trả về WHITELISTED
6. Không trùng → Trả về NORMAL
7. Cập nhật cache
```

#### Service 5: Loan Management Service

**Trách nhiệm:**
- Tạo lịch trả nợ
- Gửi nhắc nợ (trước ngày đến hạn, tăng cường khi trễ hạn)
- Xử lý & hạch toán thanh toán (idempotency)
- Cập nhật lịch trả nợ và lịch sử thanh toán
- Đề xuất nâng hạn mức tự động

**APIs:**
```
POST   /api/v1/schedules/create
GET    /api/v1/schedules/:loan_id
POST   /api/v1/payments/process
GET    /api/v1/payments/:loan_id
POST   /api/v1/limit-increase/propose
GET    /api/v1/limit-increase/:customer_id
```

**Luồng xử lý thanh toán (idempotency):**
```
1. Nhận yêu cầu thanh toán với idempotency_key
2. Kiểm tra idempotency_key đã tồn tại chưa
3. Đã tồn tại → Trả về kết quả trước đó (không xử lý lại)
4. Chưa tồn tại → Xử lý thanh toán
5. Gọi Core Banking để hạch toán
6. Cập nhật lịch trả nợ & lịch sử
7. Gửi sự kiện PaymentProcessed → Kafka
```

#### Service 6: Notification Service

**Trách nhiệm:**
- SMS notifications
- Push notifications
- Email notifications
- Notification scheduling

**APIs:**
```
POST   /api/v1/notifications/send
GET    /api/v1/notifications/user/:user_id
PUT    /api/v1/notifications/:id/status
```

**Luồng xử lý thông báo:**
```
1. Nhận sự kiện từ Kafka (PaymentReminder, OverdueReminder, LimitIncrease)
2. Tạo notification record
3. Đưa vào notification_queue
4. Worker xử lý queue
5. Gửi qua channel (SMS/Push/Email)
6. Cập nhật trạng thái
7. Retry nếu thất bại (tối đa 3 lần)
```

---

## B.2 Thiết Kế API Chi Tiết

### B.2.1 API Response Format

```json
{
  "status": "success",
  "data": {
    "id": "app_123",
    "type": "unsecured_loan",
    "amount": 50000000,
    "status": "approved"
  },
  "meta": {
    "timestamp": "2024-08-13T10:30:00Z",
    "request_id": "req_xyz"
  }
}
```

### B.2.2 API Error Format

```json
{
  "status": "error",
  "error": {
    "code": "BLACKLISTED_CUSTOMER",
    "message": "Customer is in the blacklist",
    "details": {
      "customer_id": "cust_123"
    }
  }
}
```

### B.2.3 Error Codes

| Error Code | HTTP Status | Mô tả |
|-----------|------------|-------|
| `BLACKLISTED_CUSTOMER` | 403 | Khách hàng trong danh sách đen |
| `INVALID_CUSTOMER` | 404 | Khách hàng không tồn tại |
| `CREDIT_SCORING_UNAVAILABLE` | 503 | Credit Scoring/CIC down (fail-closed) |
| `INSUFFICIENT_AUTHORITY` | 403 | Người phê duyệt thiếu phân quyền |
| `DUPLICATE_PAYMENT` | 409 | Thanh toán trùng lặp (idempotency) |
| `LIMIT_EXCEEDED` | 400 | Vượt hạn mức tối đa 100M VND |
| `TERM_EXCEEDED` | 400 | Vượt thời hạn tối đa 7 năm |
| `DTI_EXCEEDED` | 400 | Vượt ngưỡng DTI |
| `VALIDATION_ERROR` | 400 | Dữ liệu đầu vào không hợp lệ |

---

## B.3 Xử Lý Sự Kiện (Event Handling)

### B.3.1 Danh Sách Sự Kiện

| Sự kiện | Producer | Consumer | Mục đích |
|---------|----------|----------|----------|
| `ApplicationSubmitted` | Application Service | Approval Service | Bắt đầu phê duyệt |
| `CreditScored` | Credit Scoring Service | Application Service | Cập nhật hồ sơ |
| `Approved` | Approval Service | Application Service | Kích hoạt khoản vay |
| `Rejected` | Approval Service | Application Service | Từ chối hồ sơ |
| `LoanDisbursed` | Application Service | Loan Management | Tạo lịch trả nợ |
| `OverdraftActivated` | Application Service | Loan Management | Tạo lịch trả nợ |
| `PaymentProcessed` | Loan Management | Notification Service | Gửi xác nhận |
| `PaymentFailed` | Loan Management | Notification Service | Gửi thông báo lỗi |
| `PaymentOverdue` | Loan Management | Notification Service | Nhắc nợ tăng cường |
| `LimitProposed` | Loan Management | Notification Service | Thông báo đề xuất |
| `LimitAccepted` | Loan Management | Application Service | Áp dụng hạn mức mới |

### B.3.2 Event Schema

```json
{
  "event_id": "evt_123",
  "event_type": "PaymentProcessed",
  "timestamp": "2024-08-13T10:30:00Z",
  "producer": "loan-management-service",
  "data": {
    "payment_id": "pay_456",
    "loan_id": "loan_789",
    "amount": 5000000,
    "status": "SUCCESS"
  }
}
```

---

## B.4 Xử Lý Lỗi & Retry

### B.4.1 Retry Strategy

| Operation | Timeout | Max Retries | Backoff |
|-----------|---------|-------------|---------|
| Database query | 5s | 3 | Exponential (1s, 2s, 4s) |
| Credit Scoring API | 10s | 2 | Exponential (2s, 4s) |
| CIC API | 10s | 2 | Exponential (2s, 4s) |
| Core Banking API | 10s | 2 | Exponential (2s, 4s) |
| Payment processing | 10s | 3 | Exponential (1s, 2s, 4s) |

### B.4.2 Circuit Breaker

```
Service A → [Circuit Breaker] → Service B

States:
  ├─ CLOSED: Normal, requests pass through
  ├─ OPEN: Failures exceed threshold (5%), requests blocked
  └─ HALF_OPEN: Testing if service recovered (after 30s)

Transition:
  CLOSED --[error rate > 5%]--→ OPEN
  OPEN --[timeout 30s]--→ HALF_OPEN
  HALF_OPEN --[success]--→ CLOSED
  HALF_OPEN --[failure]--→ OPEN
```

### B.4.3 Fail-Closed Behavior

```
Khi Credit Scoring/CIC down:
  ├─ Không thể xử lý hồ sơ mới (fail-closed)
  ├─ ✓ Vẫn cho phép quản lý khoản vay hiện có
  ├─ ✓ Gửi thông báo cho khách hàng
  └─ ✓ Alert operations team
```

---

## B.5 Bảo Mật Ứng Dụng

### B.5.1 Authentication & Authorization

```
Layer 1: API Gateway
  ├─ SSL/TLS encryption (TLS 1.2+)
  ├─ Rate limiting
  ├─ DDoS protection
  └─ Request validation

Layer 2: Authentication
  ├─ JWT tokens
  ├─ Token refresh
  └─ Device fingerprint

Layer 3: Authorization (RBAC)
  ├─ Role-based access control
  ├─ Scope validation
  ├─ Resource ownership
  └─ Data-level permissions

Layer 4: Data Protection
  ├─ Encryption at rest (AES-256)
  ├─ Encryption in transit (TLS 1.2+)
  ├─ PII masking in logs
  └─ Field-level encryption
```

### B.5.2 Authorization Matrix

```
Role     | View Applications | Approve | Manage Lists | View Reports
---------|-------------------|---------|--------------|---------------
Customer | ✓ (own)           | ✗       | ✗            | ✗
CS       | ✓ others          | ✓       | ✗            | ✗
Ops      | ✓ others          | ✗       | ✓            | ✗
Admin    | ✓ all             | ✓       | ✓            | ✓
```

### B.5.3 Audit Logging

```sql
INSERT INTO audit_logs (
  customer_id, action, resource, timestamp, ip_address, user_agent, result
) VALUES (...)
```

**Actions cần log:**
- Loan application/approval/rejection
- Loan disbursement
- Overdraft activation
- Payment processing
- White/Black list management
- Limit increase proposal
- Admin actions
- Data access (sensitive data)

---

# PHẦN C: INFRASTRUCTURE

## C.1 Kiến Trúc Hạ Tầng (Infrastructure Architecture)

### C.1.1 Sơ Đồ Hạ Tầng Tổng Quan

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Production Environment                      │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    Load Balancer (Nginx/ALB)                │    │
│  │              (SSL Termination, Rate Limiting)               │    │
│  └──────────────────────────┬──────────────────────────────────┘    │
│                             │                                       │
│  ┌──────────────────────────▼──────────────────────────────────┐    │
│  │                    API Gateway (Kong)                       │    │
│  │              (Routing, Auth, Rate Limiting)                 │    │
│  └──────────────────────────┬──────────────────────────────────┘    │
│                             │                                       │
│  ┌──────────────┬───────────┼───────────┬──────────────┬─────────┐  │
│  │              │           │           │              │         │  │
│  ▼              ▼           ▼           ▼              ▼         ▼  │
│ ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
│ │ App    │  │ Credit │  │Approval│  │White/  │  │ Loan   │  │Notif   │
│ │ Svc    │  │ Scoring│  │ Svc    │  │Black   │  │ Mgmt   │  │Svc     │
│ │(x3)    │  │ Svc(x2)│  │ Svc(x2)│  │List Svc│  │Svc(x3) │  │(x2)    │
│ └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘
│     │           │           │           │           │           │     │
│  ┌──▼───┐   ┌───▼───┐   ┌───▼───┐   ┌───▼───┐   ┌───▼───┐   ┌───▼───┐
│  │app_db│   │credit │   │approval│   │list_db│   │loan_db│   │notif  │
│  │(PG)  │   │_db(PG)│   │_db(PG)│   │(PG)   │   │(PG)   │   │_db(PG)│
│  │Master │   │Master │   │Master │   │Master │   │Master │   │Master │
│  │+Replica│  │+Replica│  │+Replica│  │+Replica│  │+Replica│  │+Replica│
│  └───────┘   └───────┘   └───────┘   └───────┘   └───────┘   └───────┘
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              Message Queue (Kafka Cluster)                  │    │
│  │              (3 brokers, replication factor 3)              │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              Cache Layer (Redis Cluster)                    │    │
│  │              (3 nodes, master-slave)                        │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              Monitoring Stack                               │    │
│  │  Prometheus → Grafana → Alertmanager → PagerDuty            │    │
│  │  ELK Stack (Elasticsearch, Logstash, Kibana)                │    │
│  │  Jaeger (Distributed Tracing)                               │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘

External:
  ┌────────────────┐  ┌──────────────┐  ┌─────────────────┐
  │ Core Banking   │  │ Credit       │  │ CIC             │
  │ (Ledger,       │  │ Scoring      │  │ (Credit Info    │
  │  Salary Data)  │  │ System       │  │  Center)        │
  └────────────────┘  └──────────────┘  └─────────────────┘
```

### C.1.2 Môi Trường (Environments)

| Môi trường | Mục đích | Cấu hình | Access |
|-----------|---------|---------|--------|
| **Development** | Phát triển hàng ngày | Docker Compose, local DB | Developers |
| **Staging** | Kiểm thử trước release | Gần giống production | QA, Dev |
| **Production** | Sản phẩm chính thức | HA, auto-scaling | Ops, Admin |

---

## C.2 Containerization & Orchestration

### C.2.1 Docker Configuration

```dockerfile
# Ví dụ: application-service
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### C.2.2 Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: application-service
  namespace: micro-lending
spec:
  replicas: 3
  selector:
    matchLabels:
      app: application-service
  template:
    metadata:
      labels:
        app: application-service
    spec:
      containers:
      - name: application-service
        image: registry.example.com/application-service:v1.0.0
        ports:
        - containerPort: 8000
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-db-secret
              key: url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-secret
              key: url
---
apiVersion: v1
kind: Service
metadata:
  name: application-service
  namespace: micro-lending
spec:
  selector:
    app: application-service
  ports:
  - port: 80
    targetPort: 8000
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: application-service-hpa
  namespace: micro-lending
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: application-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### C.2.3 Auto-scaling Criteria

| Metric | Threshold | Action |
|--------|-----------|--------|
| CPU | > 70% | Thêm instance |
| Memory | > 80% | Thêm instance |
| Response time | > 2s | Scale up |
| Min instances | 2 | Không giảm dưới |
| Max instances | 10 | Không tăng trên |

---

## C.3 CI/CD Pipeline

### C.3.1 Pipeline Stages

```
Git Push (main branch)
  ↓
Stage 1: Lint & Format (2 min)
  ├─ Run: eslint, pylint, black
  └─ Fail on: Any errors
  ↓
Stage 2: Unit Tests (5 min)
  ├─ Run: pytest, jest with coverage
  ├─ Fail on: Coverage < 80%, tests fail
  └─ Output: Coverage report
  ↓
Stage 3: Security Scan (3 min)
  ├─ Run: SonarQube, Snyk, dependency check
  ├─ Fail on: Critical/High vulnerabilities
  └─ Output: Security report
  ↓
Stage 4: Integration Tests (10 min)
  ├─ Run: API tests with test DB
  └─ Fail on: Test fails
  ↓
Stage 5: Build Docker Image (3 min)
  ├─ Run: docker build
  ├─ Fail on: Build error
  └─ Output: Image tag
  ↓
Stage 6: Push to Registry (2 min)
  ├─ Run: docker push
  └─ Output: Image in registry
  ↓
Stage 7: Deploy to Dev (5 min)
  ├─ Run: kubectl apply
  └─ Verify: Smoke tests
  ↓
Stage 8: Deploy to Staging (5 min)
  ├─ Run: kubectl apply
  └─ Verify: E2E tests + Performance tests
  ↓
Stage 9: Manual Approval
  ├─ Release Manager approval
  └─ Gate: All checks pass
  ↓
Stage 10: Deploy to Production (10 min)
  ├─ Run: kubectl apply (rolling update)
  └─ Verify: Smoke tests + Monitoring
```

### C.3.2 CI/CD Tools

```
CI/CD:        GitLab CI / GitHub Actions / Jenkins
Container:    Docker
Registry:     Harbor / ECR / GCR
Orchestration: Kubernetes (EKS/GKE/AKS)
IaC:          Terraform / CloudFormation
Secrets:      HashiCorp Vault / AWS Secrets Manager
```

---

## C.4 Monitoring & Observability

### C.4.1 Monitoring Stack

```
Application Metrics
  ↓
Prometheus (Metrics collection)
  ↓
Grafana (Visualization & Dashboards)
  ↓
Alertmanager → PagerDuty (Alerting)

Logs
  ↓
Filebeat → Logstash → Elasticsearch → Kibana (ELK Stack)

Tracing
  ↓
Jaeger / Zipkin (Distributed tracing)
```

### C.4.2 Metrics Cần Theo Dõi

| Loại | Metrics | Threshold |
|------|---------|-----------|
| **Performance** | Response time (p50, p95, p99) | p99 < 2s |
| **Performance** | Request rate | - |
| **Performance** | Error rate | < 1% |
| **Resource** | CPU usage | < 70% |
| **Resource** | Memory usage | < 80% |
| **Resource** | Disk space | > 10% free |
| **Database** | Connection pool | < 90% |
| **Database** | Query latency | < 100ms |
| **Cache** | Hit rate | > 80% |
| **Business** | Credit scoring success rate | > 95% |
| **Business** | Approval rate | - |
| **Business** | Payment success rate | > 99% |

### C.4.3 Alert Thresholds

| Alert | Threshold | Action |
|-------|-----------|--------|
| High Error Rate | > 1% | 🔴 Page on-call |
| High Response Time | p99 > 3s | 🟡 Investigate |
| DB Connection Pool | > 90% | 🟡 Scale DB |
| Disk Space | < 10% | 🟡 Alert ops |
| Credit Scoring Failure | > 5% | 🟡 Review config |
| Approval Failure | > 5% | 🟡 Review config |
| Payment Failure | > 1% | 🔴 Page on-call |
| Uptime | < 99.5% | 🔴 Page on-call |

### C.4.4 Logging Format

```json
{
  "timestamp": "2024-08-13T10:30:00Z",
  "level": "INFO",
  "service": "approval-service",
  "message": "Application approved",
  "customer_id": "cust_123",
  "application_id": "app_456",
  "approver": "user_789",
  "request_id": "req_xyz",
  "duration_ms": 150
}
```

---

## C.5 Bảo Mật Hạ Tầng

### C.5.1 Network Security

```
┌─────────────────────────────────────────────┐
│              Internet                       │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         WAF (Web Application Firewall)      │
│         (DDoS protection, OWASP rules)      │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Load Balancer (HTTPS/TLS 1.2+)      │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Private VPC / Subnet                │
│         (Services, DB, Cache, MQ)           │
│         - Security Groups                   │
│         - Network ACLs                      │
│         - No public access to DB            │
└─────────────────────────────────────────────┘
```

### C.5.2 Secrets Management

| Loại Secret | Lưu Trữ | Access |
|-----------|--------|--------|
| Database passwords | Vault / Secrets Manager | IAM roles |
| API keys | Environment variables (CI/CD secrets) | Encrypted |
| Credit Scoring/CIC credentials | Vault | Restricted access |
| JWT signing keys | Vault | Restricted access |
| Encryption keys | KMS | IAM roles |

### C.5.3 Security Scanning

```
CI/CD Pipeline:
  ├─ SAST: SonarQube, Snyk
  ├─ Dependency scanning: npm audit, pip safety
  ├─ Container scanning: Trivy, Clair
  ├─ Secrets scanning: git-secrets, truffleHog
  └─ OWASP Top 10 scan

Production:
  ├─ WAF rules
  ├─ Penetration testing (quarterly)
  ├─ Vulnerability scanning (weekly)
  └─ Security audit (annual)
```

---

## C.6 Disaster Recovery

### C.6.1 RTO/RPO Targets

| Scenario | RTO | RPO |
|----------|-----|-----|
| **Server failure** | 5 min | 0 (replicas) |
| **Database failure** | 15 min | 1 min |
| **Regional outage** | 1 hour | 15 min |
| **Complete failure** | 4 hours | 1 hour |

### C.6.2 Backup Strategy

```
Production Database
  ↓
Daily full backup (1 AM UTC)
  ├─ Store in S3 (regional)
  ├─ Encrypt with KMS
  └─ Test restore weekly

Continuous replication
  ├─ Standby database (different region)
  ├─ Real-time sync
  └─ RPO: 0 (almost no data loss)

Point-in-time recovery
  ├─ Transaction logs (7 days)
  ├─ Restore to any point in time
  └─ Testing: Monthly DR drill
```

### C.6.3 Failover Procedure

```
1. Detect failure (health check fails)
2. Alert operations team
3. Promote read replica to master
4. Update DNS/connection strings
5. Verify data consistency
6. Monitor metrics
7. Post-incident review
```

---

# PHẦN D: STORAGE

## D.1 Chiến Lược Lưu Trữ Tổng Quan

### D.1.1 Các Loại Storage

| Loại Storage | Công nghệ | Mục đích | Dữ liệu |
|-------------|-----------|---------|---------|
| **Relational DB** | PostgreSQL | Dữ liệu giao dịch chính | Customers, Loans, Payments, Approvals |
| **Cache** | Redis | Dữ liệu truy cập nhanh | Credit scores, Blacklist, Whitelist |
| **Message Queue** | Kafka | Event streaming | Events, Audit trail |
| **Object Storage** | S3 | Backup, logs, documents | Backups, audit logs |
| **Search** | Elasticsearch | Logging & analytics | Application logs, metrics |

### D.1.2 Database per Service

```
Application Service     → app_db (PostgreSQL)
Credit Scoring Service  → credit_db (PostgreSQL)
Approval Service        → approval_db (PostgreSQL)
White/Black List Svc    → list_db (PostgreSQL)
Loan Management Svc     → loan_db (PostgreSQL)
Notification Service    → notification_db (PostgreSQL)
```

**Lý do tách database:**
- ✅ Service independence
- ✅ Khác nhau về scaling requirements
- ✅ Có thể dùng DB engine khác nhau
- ✅ Dễ migrate/thay thế service

**Thách thức:**
- ❌ Không có joins across DBs
- ✅ Giải pháp: API calls hoặc denormalization

---

## D.2 PostgreSQL Configuration

### D.2.1 Database Configuration

```yaml
# postgresql.conf
max_connections = 200
shared_buffers = 2GB
effective_cache_size = 6GB
work_mem = 16MB
maintenance_work_mem = 512MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 16MB
min_wal_size = 1GB
max_wal_size = 4GB
max_worker_processes = 8
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4
```

### D.2.2 Connection Pooling

```
Application → PgBouncer (Connection Pool) → PostgreSQL

Pool Configuration:
  ├─ pool_mode = transaction
  ├─ max_client_conn = 1000
  ├─ default_pool_size = 50
  ├─ min_pool_size = 10
  └─ reserve_pool_size = 5
```

### D.2.3 Read Replicas

```
┌─────────────┐
│Master DB    │ (Writes)
│(PostgreSQL) │
└──────┬──────┘
       │ Stream logs (WAL)
       │
  ┌────┴────┬────────┐
  ↓         ↓        ↓
Replica 1 Replica 2 Replica 3
(Read-only)(Read-only)(Read-only)
```

**Read/Write Splitting:**
- Writes → Master
- Reads → Replicas (round-robin)
- Critical reads (idempotency check) → Master

---

## D.3 Redis Cache Configuration

### D.3.1 Redis Cluster

```
┌─────────────────────────────────────────────┐
│              Redis Cluster                  │
│                                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │ Master 1│  │ Master 2│  │ Master 3│     │
│  │  Node   │  │  Node   │  │  Node   │     │
│  └────┬────┘  └────┬────┘  └────┬────┘     │
│       │            │            │           │
│  ┌────▼────┐  ┌────▼────┐  ┌────▼────┐     │
│  │ Replica │  │ Replica │  │ Replica │     │
│  │  Node   │  │  Node   │  │  Node   │     │
│  └─────────┘  └─────────┘  └─────────┘     │
└─────────────────────────────────────────────┘

Configuration:
  ├─ 3 masters, 3 replicas
  ├─ cluster-enabled yes
  ├─ cluster-node-timeout 5000
  ├─ maxmemory 4GB
  ├─ maxmemory-policy allkeys-lru
  └─ appendonly yes
```

### D.3.2 Cache Keys & TTL

| Cache Key | Nội dung | TTL | Invalidation |
|-----------|---------|-----|-------------|
| `customer:{id}:score` | Điểm tín dụng | 1 ngày | Khi score mới |
| `customer:{id}:blacklist` | Trạng thái danh sách đen | 1 giờ | Khi cập nhật danh sách |
| `customer:{id}:whitelist` | Trạng thái danh sách trắng | 1 giờ | Khi cập nhật danh sách |
| `loan:{id}` | Thông tin khoản vay | 5 phút | Khi cập nhật |
| `pricing:tier:{score}` | Bảng giá theo điểm | 1 ngày | Khi cập nhật bảng giá |
| `application:{id}` | Thông tin hồ sơ | 5 phút | Khi cập nhật |
| `rate:limit:{ip}` | Rate limiting | 1 phút | Tự động |

### D.3.3 Cache Invalidation Strategy

```
1. TTL-based: Tự động hết hạn sau thời gian TTL
2. Event-based: Invalidate khi có sự kiện cập nhật
   - Credit score mới → Xóa cache score cũ
   - Cập nhật danh sách → Xóa cache danh sách
   - Thanh toán → Xóa cache khoản vay
3. Manual: Xóa cache sau thao tác quản trị
```

---

## D.4 Kafka Configuration

### D.4.1 Kafka Cluster

```
┌─────────────────────────────────────────────┐
│              Kafka Cluster                  │
│                                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │ Broker 1│  │ Broker 2│  │ Broker 3│     │
│  │  Node   │  │  Node   │  │  Node   │     │
│  └─────────┘  └─────────┘  └─────────┘     │
└─────────────────────────────────────────────┘

Configuration:
  ├─ 3 brokers
  ├─ replication.factor = 3
  ├─ min.insync.replicas = 2
  ├─ default.replication.factor = 3
  ├─ log.retention.hours = 168 (7 days)
  ├─ log.segment.bytes = 1GB
  └─ auto.create.topics.enable = false
```

### D.4.2 Topics

| Topic | Partitions | Retention | Mục đích |
|-------|-----------|-----------|----------|
| `application-events` | 6 | 7 days | Sự kiện đăng ký |
| `credit-score-events` | 6 | 7 days | Sự kiện chấm điểm |
| `approval-events` | 6 | 7 days | Sự kiện phê duyệt |
| `payment-events` | 6 | 7 days | Sự kiện thanh toán |
| `notification-events` | 6 | 7 days | Sự kiện thông báo |
| `audit-events` | 6 | 30 days | Audit trail |

### D.4.3 Consumer Groups

```
Consumer Group: application-service
  ├─ application-events
  └─ credit-score-events

Consumer Group: approval-service
  ├─ application-events
  └─ approval-events

Consumer Group: loan-management-service
  ├─ approval-events
  ├─ payment-events
  └─ notification-events

Consumer Group: notification-service
  ├─ payment-events
  └─ notification-events
```

---

## D.5 Object Storage (S3)

### D.5.1 S3 Buckets

| Bucket | Mục đích | Lifecycle |
|--------|---------|-----------|
| `micro-lending-backups` | Database backups | 30 days → Glacier |
| `micro-lending-logs` | Application logs | 7 days → Glacier |
| `micro-lending-documents` | Tài liệu (nếu có) | 7 years |
| `micro-lending-audit` | Audit logs | 7 years |

### D.5.2 Backup Strategy

```
Production Database
  ↓
Daily full backup (1 AM UTC)
  ├─ Store in S3 (regional)
  ├─ Encrypt with KMS
  └─ Test restore weekly

Continuous replication
  ├─ Standby database (different region)
  ├─ Real-time sync
  └─ RPO: 0 (almost no data loss)

Point-in-time recovery
  ├─ Transaction logs (7 days)
  ├─ Restore to any point in time
  └─ Testing: Monthly DR drill
```

---

## D.6 Ước Tính Dung Lượng Lưu Trữ

### D.6.1 Dữ Liệu Dự Kiến

Giả sử: 100,000 users, 10 khoản vay/user/năm

| Table | Rows | Disk |
|-------|------|------|
| customers | 100K | 50 MB |
| credit_scores | 1M | 200 MB |
| loans | 1M | 200 MB |
| overdraft_limits | 100K | 50 MB |
| repayment_schedules | 10M | 1 GB |
| payments | 5M | 500 MB |
| approvals | 1M | 200 MB |
| limit_increase_proposals | 500K | 100 MB |
| audit_logs | 50M | 5 GB |
| **Total** | **~70M** | **~7.5 GB** |

### D.6.2 Dung Lượng Theo Service

| Database | Dung lượng | Backup (30 ngày) | Total |
|----------|-----------|------------------|-------|
| app_db | 1.5 GB | 45 GB | 46.5 GB |
| credit_db | 500 MB | 15 GB | 15.5 GB |
| approval_db | 500 MB | 15 GB | 15.5 GB |
| list_db | 100 MB | 3 GB | 3.1 GB |
| loan_db | 2 GB | 60 GB | 62 GB |
| notification_db | 500 MB | 15 GB | 15.5 GB |
| **Total** | **5.1 GB** | **153 GB** | **158.1 GB** |

### D.6.3 Dung Lượng Cache & MQ

| Component | Dung lượng | Ghi chú |
|-----------|-----------|---------|
| Redis | 4 GB | maxmemory |
| Kafka | 50 GB | 7 days retention |
| Elasticsearch | 100 GB | Logs & metrics |
| **Total** | **154 GB** | |

### D.6.4 Tổng Dung Lượng

```
Database:      ~160 GB (với backup)
Cache + MQ:    ~154 GB
Object Storage: ~200 GB (backups, logs, audit)
─────────────────────────────
Total:         ~514 GB

→ Khuyến nghị: 1 TB storage cho năm đầu
```

---

## D.7 Data Retention & Archival

### D.7.1 Retention Policy

| Dữ liệu | Retention | Archival |
|---------|-----------|----------|
| Customers | Vĩnh viễn | - |
| Loans | 7 năm (pháp lý) | S3 Glacier |
| Payments | 7 năm (pháp lý) | S3 Glacier |
| Audit logs | 7 năm (pháp lý) | S3 Glacier |
| Credit scores | 2 năm | S3 Glacier |
| Notifications | 1 năm | S3 Glacier |
| Application logs | 30 ngày | S3 Glacier |
| Cache | TTL-based | - |
| Kafka events | 7 ngày | - |

### D.7.2 Archival Process

```
Production DB
  ↓
Daily: Backup → S3 (hot)
  ↓
Monthly: Archive → S3 Glacier (cold)
  ↓
Quarterly: Verify archive integrity
  ↓
Annually: Test restore from archive
```

---

## D.8 Data Security

### D.8.1 Encryption

```
At Rest:
  ├─ PostgreSQL: Transparent Data Encryption (TDE)
  ├─ Redis: Encryption at rest
  ├─ Kafka: Encryption at rest
  ├─ S3: Server-side encryption (SSE-KMS)
  └─ Keys: AWS KMS / HashiCorp Vault

In Transit:
  ├─ PostgreSQL: SSL/TLS
  ├─ Redis: TLS
  ├─ Kafka: TLS
  ├─ S3: HTTPS
  └─ All: TLS 1.2+
```

### D.8.2 PII Data Protection

```
Dữ liệu nhạy cảm (PII):
  ├─ Tên khách hàng
  ├─ Lương
  ├─ Số tài khoản
  ├─ Lịch sử tín dụng
  └─ Thông tin liên hệ

Biện pháp:
  ├─ Field-level encryption (AES-256)
  ├─ PII masking trong logs
  ├─ Access control (RBAC)
  ├─ Audit logging cho data access
  └─ Tuân thủ pháp luật Việt Nam
```

---

## D.9 Backup & Restore

### D.9.1 Backup Schedule

| Loại Backup | Frequency | Thời điểm | Retention |
|------------|-----------|----------|-----------|
| Full backup | Hàng ngày | 1 AM UTC | 30 ngày |
| WAL archiving | Liên tục | Real-time | 7 ngày |
| Replication | Real-time | Continuous | - |
| Test restore | Hàng tuần | Chủ nhật | - |

### D.9.2 Restore Procedure

```
1. Xác định thời điểm restore (point-in-time)
2. Chọn backup phù hợp
3. Restore full backup
4. Apply WAL logs đến thời điểm mong muốn
5. Verify data consistency
6. Switch application to restored DB
7. Monitor metrics
8. Post-restore review
```

---

## D.10 Storage Monitoring

### D.10.1 Metrics Cần Theo Dõi

| Metric | Threshold | Action |
|--------|-----------|--------|
| Disk usage | > 80% | 🟡 Alert |
| Disk usage | > 90% | 🔴 Page on-call |
| DB connections | > 80% pool | 🟡 Alert |
| Replication lag | > 5s | 🟡 Alert |
| Cache hit rate | < 80% | 🟡 Review |
| Kafka lag | > 1000 messages | 🟡 Alert |
| Backup success | 100% | 🔴 Fail → Alert |

### D.10.2 Storage Alerts

```
Alert: Disk usage > 80%
  ├─ Check disk usage
  ├─ Clean old logs
  ├─ Archive old data
  └─ Scale up if needed

Alert: Backup failed
  ├─ Check backup logs
  ├─ Retry backup
  ├─ Investigate root cause
  └─ Verify data integrity
```

---

# PHẦN E: SECURITIES DESIGN (Thiết Kế Bảo Mật)

## E.1 Mô Hình Bảo Mật Tổng Quan

### E.1.1 Defense in Depth (Phòng Thủ Theo Chiều Sâu)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Layer 1: Network Security                        │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  - WAF (Web Application Firewall)                           │    │
│  │  - DDoS Protection                                          │    │
│  │  - Network ACLs & Security Groups                           │    │
│  │  - Private VPC / Subnet                                      │    │
│  └─────────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│                    Layer 2: Transport Security                      │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  - TLS 1.2+ cho mọi kết nối                                 │    │
│  │  - SSL Termination tại Load Balancer                        │    │
│  │  - mTLS giữa các services                                   │    │
│  └─────────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│                    Layer 3: Authentication                          │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  - JWT tokens (access + refresh)                            │    │
│  │  - OAuth 2.0 / OpenID Connect                                │    │
│  │  - Device fingerprint                                       │    │
│  │  - Session management                                       │    │
│  └─────────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│                    Layer 4: Authorization (RBAC)                    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  - Role-based access control                                │    │
│  │  - Scope validation                                         │    │
│  │  - Resource ownership                                       │    │
│  │  - Data-level permissions                                   │    │
│  └─────────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│                    Layer 5: Data Protection                         │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  - Encryption at rest (AES-256)                             │    │
│  │  - Encryption in transit (TLS 1.2+)                         │    │
│  │  - Field-level encryption cho PII                            │    │
│  │  - PII masking trong logs                                   │    │
│  └─────────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│                    Layer 6: Audit & Monitoring                      │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  - Audit log tất cả giao dịch                               │    │
│  │  - Suspicious activity alerts                               │    │
│  │  - Anomaly detection                                        │    │
│  │  - Regular audit reviews                                    │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

### E.1.2 Nguyên Tắc Bảo Mật

| Nguyên tắc | Mô tả | Implementation |
|-----------|------|-----------------|
| **Least Privilege** | Chỉ cấp quyền tối thiểu cần thiết | RBAC, IAM roles |
| **Fail-Closed** | Từ chối khi không chắc chắn | Credit Scoring/CIC down → đóng hồ sơ |
| **Defense in Depth** | Nhiều lớp bảo vệ | 6 lớp bảo mật |
| **Secure by Default** | Bảo mật là mặc định | Encryption, HTTPS mặc định |
| **Zero Trust** | Không tin tưởng bất kỳ ai | mTLS, xác thực mọi request |
| **Separation of Duties** | Tách biệt quyền hạn | Kiểm soát kép phê duyệt |
| **Auditability** | Mọi hành động đều ghi log | Audit log đầy đủ |

---

## E.2 Authentication & Authorization

### E.2.1 Authentication Flow

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────┐
│  Client  │────▶│ API Gateway  │────▶│ Auth Service │────▶│   DB     │
│          │     │              │     │              │     │          │
└──────────┘     └──────────────┘     └──────────────┘     └──────────┘
     │                  │                    │
     │ 1. Login         │                    │
     │─────────────────▶│                    │
     │                  │ 2. Validate        │
     │                  │ credentials        │
     │                  │───────────────────▶│
     │                  │                    │ 3. Verify
     │                  │                    │──────────▶
     │                  │ 4. Return JWT      │
     │                  │◀───────────────────│
     │ 5. Return JWT    │                    │
     │◀─────────────────│                    │
     │                  │                    │
     │ 6. API Request + JWT                  │
     │─────────────────▶│                    │
     │                  │ 7. Validate JWT    │
     │                  │ 8. Check RBAC      │
     │                  │ 9. Forward request │
     │                  │───────────────────▶│
```

### E.2.2 JWT Token Design

```json
// Access Token (15 phút)
{
  "sub": "cust_123",
  "role": "customer",
  "permissions": ["application:create", "application:view_own"],
  "iss": "micro-lending-auth",
  "aud": "micro-lending-api",
  "exp": 1723543200,
  "iat": 1723542300,
  "jti": "token_id_123"
}

// Refresh Token (7 ngày)
{
  "sub": "cust_123",
  "type": "refresh",
  "iss": "micro-lending-auth",
  "aud": "micro-lending-api",
  "exp": 1724147100,
  "iat": 1723542300,
  "jti": "refresh_token_id_456"
}
```

### E.2.3 Token Lifecycle

```
1. Login → Nhận access token (15 phút) + refresh token (7 ngày)
2. Access token hết hạn → Dùng refresh token để lấy token mới
3. Refresh token hết hạn → Yêu cầu đăng nhập lại
4. Logout → Revoke cả access và refresh token
5. Phát hiện bất thường → Revoke tất cả tokens
```

### E.2.4 RBAC (Role-Based Access Control)

#### Ma Trận Phân Quyền Chi Tiết

```
Role     | View Applications | Approve | Manage Lists | View Reports | Manage Users
---------|-------------------|---------|--------------|--------------|-------------
Customer | ✓ (own)           | ✗       | ✗            | ✗            | ✗
CS       | ✓ others          | ✓       | ✗            | ✗            | ✗
Ops      | ✓ others          | ✗       | ✓            | ✗            | ✗
Risk     | ✓ all             | ✓       | ✓            | ✓            | ✗
Admin    | ✓ all             | ✓       | ✓            | ✓            | ✓
```

#### Phân Quyền Phê Duyệt (Approval Authority)

```
Authority Level | Max Limit    | Requires Dual Control | Vai trò
----------------|--------------|----------------------|--------
Level 1         | ≤ 20M VND    | Không                | CS
Level 2         | ≤ 50M VND    | Không                | Risk
Level 3         | ≤ 100M VND   | Có (≥ 50M)           | Risk Manager
Level 4         | ≤ 100M VND   | Có (≥ 50M)           | Admin
```

#### Kiểm Soát Kép (Dual Control)

```
Hạn mức ≥ 50M VND:
  1. Người phê duyệt 1 (Level 3+) phê duyệt
  2. Người phê duyệt 2 (Level 3+, khác người 1) xác nhận
  3. Cả hai phải có phân quyền đủ
  4. Audit log ghi nhận cả hai hành động
```

### E.2.5 Permission Matrix cho APIs

```
API Endpoint                          | Customer | CS  | Ops | Risk | Admin
--------------------------------------|----------|-----|-----|------|------
POST /applications/apply              | ✓        | ✓   | ✗   | ✓    | ✓
GET /applications/:id                 | ✓ (own)  | ✓   | ✓   | ✓    | ✓
POST /loans/:id/disburse              | ✗        | ✓   | ✗   | ✓    | ✓
POST /overdrafts/:id/activate         | ✗        | ✓   | ✗   | ✓    | ✓
POST /credit-score/calculate          | ✗        | ✓   | ✗   | ✓    | ✓
POST /approvals/evaluate              | ✗        | ✗   | ✗   | ✓    | ✓
POST /approvals/:id/approve           | ✗        | ✓   | ✗   | ✓    | ✓
POST /approvals/:id/reject            | ✗        | ✓   | ✗   | ✓    | ✓
POST /lists/blacklist                 | ✗        | ✗   | ✓   | ✓    | ✓
POST /lists/whitelist                 | ✗        | ✗   | ✓   | ✓    | ✓
POST /payments/process                | ✓        | ✓   | ✗   | ✓    | ✓
POST /limit-increase/propose          | ✗        | ✗   | ✗   | ✓    | ✓
GET /reports/*                        | ✗        | ✗   | ✗   | ✓    | ✓
```

---

## E.3 Data Encryption

### E.3.1 Encryption Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    Encryption Layers                         │
│                                                             │
│  Layer 1: Database Level                                    │
│    ├─ PostgreSQL: Transparent Data Encryption (TDE)         │
│    ├─ Redis: Encryption at rest                             │
│    ├─ Kafka: Encryption at rest                             │
│    └─ S3: Server-side encryption (SSE-KMS)                  │
│                                                             │
│  Layer 2: Field-Level Encryption                            │
│    ├─ Tên khách hàng → AES-256-GCM                          │
│    ├─ Lương → AES-256-GCM                                   │
│    ├─ Số tài khoản → AES-256-GCM                            │
│    ├─ Số điện thoại → AES-256-GCM                           │
│    └─ Email → AES-256-GCM                                   │
│                                                             │
│  Layer 3: Transport Encryption                              │
│    ├─ HTTPS/TLS 1.2+ cho mọi API                            │
│    ├─ mTLS giữa các services                                │
│    ├─ SSL/TLS cho PostgreSQL, Redis, Kafka                  │
│    └─ TLS cho S3                                            │
│                                                             │
│  Layer 4: Key Management                                    │
│    ├─ AWS KMS / HashiCorp Vault                             │
│    ├─ Key rotation: 90 ngày                                 │
│    ├─ Key versioning                                        │
│    └─ HSM (Hardware Security Module) cho master keys        │
└─────────────────────────────────────────────────────────────┘
```

### E.3.2 Field-Level Encryption

```sql
-- Ví dụ: Mã hóa trường nhạy cảm
CREATE TABLE customer_secure_data (
    id              UUID PRIMARY KEY,
    customer_id     UUID NOT NULL,
    name_encrypted  BYTEA NOT NULL,      -- AES-256-GCM encrypted
    salary_encrypted BYTEA NOT NULL,     -- AES-256-GCM encrypted
    phone_encrypted BYTEA NOT NULL,      -- AES-256-GCM encrypted
    email_encrypted BYTEA NOT NULL,      -- AES-256-GCM encrypted
    encryption_key_id VARCHAR(100) NOT NULL,  -- Tham chiếu KMS key version
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Encryption/Decryption qua application layer
-- Không lưu plaintext trong database
```

### E.3.3 Key Management

| Key Type | Mục đích | Rotation | Storage |
|----------|---------|----------|---------|
| **Master Key** | Mã hóa các keys khác | 1 năm | HSM / KMS |
| **Data Encryption Key (DEK)** | Mã hóa dữ liệu | 90 ngày | KMS |
| **JWT Signing Key** | Ký tokens | 30 ngày | Vault |
| **API Keys** | Xác thực service | 90 ngày | Vault |
| **Database Credentials** | Kết nối DB | 90 ngày | Vault |

### E.3.4 PII Data Protection

```
Dữ liệu nhạy cảm (PII):
  ├─ Tên khách hàng
  ├─ Lương
  ├─ Số tài khoản
  ├─ Số điện thoại
  ├─ Email
  ├─ Lịch sử tín dụng
  └─ Thông tin liên hệ

Biện pháp bảo vệ:
  ├─ Field-level encryption (AES-256-GCM)
  ├─ PII masking trong logs (ví dụ: 0912***123)
  ├─ Access control (RBAC + data-level permissions)
  ├─ Audit logging cho mọi data access
  ├─ Data minimization (chỉ thu thập dữ liệu cần thiết)
  └─ Tuân thủ pháp luật Việt Nam về bảo vệ dữ liệu cá nhân
```

---

## E.4 API Security

### E.4.1 API Security Measures

```
┌─────────────────────────────────────────────────────────────┐
│                    API Security Layers                       │
│                                                             │
│  1. Rate Limiting                                           │
│     ├─ Per user: 100 requests/phút                          │
│     ├─ Per IP: 1000 requests/phút                           │
│     ├─ Per endpoint: tùy chỉnh                              │
│     └─ Response: 429 Too Many Requests                      │
│                                                             │
│  2. Input Validation                                        │
│     ├─ JSON schema validation                               │
│     ├─ SQL injection prevention (ORM + parameterized)       │
│     ├─ XSS prevention (output encoding)                     │
│     ├─ CSRF protection (tokens)                             │
│     └─ Size limits (max request body)                       │
│                                                             │
│  3. Authentication                                          │
│     ├─ JWT validation (signature, expiry, issuer)           │
│     ├─ Token revocation                                     │
│     └─ Device fingerprint                                   │
│                                                             │
│  4. Authorization                                           │
│     ├─ RBAC enforcement                                     │
│     ├─ Resource ownership check                             │
│     └─ Data-level permissions                               │
│                                                             │
│  5. Security Headers                                        │
│     ├─ Content-Security-Policy                              │
│     ├─ X-Content-Type-Options                               │
│     ├─ X-Frame-Options                                      │
│     ├─ Strict-Transport-Security                            │
│     └─ Cache-Control                                        │
└─────────────────────────────────────────────────────────────┘
```

### E.4.2 Rate Limiting Configuration

```yaml
# Rate Limiting Rules
rate_limits:
  default:
    requests: 100
    period: 60s
  auth:
    login:
      requests: 5
      period: 60s
    refresh:
      requests: 10
      period: 60s
  applications:
    apply:
      requests: 10
      period: 60s
  payments:
    process:
      requests: 20
      period: 60s
  credit_score:
    calculate:
      requests: 10
      period: 60s
```

### E.4.3 Input Validation Rules

| Field | Validation Rule | Error Code |
|-------|---------------|------------|
| Customer ID | UUID format, tồn tại | `INVALID_CUSTOMER` |
| Amount | Positive, ≤ 100M VND | `LIMIT_EXCEEDED` |
| Term | ≤ 84 tháng (tín chấp) | `TERM_EXCEEDED` |
| Salary | Positive number | `VALIDATION_ERROR` |
| Credit Score | 300-850 | `VALIDATION_ERROR` |
| Interest Rate | 0-100% | `VALIDATION_ERROR` |
| Idempotency Key | UUID format, unique | `DUPLICATE_PAYMENT` |

---

## E.5 Network Security

### E.5.1 Network Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Internet                               │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│              WAF (Web Application Firewall)                 │
│         (DDoS protection, OWASP Top 10 rules)               │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│              Load Balancer (HTTPS/TLS 1.2+)                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│              Public Subnet                                  │
│         ┌─────────────────────────────────────┐             │
│         │      API Gateway (Kong)             │             │
│         └─────────────────────────────────────┘             │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│              Private Subnet                                 │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐    │
│  │ App    │ │ Credit │ │Approval│ │White/  │ │ Loan   │    │
│  │ Svc    │ │ Scoring│ │ Svc    │ │Black   │ │ Mgmt   │    │
│  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Data Subnet (DB, Cache, MQ - No public access)     │    │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐        │    │
│  │  │PostgreSQL│ │ Redis │ │ Kafka │ │Elastic │        │    │
│  │  └────────┘ └────────┘ └────────┘ └────────┘        │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### E.5.2 Security Groups & Network ACLs

```yaml
# Security Group Rules
security_groups:
  load_balancer:
    inbound:
      - port: 443
        source: 0.0.0.0/0
        protocol: TCP
  api_gateway:
    inbound:
      - port: 443
        source: load_balancer_sg
        protocol: TCP
  application_services:
    inbound:
      - port: 8000
        source: api_gateway_sg
        protocol: TCP
  database:
    inbound:
      - port: 5432
        source: application_services_sg
        protocol: TCP
  redis:
    inbound:
      - port: 6379
        source: application_services_sg
        protocol: TCP
  kafka:
    inbound:
      - port: 9092
        source: application_services_sg
        protocol: TCP
```

### E.5.3 mTLS giữa các Services

```
Service A ──(mTLS)──▶ Service B

Mỗi service có:
  ├─ Client certificate (xác thực service)
  ├─ Server certificate (xác thực server)
  ├─ CA (Certificate Authority) nội bộ
  └─ Certificate rotation: 90 ngày
```

---

## E.6 Application Security (OWASP Top 10)

### E.6.1 OWASP Top 10 Mitigation

| OWASP Risk | Mitigation | Implementation |
|-----------|-----------|----------------|
| **A01: Broken Access Control** | RBAC, resource ownership | JWT + permission check |
| **A02: Cryptographic Failures** | AES-256, TLS 1.2+ | Field-level encryption |
| **A03: Injection** | ORM, parameterized queries | SQLAlchemy/Django ORM |
| **A04: Insecure Design** | Security review, threat modeling | Design review checklist |
| **A05: Security Misconfiguration** | Secure defaults, hardening | CIS benchmarks |
| **A06: Vulnerable Components** | Dependency scanning | Snyk, npm audit |
| **A07: Auth Failures** | Strong auth, MFA | JWT + refresh tokens |
| **A08: Data Integrity Failures** | Signatures, checksums | JWT signature, idempotency |
| **A09: Logging Failures** | Audit logging, monitoring | ELK Stack, audit logs |
| **A10: SSRF** | URL validation, allowlist | Network segmentation |

### E.6.2 Security Testing

```
CI/CD Pipeline Security Gates:
  ├─ SAST: SonarQube, Snyk
  ├─ DAST: OWASP ZAP
  ├─ Dependency scanning: npm audit, pip safety
  ├─ Container scanning: Trivy, Clair
  ├─ Secrets scanning: git-secrets, truffleHog
  └─ OWASP Top 10 scan

Production Security:
  ├─ Penetration testing (quarterly)
  ├─ Vulnerability scanning (weekly)
  ├─ Security audit (annual)
  └─ Bug bounty program (optional)
```

### E.6.3 Security Headers

```yaml
security_headers:
  Content-Security-Policy: "default-src 'self'"
  X-Content-Type-Options: "nosniff"
  X-Frame-Options: "DENY"
  Strict-Transport-Security: "max-age=31536000; includeSubDomains"
  X-XSS-Protection: "1; mode=block"
  Referrer-Policy: "strict-origin-when-cross-origin"
  Permissions-Policy: "geolocation=(), microphone=(), camera=()"
  Cache-Control: "no-store"
```

---

## E.7 Audit & Compliance

### E.7.1 Audit Logging

```sql
-- Bảng audit_logs
CREATE TABLE audit_logs (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID,
    user_id       UUID,
    action        VARCHAR(50) NOT NULL,
    resource      VARCHAR(100) NOT NULL,
    resource_id   UUID,
    timestamp     TIMESTAMPTZ DEFAULT NOW(),
    ip_address    INET,
    user_agent    TEXT,
    result        VARCHAR(20) NOT NULL,  -- 'SUCCESS', 'FAILURE', 'DENIED'
    details       JSONB,
    request_id    VARCHAR(100)
);

-- Indexes
CREATE INDEX idx_audit_customer ON audit_logs(customer_id);
CREATE INDEX idx_audit_timestamp ON audit_logs(timestamp);
CREATE INDEX idx_audit_action ON audit_logs(action);
CREATE INDEX idx_audit_user ON audit_logs(user_id);
```

### E.7.2 Actions Cần Audit

| Nhóm | Actions |
|------|---------|
| **Applications** | apply, view, update, cancel |
| **Approvals** | evaluate, approve, reject, escalate |
| **Loans** | disburse, activate, view |
| **Payments** | process, retry, fail |
| **Lists** | add_blacklist, remove_blacklist, add_whitelist, remove_whitelist |
| **Credit Scores** | calculate, refresh, view |
| **Limit Proposals** | propose, accept, reject |
| **Admin** | user_management, config_change, data_access |
| **Auth** | login, logout, token_refresh, token_revoke |

### E.7.3 Audit Log Retention

```
Audit Logs:
  ├─ Hot storage (Elasticsearch): 30 ngày
  ├─ Warm storage (S3): 6 tháng
  ├─ Cold storage (S3 Glacier): 7 năm (pháp lý)
  └─ Immutable: WORM (Write Once Read Many) storage
```

### E.7.4 Compliance Requirements

| Yêu cầu | Implementation | Validation |
|---------|---------------|------------|
| **Luật ngân hàng Việt Nam** | Tuân thủ quy định SBV/NHNN | Legal review |
| **Bảo vệ dữ liệu cá nhân** | Encryption, access control | Data protection audit |
| **Audit trail** | Audit log đầy đủ | Audit review |
| **Data retention** | Retention policy | Compliance check |
| **GDPR (nếu áp dụng)** | Data protection | GDPR assessment |

---

## E.8 Secrets Management

### E.8.1 Secrets Inventory

| Secret | Lưu Trữ | Access | Rotation |
|--------|---------|--------|----------|
| Database passwords | Vault / Secrets Manager | IAM roles | 90 ngày |
| API keys (Credit Scoring) | Vault | Restricted | 90 ngày |
| API keys (CIC) | Vault | Restricted | 90 ngày |
| JWT signing keys | Vault | Restricted | 30 ngày |
| Encryption keys | KMS | IAM roles | 90 ngày |
| Service-to-service tokens | Vault | Service accounts | 30 ngày |
| SMTP credentials | Vault | Notification service | 90 ngày |

### E.8.2 Secrets Access Flow

```
Application
  ├─ Khởi động → Lấy secrets từ Vault
  ├─ Cache secrets trong memory (không lưu disk)
  ├─ Renew secrets định kỳ
  └─ Không log secrets

Vault Policies:
  ├─ application-service: đọc app_db, redis
  ├─ credit-scoring-service: đọc credit_db, credit_scoring_api
  ├─ approval-service: đọc approval_db
  ├─ loan-management-service: đọc loan_db, core_banking_api
  └─ notification-service: đọc notif_db, smtp
```

### E.8.3 Secrets Scanning

```bash
# CI/CD Pipeline
git-secrets --scan
truffleHog scan
gitleaks detect

# Fail criteria
❌ Fail nếu tìm thấy bất kỳ secret nào trong code
```

---

## E.9 Security Monitoring & Incident Response

### E.9.1 Security Monitoring

```
Security Metrics:
  ├─ Failed login attempts
  ├─ Brute force attempts
  ├─ Unauthorized access attempts
  ├─ API abuse (rate limit violations)
  ├─ Suspicious IP addresses
  ├─ Anomaly detection (unusual patterns)
  └─ Data access anomalies

Alerting:
  ├─ Failed logins > 5/phút → Alert
  ├─ Unauthorized access > 10/phút → Alert
  ├─ Rate limit violations > 100/phút → Alert
  └─ Anomaly detected → Review
```

### E.9.2 Incident Response Plan

```
1. Detection
   ├─ Monitoring alerts
   ├─ User reports
   └─ Security scanning

2. Triage (15 phút)
   ├─ Xác định mức độ nghiêm trọng
   ├─ Xác định phạm vi ảnh hưởng
   └─ Phân loại: P0/P1/P2/P3

3. Containment (1 giờ)
   ├─ Cô lập hệ thống bị ảnh hưởng
   ├─ Revoke compromised credentials
   └─ Block malicious IPs

4. Eradication (4 giờ)
   ├─ Xác định root cause
   ├─ Patch vulnerabilities
   └─ Remove malicious artifacts

5. Recovery (8 giờ)
   ├─ Restore từ backup sạch
   ├─ Verify system integrity
   └─ Monitor for recurrence

6. Post-Incident (24 giờ)
   ├─ Post-mortem report
   ├─ Update security controls
   └─ Update incident response plan
```

### E.9.3 Security Incident Severity

| Severity | Mô tả | Response Time | Ví dụ |
|----------|-------|---------------|-------|
| **P0** | Critical - Data breach | 15 phút | Rò rỉ dữ liệu khách hàng |
| **P1** | High - Service compromise | 1 giờ | Unauthorized admin access |
| **P2** | Medium - Limited impact | 4 giờ | Brute force attempt |
| **P3** | Low - Minor issue | 24 giờ | Suspicious scan |

---

# PHẦN F: CONFIGURATION DESIGN (Thiết Kế Cấu Hình)

## F.1 Nguyên Tắc Quản Lý Cấu Hình

### F.1.1 Configuration Management Principles

| Nguyên tắc | Mô tả | Implementation |
|-----------|------|-----------------|
| **12-Factor App** | Cấu hình qua environment variables | Không hardcode |
| **Environment Separation** | Dev/Staging/Prod riêng biệt | Config per environment |
| **Version Control** | Cấu hình được quản lý phiên bản | Git + Config files |
| **Secrets Separation** | Secrets không nằm trong code | Vault / Secrets Manager |
| **Centralized Management** | Quản lý tập trung | Config Service / Consul |
| **Auditability** | Mọi thay đổi cấu hình được ghi log | Audit trail |
| **Rollback Capability** | Có thể rollback cấu hình | Versioned configs |

### F.1.2 Cấu Trúc Cấu Hình

```
config/
├── base/                          # Cấu hình chung
│   ├── application.yaml
│   ├── database.yaml
│   ├── redis.yaml
│   ├── kafka.yaml
│   └── security.yaml
├── development/                   # Cấu hình Dev
│   ├── application.yaml
│   ├── database.yaml
│   └── secrets.env
├── staging/                       # Cấu hình Staging
│   ├── application.yaml
│   ├── database.yaml
│   └── secrets.env
└── production/                    # Cấu hình Production
    ├── application.yaml
    ├── database.yaml
    └── secrets.env (Vault)
```

---

## F.2 Cấu Hình Theo Môi Trường

### F.2.1 Environment Configuration Matrix

| Cấu hình | Development | Staging | Production |
|----------|------------|---------|------------|
| **Log level** | DEBUG | INFO | WARN |
| **Debug mode** | true | false | false |
| **Database** | Local PostgreSQL | RDS PostgreSQL | RDS PostgreSQL HA |
| **Redis** | Local | ElastiCache | ElastiCache Cluster |
| **Kafka** | Local | MSK | MSK Cluster |
| **API Gateway** | Local Kong | Kong | Kong HA |
| **Rate limiting** | Thấp | Trung bình | Cao |
| **Encryption** | Disabled | Enabled | Enabled |
| **Monitoring** | Basic | Full | Full + Alerting |

### F.2.2 Environment Variables

```yaml
# Ví dụ: application-service configuration
application:
  name: application-service
  port: 8000
  environment: ${ENV:development}
  log_level: ${LOG_LEVEL:INFO}
  debug: ${DEBUG:false}

database:
  host: ${DB_HOST:localhost}
  port: ${DB_PORT:5432}
  name: ${DB_NAME:app_db}
  user: ${DB_USER:app_user}
  password: ${DB_PASSWORD}  # Từ Vault/Secrets Manager
  max_connections: ${DB_MAX_CONNECTIONS:50}
  min_connections: ${DB_MIN_CONNECTIONS:5}

redis:
  host: ${REDIS_HOST:localhost}
  port: ${REDIS_PORT:6379}
  password: ${REDIS_PASSWORD}
  max_connections: ${REDIS_MAX_CONNECTIONS:50}

kafka:
  bootstrap_servers: ${KAFKA_BOOTSTRAP_SERVERS:localhost:9092}
  group_id: ${KAFKA_GROUP_ID:application-service}
  auto_offset_reset: ${KAFKA_AUTO_OFFSET_RESET:earliest}
```

---

## F.3 Cấu Hình Service

### F.3.1 Application Service Configuration

```yaml
# application-service.yaml
service:
  name: application-service
  version: 1.0.0
  port: 8000

business_rules:
  max_loan_amount: 100000000        # 100M VND
  max_loan_term_months: 84          # 7 năm
  max_overdraft_limit: 100000000    # 100M VND
  income_multiplier: 10             # Hạn mức = lương × 10
  dti_threshold: 0.40               # 40% DTI
  dual_control_threshold: 50000000  # Kiểm soát kép ≥ 50M

interest_calculation:
  method: daily_balance             # Tính lãi trên dư nợ hàng ngày
  days_in_year: 365
  rounding: 2                       # 2 chữ số thập phân
  precision: 0.01                   # ±0.01 VND

integration:
  core_banking:
    base_url: ${CORE_BANKING_URL}
    timeout_ms: 10000
    retries: 2
    circuit_breaker:
      failure_threshold: 5
      timeout_ms: 30000
  credit_scoring:
    base_url: ${CREDIT_SCORING_URL}
    timeout_ms: 10000
    retries: 2
    fail_closed: true               # Đóng cửa an toàn khi down
```

### F.3.2 Credit Scoring Service Configuration

```yaml
# credit-scoring-service.yaml
service:
  name: credit-scoring-service
  version: 1.0.0
  port: 8001

credit_scoring:
  sources:
    - name: credit_scoring_system
      weight: 0.6                  # Trọng số 60%
      timeout_ms: 10000
      retries: 2
      fail_closed: true
    - name: cic
      weight: 0.4                  # Trọng số 40%
      timeout_ms: 10000
      retries: 2
      fail_closed: true

  score_range:
    min: 300
    max: 850

  dti:
    threshold: 0.40
    hard_reject: 0.50              # Từ chối nếu DTI > 50%

  cache:
    score_ttl_seconds: 86400       # 1 ngày
    pricing_ttl_seconds: 86400     # 1 ngày
```

### F.3.3 Approval Service Configuration

```yaml
# approval-service.yaml
service:
  name: approval-service
  version: 1.0.0
  port: 8002

approval:
  rules_engine: drools             # Rule engine
  dual_control:
    enabled: true
    threshold: 50000000            # ≥ 50M VND
  escalation:
    timeout_hours: 24              # Leo thang sau 24h
    max_escalation_level: 3

authority_levels:
  - level: 1
    max_limit: 20000000            # ≤ 20M
    requires_dual: false
  - level: 2
    max_limit: 50000000            # ≤ 50M
    requires_dual: false
  - level: 3
    max_limit: 100000000           # ≤ 100M
    requires_dual: true
```

### F.3.4 Loan Management Service Configuration

```yaml
# loan-management-service.yaml
service:
  name: loan-management-service
  version: 1.0.0
  port: 8004

repayment:
  schedule_generation: monthly
  grace_period_days: 3             # Thời gian gia hạn
  overdue_reminder_days: [1, 3, 7] # Nhắc nợ tăng cường
  early_repayment_penalty: 0       # Không phạt trả trước

payment:
  idempotency:
    enabled: true
    key_ttl_days: 90
  retry:
    max_retries: 3
    backoff: exponential
    initial_delay_ms: 1000

limit_increase:
  proposal:
    min_stable_months: 6           # ≥ 6 tháng thanh toán đúng hạn
    max_increase_percent: 50       # Tăng tối đa 50%
    proposal_expiry_days: 30       # Hết hạn sau 30 ngày
```

### F.3.5 Notification Service Configuration

```yaml
# notification-service.yaml
service:
  name: notification-service
  version: 1.0.0
  port: 8005

notification:
  channels:
    sms:
      provider: twilio
      enabled: true
      priority: high
    push:
      provider: firebase
      enabled: true
      priority: high
    email:
      provider: ses
      enabled: true
      priority: medium

  templates:
    payment_reminder:
      before_due_days: [3, 1]      # Nhắc trước 3 ngày và 1 ngày
    overdue_reminder:
      after_due_days: [1, 3, 7]    # Nhắc sau 1, 3, 7 ngày trễ
    limit_increase:
      immediate: true

  retry:
    max_retries: 3
    backoff: exponential
    initial_delay_ms: 5000
```

---

## F.4 Cấu Hình Database

### F.4.1 PostgreSQL Configuration

```yaml
# database.yaml
postgresql:
  common:
    max_connections: 200
    shared_buffers: 2GB
    effective_cache_size: 6GB
    work_mem: 16MB
    maintenance_work_mem: 512MB
    checkpoint_completion_target: 0.9
    wal_buffers: 16MB
    min_wal_size: 1GB
    max_wal_size: 4GB
    max_worker_processes: 8
    max_parallel_workers_per_gather: 4
    max_parallel_workers: 8
    max_parallel_maintenance_workers: 4

  databases:
    app_db:
      host: ${APP_DB_HOST}
      port: 5432
      name: app_db
      pool_size: 50
      min_pool_size: 10
      max_pool_size: 100
      ssl: required
    credit_db:
      host: ${CREDIT_DB_HOST}
      port: 5432
      name: credit_db
      pool_size: 30
      min_pool_size: 5
      max_pool_size: 50
      ssl: required
    approval_db:
      host: ${APPROVAL_DB_HOST}
      port: 5432
      name: approval_db
      pool_size: 30
      min_pool_size: 5
      max_pool_size: 50
      ssl: required
    list_db:
      host: ${LIST_DB_HOST}
      port: 5432
      name: list_db
      pool_size: 20
      min_pool_size: 5
      max_pool_size: 30
      ssl: required
    loan_db:
      host: ${LOAN_DB_HOST}
      port: 5432
      name: loan_db
      pool_size: 50
      min_pool_size: 10
      max_pool_size: 100
      ssl: required
    notification_db:
      host: ${NOTIF_DB_HOST}
      port: 5432
      name: notification_db
      pool_size: 20
      min_pool_size: 5
      max_pool_size: 30
      ssl: required

  connection_pooling:
    pg_bouncer:
      pool_mode: transaction
      max_client_conn: 1000
      default_pool_size: 50
      min_pool_size: 10
      reserve_pool_size: 5
      server_idle_timeout: 300
```

### F.4.2 Read Replica Configuration

```yaml
read_replicas:
  app_db:
    replicas: 2
    read_write_splitting: true
    critical_reads_to_master: true   # Idempotency check → Master
  loan_db:
    replicas: 2
    read_write_splitting: true
    critical_reads_to_master: true
  credit_db:
    replicas: 1
    read_write_splitting: true
  approval_db:
    replicas: 1
    read_write_splitting: true
```

---

## F.5 Cấu Hình Cache & Message Queue

### F.5.1 Redis Configuration

```yaml
# redis.yaml
redis:
  cluster:
    enabled: true
    nodes: 3
    replicas_per_node: 1
    cluster_node_timeout: 5000

  memory:
    maxmemory: 4GB
    maxmemory_policy: allkeys-lru
    maxmemory_samples: 10

  persistence:
    appendonly: yes
    appendfsync: everysec
    save:
      - "900 1"
      - "300 10"
      - "60 10000"

  security:
    requirepass: ${REDIS_PASSWORD}
    tls: true
    rename_commands:
      - "FLUSHALL"
      - "FLUSHDB"
      - "CONFIG"

  keys:
    customer_score:
      ttl_seconds: 86400           # 1 ngày
    blacklist:
      ttl_seconds: 3600            # 1 giờ
    whitelist:
      ttl_seconds: 3600            # 1 giờ
    loan:
      ttl_seconds: 300             # 5 phút
    pricing_tier:
      ttl_seconds: 86400           # 1 ngày
    application:
      ttl_seconds: 300             # 5 phút
    rate_limit:
      ttl_seconds: 60              # 1 phút
```

### F.5.2 Kafka Configuration

```yaml
# kafka.yaml
kafka:
  cluster:
    brokers: 3
    replication_factor: 3
    min_insync_replicas: 2

  topics:
    application-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168         # 7 ngày
    credit-score-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168
    approval-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168
    payment-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168
    notification-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168
    audit-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 720         # 30 ngày

  producer:
    acks: all
    retries: 3
    batch_size: 16384
    linger_ms: 5
    compression_type: lz4

  consumer:
    auto_offset_reset: earliest
    enable_auto_commit: false
    max_poll_records: 500
    session_timeout_ms: 30000
    heartbeat_interval_ms: 3000
```

---

## F.6 Cấu Hình Business Rules

### F.6.1 Pricing Tiers Configuration

```yaml
# pricing-tiers.yaml
pricing_tiers:
  unsecured_loan:
    - tier: A
      min_score: 750
      max_score: 850
      max_limit: 100000000         # 100M VND
      interest_rate: 0.008         # 0.8%/tháng
    - tier: B
      min_score: 700
      max_score: 749
      max_limit: 80000000          # 80M VND
      interest_rate: 0.010         # 1.0%/tháng
    - tier: C
      min_score: 650
      max_score: 699
      max_limit: 60000000          # 60M VND
      interest_rate: 0.012         # 1.2%/tháng
    - tier: D
      min_score: 600
      max_score: 649
      max_limit: 40000000          # 40M VND
      interest_rate: 0.015         # 1.5%/tháng
    - tier: E
      min_score: 550
      max_score: 599
      max_limit: 20000000          # 20M VND
      interest_rate: 0.018         # 1.8%/tháng
    - tier: F
      min_score: 300
      max_score: 549
      max_limit: 0                 # Từ chối
      interest_rate: 0.000

  overdraft:
    - tier: A
      min_score: 750
      max_score: 850
      max_limit: 100000000
      interest_rate: 0.010
    - tier: B
      min_score: 700
      max_score: 749
      max_limit: 80000000
      interest_rate: 0.012
    - tier: C
      min_score: 650
      max_score: 699
      max_limit: 60000000
      interest_rate: 0.014
    - tier: D
      min_score: 600
      max_score: 649
      max_limit: 40000000
      interest_rate: 0.017
    - tier: E
      min_score: 550
      max_score: 599
      max_limit: 20000000
      interest_rate: 0.020
    - tier: F
      min_score: 300
      max_score: 549
      max_limit: 0
      interest_rate: 0.000
```

### F.6.2 Approval Rules Configuration

```yaml
# approval-rules.yaml
approval_rules:
  - rule_name: "DTI_CHECK"
    description: "Kiểm tra tỷ lệ nợ trên thu nhập"
    condition:
      field: dti_ratio
      operator: "<="
      value: 0.40
    action: PASS
    priority: 100

  - rule_name: "MIN_CREDIT_SCORE"
    description: "Điểm tín dụng tối thiểu"
    condition:
      field: credit_score
      operator: ">="
      value: 550
    action: PASS
    priority: 90

  - rule_name: "BLACKLIST_CHECK"
    description: "Không nằm trong danh sách đen"
    condition:
      field: blacklist_flag
      operator: "=="
      value: false
    action: PASS
    priority: 100

  - rule_name: "EMPLOYMENT_CHECK"
    description: "Khách hàng đang đi làm hưởng lương"
    condition:
      field: employment_status
      operator: "=="
      value: "SALARIED"
    action: PASS
    priority: 80

  - rule_name: "MAX_AMOUNT_CHECK"
    description: "Hạn mức không vượt 100M VND"
    condition:
      field: amount
      operator: "<="
      value: 100000000
    action: PASS
    priority: 70

  - rule_name: "MAX_TERM_CHECK"
    description: "Thời hạn không vượt 7 năm (tín chấp)"
    condition:
      field: term
      operator: "<="
      value: 84
    action: PASS
    priority: 70
```

### F.6.3 DTI Thresholds Configuration

```yaml
# dti-config.yaml
dti:
  thresholds:
    - max_dti: 0.30
      action: APPROVE_FULL        # Duyệt hạn mức đầy đủ
    - max_dti: 0.40
      action: APPROVE_REDUCED     # Duyệt hạn mức giảm 20%
    - max_dti: 0.50
      action: APPROVE_REDUCED_50  # Duyệt hạn mức giảm 50%
    - max_dti: 1.00
      action: REJECT              # Từ chối

  calculation:
    include_existing_debt: true    # Bao gồm nợ hiện có
    include_new_loan: true         # Bao gồm khoản vay mới
    monthly_income_source: core_banking  # Lương từ ngân hàng lõi
```

### F.6.4 Limit Increase Rules Configuration

```yaml
# limit-increase-rules.yaml
limit_increase:
  eligibility:
    min_stable_months: 6           # ≥ 6 tháng thanh toán đúng hạn
    max_overdue_count: 0           # Không có khoản trễ hạn
    min_active_months: 12          # Khoản vay hoạt động ≥ 12 tháng

  proposal:
    max_increase_percent: 50       # Tăng tối đa 50%
    min_increase_amount: 5000000   # Tăng tối thiểu 5M VND
    proposal_expiry_days: 30       # Hết hạn sau 30 ngày
    max_active_proposals: 1        # Tối đa 1 đề xuất đang chờ

  recalculation:
    use_latest_credit_score: true  # Dùng điểm tín dụng mới nhất
    use_latest_salary: true        # Dùng lương mới nhất
    recheck_dti: true              # Kiểm tra lại DTI
```

---

## F.7 Feature Flags

### F.7.1 Feature Flag Configuration

```yaml
# feature-flags.yaml
feature_flags:
  unsecured_loan:
    enabled: true
    rollout_percent: 100

  overdraft:
    enabled: true
    rollout_percent: 100

  credit_scoring_integration:
    enabled: true
    rollout_percent: 100

  limit_increase_proposal:
    enabled: true
    rollout_percent: 50           # Triển khai dần 50%

  dual_control_approval:
    enabled: true
    rollout_percent: 100

  early_repayment_no_penalty:
    enabled: true
    rollout_percent: 100

  enhanced_reminder:
    enabled: false                # Chưa bật
    rollout_percent: 0
```

### F.7.2 Feature Flag Management

```
Feature Flag Service:
  ├─ Centralized management (LaunchDarkly / Config Service)
  ├─ Real-time updates
  ├─ A/B testing support
  ├─ Kill switch (tắt nhanh khi có sự cố)
  └─ Audit log cho mọi thay đổi

Rollout Strategy:
  1. Canary: 5% users → 2 tuần
  2. Gradual: 25% → 50% → 75%
  3. Full: 100%
  4. Rollback: Tắt ngay nếu có vấn đề
```

---

## F.8 Cấu Hình Monitoring & Alerting

### F.8.1 Monitoring Configuration

```yaml
# monitoring.yaml
prometheus:
  scrape_interval: 15s
  evaluation_interval: 15s
  retention: 15d

grafana:
  dashboards:
    - overview
    - services
    - database
    - business_metrics
    - security

alerting:
  rules:
    - name: "HighErrorRate"
      condition: "error_rate > 1%"
      severity: critical
      action: page_on_call

    - name: "HighResponseTime"
      condition: "p99_response_time > 3s"
      severity: warning
      action: alert_team

    - name: "DBConnectionPool"
      condition: "db_connections > 90%"
      severity: warning
      action: alert_team

    - name: "DiskSpace"
      condition: "disk_free < 10%"
      severity: critical
      action: page_on_call

    - name: "CreditScoringFailure"
      condition: "credit_scoring_error_rate > 5%"
      severity: warning
      action: alert_team

    - name: "PaymentFailure"
      condition: "payment_error_rate > 1%"
      severity: critical
      action: page_on_call

    - name: "Uptime"
      condition: "uptime < 99.5%"
      severity: critical
      action: page_on_call
```

### F.8.2 Logging Configuration

```yaml
# logging.yaml
logging:
  format: json
  level: ${LOG_LEVEL:INFO}

  fields:
    - timestamp
    - level
    - service
    - message
    - request_id
    - customer_id
    - duration_ms

  sensitive_fields:
    - password
    - token
    - api_key
    - salary
    - phone_number
    - email

  masking:
    enabled: true
    patterns:
      - pattern: "\\d{10,}"
        replacement: "***"
      - pattern: "[\\w.+-]+@[\\w-]+\\.[\\w.]+"
        replacement: "***@***"

  retention:
    hot_days: 30
    warm_days: 180
    cold_years: 7
```

---

## F.9 Configuration Versioning & Audit

### F.9.1 Configuration Versioning

```
Config Repository (Git):
  ├─ Branch per environment (dev, staging, prod)
  ├─ Tag per release (v1.0.0, v1.1.0)
  ├─ Code review cho mọi thay đổi
  ├─ CI validation (schema check, syntax check)
  └─ Rollback capability (git revert)

Config Service (Runtime):
  ├─ Versioned configs
  ├─ Hot reload
  ├─ Audit trail
  └─ Rollback support
```

### F.9.2 Configuration Audit

```sql
-- Bảng config_audit_log
CREATE TABLE config_audit_log (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    config_key    VARCHAR(200) NOT NULL,
    old_value     JSONB,
    new_value     JSONB,
    changed_by    UUID NOT NULL,
    changed_at    TIMESTAMPTZ DEFAULT NOW(),
    environment   VARCHAR(20) NOT NULL,
    reason        TEXT,
    request_id    VARCHAR(100)
);

-- Indexes
CREATE INDEX idx_config_audit_key ON config_audit_log(config_key);
CREATE INDEX idx_config_audit_time ON config_audit_log(changed_at);
CREATE INDEX idx_config_audit_env ON config_audit_log(environment);
```

### F.9.3 Configuration Change Process

```
1. Developer tạo change request
2. Code review (2 reviewers)
3. CI validation (schema, syntax, security scan)
4. Deploy to Dev → Test
5. Deploy to Staging → Test
6. Approval (Release Manager)
7. Deploy to Production
8. Verify (monitoring, smoke tests)
9. Audit log ghi nhận
10. Rollback plan sẵn sàng
```

---

## F.10 Configuration Checklist

### Security Configuration Checklist
- [ ] TLS 1.2+ cho mọi kết nối
- [ ] AES-256 encryption at rest
- [ ] Field-level encryption cho PII
- [ ] JWT tokens với expiry ngắn
- [ ] RBAC enforcement
- [ ] Rate limiting
- [ ] Secrets trong Vault (không trong code)
- [ ] Audit log đầy đủ
- [ ] Security headers
- [ ] Fail-closed behavior

### Service Configuration Checklist
- [ ] Environment variables (không hardcode)
- [ ] Config per environment (dev/staging/prod)
- [ ] Business rules configurable
- [ ] Timeout & retry configuration
- [ ] Circuit breaker configuration
- [ ] Feature flags
- [ ] Versioned configs
- [ ] Config audit trail

### Database Configuration Checklist
- [ ] Connection pooling (PgBouncer)
- [ ] Read replicas
- [ ] Backup schedule
- [ ] Retention policy
- [ ] Encryption at rest
- [ ] Indexing strategy
- [ ] Query timeout

### Monitoring Configuration Checklist
- [ ] Prometheus metrics
- [ ] Grafana dashboards
- [ ] Alert rules
- [ ] Log aggregation (ELK)
- [ ] Distributed tracing (Jaeger)
- [ ] Log masking cho PII
- [ ] Retention policy cho logs

---

## Phụ Lục: Checklist Thiết Kế

### Data Checklist
- [ ] Database per service
- [ ] ACID compliance
- [ ] Indexing trên cột truy vấn thường xuyên
- [ ] Idempotency key cho thanh toán
- [ ] Audit log cho mọi giao dịch
- [ ] Encryption at rest (AES-256)
- [ ] Backup hàng ngày
- [ ] Retention policy

### App Checklist
- [ ] 6 services riêng biệt
- [ ] API Gateway (Kong)
- [ ] RESTful API design
- [ ] Event-driven (Kafka)
- [ ] Circuit breaker pattern
- [ ] Retry strategy
- [ ] Fail-closed khi Credit Scoring/CIC down
- [ ] RBAC enforcement
- [ ] Audit logging

### Infrastructure Checklist
- [ ] Load balancer
- [ ] Auto-scaling (2-10 instances)
- [ ] CI/CD pipeline
- [ ] Monitoring (Prometheus + Grafana)
- [ ] Logging (ELK Stack)
- [ ] Tracing (Jaeger)
- [ ] Alerting (PagerDuty)
- [ ] Disaster recovery plan
- [ ] Security (WAF, TLS 1.2+)

### Storage Checklist
- [ ] PostgreSQL cho dữ liệu giao dịch
- [ ] Redis cho cache
- [ ] Kafka cho event streaming
- [ ] S3 cho backup & logs
- [ ] Read replicas
- [ ] Connection pooling (PgBouncer)
- [ ] Backup & restore procedure
- [ ] Data retention policy
- [ ] Storage monitoring