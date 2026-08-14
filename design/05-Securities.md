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
