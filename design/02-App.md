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
