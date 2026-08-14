# Kiến Trúc Chi Tiết Từng Service

## 1. Tổng Quan

Tài liệu này mô tả chi tiết kiến trúc của từng service trong hệ thống Micro Lending, bao gồm trách nhiệm, API, luồng xử lý, database, và các quyết định kiến trúc.

## 2. Service 1: Application Service (Loan/Overdraft)

### 2.1 Trách Nhiệm

- Đăng ký khoản vay tín chấp & hạn mức thấu chi
- Xác thực khách hàng hiện hữu & hưởng lương
- Tính hạn mức (tối đa 100 triệu VND) và thời hạn (tối đa 7 năm)
- Tính lãi suất cá nhân hóa
- Giải ngân & kích hoạt hạn mức

### 2.2 API Design

```
POST   /api/v1/applications/apply
GET    /api/v1/applications/:id
GET    /api/v1/applications/customer/:customer_id
POST   /api/v1/loans/:id/disburse
POST   /api/v1/overdrafts/:id/activate
```

### 2.3 Luồng Xử Lý Đăng Ký

```
1. Nhận yêu cầu đăng ký
2. Xác thực khách hàng (Core Banking)
3. Kiểm tra danh sách trắng/đen (White/Black List Service)
   ├─ Trùng danh sách đen → Từ chối (BLACKLISTED_CUSTOMER)
   ├─ Trùng danh sách trắng → Ưu tiên xử lý
   └─ Không trùng → Xử lý bình thường
4. Tích hợp điểm tín dụng (Credit Scoring Service)
   ├─ Credit Scoring System (đồng bộ)
   ├─ CIC (đồng bộ)
   └─ Fail-closed nếu down
5. Tính hạn mức & lãi suất
   ├─ Hạn mức = MIN(Score-based, Income-based, 100M VND)
   ├─ Lãi suất = Tra cứu pricing_tiers theo điểm
   └─ Kiểm tra DTI
6. Gửi sự kiện ApplicationSubmitted → Kafka
7. Chuyển sang Approval Service
```

### 2.4 Database Schema

```sql
-- Bảng: customers
CREATE TABLE customers (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name              VARCHAR(255) NOT NULL,
    salary            DECIMAL(15,2) NOT NULL CHECK (salary > 0),
    employment_status VARCHAR(50) NOT NULL,
    credit_score      INTEGER,
    blacklist_flag    BOOLEAN DEFAULT FALSE,
    whitelist_flag    BOOLEAN DEFAULT FALSE,
    created_at        TIMESTAMPTZ DEFAULT NOW(),
    updated_at        TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: applications
CREATE TABLE applications (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL REFERENCES customers(id),
    type          VARCHAR(20) NOT NULL,
    amount        DECIMAL(15,2) NOT NULL CHECK (amount > 0),
    term          INTEGER,
    status        VARCHAR(30) NOT NULL DEFAULT 'DRAFT',
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT chk_amount_max CHECK (amount <= 100000000),
    CONSTRAINT chk_term_max CHECK (term IS NULL OR term <= 84)
);

-- Bảng: loans
CREATE TABLE loans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    application_id  UUID NOT NULL REFERENCES applications(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    amount          DECIMAL(15,2) NOT NULL CHECK (amount > 0),
    interest_rate   DECIMAL(5,4) NOT NULL,
    term            INTEGER NOT NULL CHECK (term <= 84),
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'PENDING_DISBURSEMENT',
    disbursed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: overdraft_limits
CREATE TABLE overdraft_limits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    application_id  UUID NOT NULL REFERENCES applications(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    limit_amount    DECIMAL(15,2) NOT NULL CHECK (limit_amount > 0),
    interest_rate   DECIMAL(5,4) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'PENDING_ACTIVATION',
    activated_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT chk_limit_max CHECK (limit_amount <= 100000000)
);
```

### 2.5 Sự Kiện

| Sự kiện | Loại | Mục đích |
|---------|------|----------|
| `ApplicationSubmitted` | Publish | Bắt đầu phê duyệt |
| `CreditScored` | Consume | Cập nhật hồ sơ |
| `Approved` | Consume | Kích hoạt khoản vay |
| `Rejected` | Consume | Từ chối hồ sơ |
| `LoanDisbursed` | Publish | Tạo lịch trả nợ |
| `OverdraftActivated` | Publish | Tạo lịch trả nợ |
| `LimitAccepted` | Consume | Áp dụng hạn mức mới |

### 2.6 Quality Gates

- Code coverage: ≥ 90%
- Response time: < 500ms
- Hạn mức tính toán chính xác: ≤ ±0.01 VND
- Xác thực khách hàng trước khi xử lý

---

## 3. Service 2: Credit Scoring Service

### 3.1 Trách Nhiệm

- Tích hợp điểm tín dụng từ Credit Scoring và CIC
- Lấy dữ liệu lương và lịch sử tín dụng từ ngân hàng lõi
- Ánh xạ điểm số sang hạn mức và lãi suất
- Kiểm tra DTI (Debt-to-Income Ratio)

### 3.2 API Design

```
POST   /api/v1/credit-score/calculate
GET    /api/v1/credit-score/:customer_id
POST   /api/v1/credit-score/refresh
```

### 3.3 Luồng Xử Lý Chấm Điểm

```
1. Nhận yêu cầu chấm điểm
2. Lấy dữ liệu lương từ Core Banking
3. Gọi Credit Scoring System API (đồng bộ)
4. Gọi CIC API (đồng bộ)
5. Tính điểm tổng hợp
   ├─ Điểm = Credit Scoring (60%) + CIC (40%)
   └─ Phạm vi: 300 - 850
6. Kiểm tra DTI
   ├─ DTI ≤ 30% → Duyệt hạn mức đầy đủ
   ├─ DTI ≤ 40% → Duyệt hạn mức giảm 20%
   ├─ DTI ≤ 50% → Duyệt hạn mức giảm 50%
   └─ DTI > 50% → Từ chối
7. Ánh xạ điểm → hạn mức & lãi suất (pricing_tiers)
8. Lưu kết quả & gửi sự kiện CreditScored → Kafka
9. Fail-closed nếu Credit Scoring/CIC down
```

### 3.4 Database Schema

```sql
-- Bảng: credit_scores
CREATE TABLE credit_scores (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id    UUID NOT NULL,
    score          INTEGER NOT NULL CHECK (score BETWEEN 300 AND 850),
    source         VARCHAR(30) NOT NULL,
    calculated_at  TIMESTAMPTZ DEFAULT NOW(),
    status         VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at     TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: dti_calculations
CREATE TABLE dti_calculations (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id    UUID NOT NULL,
    application_id UUID NOT NULL,
    total_debt     DECIMAL(15,2) NOT NULL,
    monthly_income DECIMAL(15,2) NOT NULL,
    dti_ratio      DECIMAL(5,4) NOT NULL,
    threshold      DECIMAL(5,4) NOT NULL,
    passed         BOOLEAN NOT NULL,
    calculated_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: pricing_tiers
CREATE TABLE pricing_tiers (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    min_score         INTEGER NOT NULL,
    max_score         INTEGER NOT NULL,
    max_limit         DECIMAL(15,2) NOT NULL,
    interest_rate     DECIMAL(5,4) NOT NULL,
    product_type      VARCHAR(20) NOT NULL,
    effective_from    DATE NOT NULL,
    effective_to      DATE,
    created_at        TIMESTAMPTZ DEFAULT NOW()
);
```

### 3.5 Sự Kiện

| Sự kiện | Loại | Mục đích |
|---------|------|----------|
| `CreditScored` | Publish | Cập nhật hồ sơ |

### 3.6 Quality Gates

- Credit scoring accuracy: backtesting > 85%
- Fail-closed khi Credit Scoring/CIC down
- Độ chính xác tính toán: ≤ ±0.01 VND
- Tích hợp đồng bộ trên luồng đăng ký

---

## 4. Service 3: Approval Service

### 4.1 Trách Nhiệm

- Đánh giá theo quy tắc (rule-based)
- Định tuyến phê duyệt theo phân quyền
- Kiểm tra phân quyền người phê duyệt
- Ghi nhận kết quả phê duyệt/từ chối
- Kiểm soát kép cho hạn mức cao

### 4.2 API Design

```
POST   /api/v1/approvals/evaluate
POST   /api/v1/approvals/:id/approve
POST   /api/v1/approvals/:id/reject
GET    /api/v1/approvals/:id
GET    /api/v1/approvals/queue/:approver_id
```

### 4.3 Luồng Xử Lý Phê Duyệt

```
1. Nhận hồ sơ từ Application Service
2. Đánh giá theo quy tắc (approval_rules)
   ├─ DTI_CHECK: DTI ≤ 40%
   ├─ MIN_CREDIT_SCORE: Điểm ≥ 550
   ├─ BLACKLIST_CHECK: Không trong danh sách đen
   ├─ EMPLOYMENT_CHECK: SALARIED
   ├─ MAX_AMOUNT_CHECK: ≤ 100M VND
   └─ MAX_TERM_CHECK: ≤ 84 tháng
3. Quy tắc không thông qua → Tự động từ chối
4. Quy tắc thông qua → Kiểm tra phân quyền
5. Định tuyến đến người phê duyệt có thẩm quyền
   ├─ Level 1: ≤ 20M VND (CS)
   ├─ Level 2: ≤ 50M VND (Risk)
   ├─ Level 3: ≤ 100M VND (Risk Manager)
   └─ Level 4: ≤ 100M VND (Admin)
6. Kiểm soát kép nếu hạn mức ≥ 50M VND
7. Ghi nhận kết quả & gửi sự kiện Approved/Rejected → Kafka
```

### 4.4 Database Schema

```sql
-- Bảng: approvals
CREATE TABLE approvals (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    application_id   UUID NOT NULL,
    rule_result      VARCHAR(20) NOT NULL,
    rule_details     JSONB,
    approver         UUID,
    authority_level  INTEGER,
    decision         VARCHAR(20),
    decision_note    TEXT,
    dual_control     BOOLEAN DEFAULT FALSE,
    dual_control_by  UUID,
    timestamp        TIMESTAMPTZ DEFAULT NOW(),
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at       TIMESTAMPTZ DEFAULT NOW(),
    updated_at       TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: approval_rules
CREATE TABLE approval_rules (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rule_name     VARCHAR(100) NOT NULL,
    description   TEXT,
    condition     JSONB NOT NULL,
    action        VARCHAR(20) NOT NULL,
    priority      INTEGER NOT NULL DEFAULT 100,
    is_active     BOOLEAN DEFAULT TRUE,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: approver_authority
CREATE TABLE approver_authority (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    approver_id     UUID NOT NULL,
    authority_level INTEGER NOT NULL,
    max_limit       DECIMAL(15,2) NOT NULL,
    requires_dual   BOOLEAN DEFAULT FALSE,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### 4.5 Sự Kiện

| Sự kiện | Loại | Mục đích |
|---------|------|----------|
| `ApplicationSubmitted` | Consume | Bắt đầu phê duyệt |
| `Approved` | Publish | Kích hoạt khoản vay |
| `Rejected` | Publish | Từ chối hồ sơ |

### 4.6 Quality Gates

- Rule evaluation accuracy: 100%
- RBAC enforcement: 100%
- Audit log tất cả hành động phê duyệt
- Kiểm soát kép cho hạn mức cao

---

## 5. Service 4: White/Black List Service

### 5.1 Trách Nhiệm

- Quản lý danh sách trắng & danh sách đen
- Kiểm tra danh sách khi đăng ký (cổng chặn)
- Từ chối khách hàng trong danh sách đen
- Ưu tiên khách hàng trong danh sách trắng

### 5.2 API Design

```
POST   /api/v1/lists/blacklist
POST   /api/v1/lists/whitelist
DELETE /api/v1/lists/blacklist/:customer_id
DELETE /api/v1/lists/whitelist/:customer_id
GET    /api/v1/lists/check/:customer_id
```

### 5.3 Luồng Xử Lý Kiểm Tra Danh Sách

```
1. Nhận yêu cầu kiểm tra
2. Kiểm tra cache (Redis)
   ├─ Cache hit → Trả về kết quả
   └─ Cache miss → Truy vấn database
3. Trùng danh sách đen → Trả về BLACKLISTED
4. Trùng danh sách trắng → Trả về WHITELISTED
5. Không trùng → Trả về NORMAL
6. Cập nhật cache
```

### 5.4 Database Schema

```sql
-- Bảng: blacklist
CREATE TABLE blacklist (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL,
    reason        TEXT NOT NULL,
    added_by      UUID NOT NULL,
    added_at      TIMESTAMPTZ DEFAULT NOW(),
    is_active     BOOLEAN DEFAULT TRUE,
    removed_by    UUID,
    removed_at    TIMESTAMPTZ
);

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
```

### 5.5 Quality Gates

- Kiểm tra danh sách trước bước chấm điểm tín dụng
- Danh sách đen luôn từ chối (bất kể điểm tín dụng)
- Danh sách trắng không bỏ qua bước chấm điểm
- Chỉ nhân viên có thẩm quyền mới quản lý danh sách

---

## 6. Service 5: Loan Management Service

### 6.1 Trách Nhiệm

- Tạo lịch trả nợ
- Gửi nhắc nợ (trước ngày đến hạn, tăng cường khi trễ hạn)
- Xử lý & hạch toán thanh toán (idempotency)
- Cập nhật lịch trả nợ và lịch sử thanh toán
- Đề xuất nâng hạn mức tự động

### 6.2 API Design

```
POST   /api/v1/schedules/create
GET    /api/v1/schedules/:loan_id
POST   /api/v1/payments/process
GET    /api/v1/payments/:loan_id
POST   /api/v1/limit-increase/propose
GET    /api/v1/limit-increase/:customer_id
```

### 6.3 Luồng Xử Lý Thanh Toán (Idempotency)

```
1. Nhận yêu cầu thanh toán với idempotency_key
2. Kiểm tra idempotency_key đã tồn tại chưa
   ├─ Đã tồn tại → Trả về kết quả trước đó (không xử lý lại)
   └─ Chưa tồn tại → Xử lý thanh toán
3. Gọi Core Banking để hạch toán
4. Cập nhật lịch trả nợ & lịch sử
5. Gửi sự kiện PaymentProcessed → Kafka
```

### 6.4 Database Schema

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
    paid_amount   DECIMAL(15,2) DEFAULT 0,
    paid_at       TIMESTAMPTZ,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: payments
CREATE TABLE payments (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    schedule_id      UUID NOT NULL REFERENCES repayment_schedules(id),
    amount           DECIMAL(15,2) NOT NULL,
    date             TIMESTAMPTZ DEFAULT NOW(),
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    idempotency_key  VARCHAR(100) NOT NULL UNIQUE,
    reference_number VARCHAR(50),
    failure_reason   TEXT,
    created_at       TIMESTAMPTZ DEFAULT NOW(),
    updated_at       TIMESTAMPTZ DEFAULT NOW()
);

-- Bảng: limit_increase_proposals
CREATE TABLE limit_increase_proposals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL,
    proposed_limit  DECIMAL(15,2) NOT NULL,
    current_limit   DECIMAL(15,2) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    accepted_at     TIMESTAMPTZ,
    rejected_at     TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ NOT NULL
);
```

### 6.5 Sự Kiện

| Sự kiện | Loại | Mục đích |
|---------|------|----------|
| `LoanDisbursed` | Consume | Tạo lịch trả nợ |
| `OverdraftActivated` | Consume | Tạo lịch trả nợ |
| `PaymentProcessed` | Publish | Gửi xác nhận |
| `PaymentFailed` | Publish | Gửi thông báo lỗi |
| `PaymentOverdue` | Publish | Nhắc nợ tăng cường |
| `LimitProposed` | Publish | Thông báo đề xuất |
| `LimitAccepted` | Publish | Áp dụng hạn mức mới |

### 6.6 Quality Gates

- Idempotency: chỉ xử lý một lần
- Độ chính xác tính toán: ≤ ±0.01 VND
- Nhắc nợ trước ngày đến hạn
- Trả nợ trước hạn không phạt

---

## 7. Service 6: Notification Service

### 7.1 Trách Nhiệm

- SMS notifications
- Push notifications
- Email notifications
- Notification scheduling

### 7.2 API Design

```
POST   /api/v1/notifications/send
GET    /api/v1/notifications/user/:user_id
PUT    /api/v1/notifications/:id/status
```

### 7.3 Luồng Xử Lý Thông Báo

```
1. Nhận sự kiện từ Kafka (PaymentReminder, OverdueReminder, LimitIncrease)
2. Tạo notification record
3. Đưa vào notification_queue
4. Worker xử lý queue
5. Gửi qua channel (SMS/Push/Email)
6. Cập nhật trạng thái
7. Retry nếu thất bại (tối đa 3 lần)
```

### 7.4 Database Schema

```sql
-- Bảng: notifications
CREATE TABLE notifications (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL,
    type          VARCHAR(30) NOT NULL,
    channel       VARCHAR(20) NOT NULL,
    status        VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    content       TEXT NOT NULL,
    sent_at       TIMESTAMPTZ,
    delivered_at  TIMESTAMPTZ,
    created_at    TIMESTAMPTZ DEFAULT NOW()
);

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
```

### 7.5 Sự Kiện

| Sự kiện | Loại | Mục đích |
|---------|------|----------|
| `PaymentProcessed` | Consume | Gửi xác nhận |
| `PaymentFailed` | Consume | Gửi thông báo lỗi |
| `PaymentOverdue` | Consume | Nhắc nợ tăng cường |
| `LimitProposed` | Consume | Thông báo đề xuất |

### 7.6 Quality Gates

- Delivery rate: ≥ 95%
- Latency: < 1 minute
- No duplicate notifications
- Opt-out respected

---

## 8. Ma Trận Service Dependencies

| Service | Phụ thuộc vào | Được phụ thuộc bởi |
|---------|--------------|-------------------|
| **Application Service** | Core Banking, Credit Scoring, White/Black List, Kafka | API Gateway |
| **Credit Scoring Service** | Credit Scoring System, CIC, Core Banking, Redis, Kafka | Application Service |
| **Approval Service** | Kafka | Application Service |
| **White/Black List Service** | Redis | Application Service |
| **Loan Management Service** | Core Banking, Kafka | Application Service, Notification Service |
| **Notification Service** | Kafka, SMS/Push/Email providers | Loan Management Service |

## 9. Service Communication Patterns

### 9.1 Synchronous (REST/gRPC)

```
Application Service → Credit Scoring Service
  POST /credit-score/calculate
  Response: { credit_score: 750, limit: 50000000, rate: 0.015, ... }
```

**Khi nào dùng:**
- Request-response pattern
- Real-time data needed (tích hợp điểm tín dụng đồng bộ)
- Few seconds latency acceptable

### 9.2 Asynchronous (Kafka)

```
Loan Management Service publishes: "PaymentProcessed" event
  → Message Queue
    → Notification Service: Send SMS
    → Analytics Service: Log event
```

**Khi nào dùng:**
- Event-driven architecture
- Decoupling services
- Eventual consistency acceptable