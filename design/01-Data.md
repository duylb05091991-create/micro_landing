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
