# Quality Gate Architecture - Hệ Thống Micro Lending

## 1. Tổng Quan

Quality Gate Architecture định nghĩa các tiêu chí chất lượng kiến trúc, nguyên tắc thiết kế, và tiêu chuẩn kỹ thuật cho hệ thống Micro Lending. Hệ thống cung cấp hai sản phẩm cho khách hàng cá nhân **đang đi làm hưởng lương** và **là khách hàng hiện hữu của ngân hàng**: **Tín chấp (Unsecured Loan)** và **Thấu chi (Overdraft)**. Đảm bảo hệ thống có khả năng mở rộng, bảo trì, độ tin cậy, và tính bảo mật cao.

---

## 2. Nguyên Tắc Kiến Trúc (Architectural Principles)

### 2.1 Core Principles

| Nguyên tắc | Mô tả | Validation |
|-----------|------|-----------|
| **Bounded Context** | Một bối cảnh có giới hạn duy nhất với hai sản phẩm dùng chung dịch vụ nội bộ | Context/container diagrams |
| **Microservices** | Chia nhỏ thành các service độc lập | Mỗi service có DB riêng |
| **Scalability** | Hệ thống có thể scale theo chiều ngang | Load balancer, auto-scaling |
| **Resilience** | Fault tolerance, circuit breaker pattern | Retry, timeout, fallback |
| **Loose Coupling** | Service độc lập, giao tiếp qua API | REST/gRPC, async messaging |
| **Single Responsibility** | Mỗi service chỉ handle một domain | Service separation |
| **Domain Driven Design (DDD)** | Mô hình theo domain business | Bounded contexts |
| **Security by Design** | Bảo mật là priority từ đầu | AuthN, AuthZ, encryption |

### 2.2 Anti-patterns Cần Tránh

| Anti-pattern | Tác hại | Thay thế |
|-------------|--------|---------|
| **Monolith** | Khó scale, deploy chậm | Microservices |
| **Shared Database** | Coupling cao, khó rollback | Database per service |
| **Synchronous calls** | Cascading failures | Async messaging (Kafka) |
| **God Objects** | Phức tạp, khó test | Separation of concerns |
| **Hard-coded values** | Khó maintain, inflexible | Configuration management |
| **Tight coupling** | Khó thay đổi, phụ thuộc lẫn nhau | Dependency injection, interfaces |

---

## 3. Kiến Trúc Tổng Quát

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (Kong/AWS API GW)            │
│                  (Rate Limiting, Auth, Routing)             │
└────────┬────────────────────────────────────────────────┬───┘
         │                                                │
    ┌────▼──────────┐  ┌──────────────┐  ┌─────────────┐ │
    │  Application  │  │  Credit      │  │  Approval   │ │
    │  Service      │  │  Scoring     │  │  Service    │ │
    │  (Loan/OD)    │  │  Service     │  │  (Rules +   │ │
    │               │  │  (Integration)│  │   Authority)│ │
    └────┬──────────┘  └──────┬───────┘  └──────┬──────┘ │
         │                    │                 │        │
    ┌────▼──────────┐  ┌──────▼───────┐  ┌─────▼──────┐ │
    │  App DB       │  │  Credit DB   │  │ Approval DB│ │
    │  (PostgreSQL) │  │ (PostgreSQL) │  │(PostgreSQL)│ │
    └───────────────┘  └──────────────┘  └────────────┘ │
         │                                                │
    ┌────▼──────────────────────────────────────────────┐│
    │         Message Queue (Kafka / RabbitMQ)          ││
    │  (Notifications, Async Events, Event Streaming)  ││
    └────┬──────────────────────────────────────────────┘│
         │                                                │
    ┌────▼──────────┐  ┌──────────────┐  ┌─────────────┐ │
    │ Loan          │  │ White/Black  │  │ Notification│ │
    │ Management    │  │ List Service │  │ Service     │ │
    │ Service       │  │              │  │             │ │
    └───────────────┘  └──────────────┘  └─────────────┘ │
         │                                                │
    ┌────▼──────────────────────────────────────────────┐│
    │     Cache Layer (Redis / Memcached)               ││
    │     (Credit Score Cache, Rate Limits)             ││
    └─────────────────────────────────────────────────────┘

External Integrations:
┌────────────────┐ ┌──────────────┐ ┌─────────────────┐
│ Core Banking   │ │ Credit       │ │ CIC             │
│ (Ledger,       │ │ Scoring      │ │ (Credit Info    │
│  Salary Data)  │ │ System       │ │  Center)        │
└────────────────┘ └──────────────┘ └─────────────────┘
```

---

## 4. Service Architecture

### 4.1 Service Separation

#### Service 1: Application Service (Loan/Overdraft)
**Responsibility:**
- Đăng ký khoản vay tín chấp & hạn mức thấu chi
- Xác thực khách hàng hiện hữu & hưởng lương
- Tính hạn mức (tối đa 100 triệu VND) và thời hạn (tối đa 7 năm)
- Tính lãi suất cá nhân hóa
- Giải ngân & kích hoạt hạn mức

**APIs:**
```
POST   /applications/apply
GET    /applications/:id
GET    /applications/customer/:customer_id
POST   /loans/:id/disburse
POST   /overdrafts/:id/activate
```

**Database:**
```
- applications (id, customer_id, type, amount, term, status, ...)
- loans (id, application_id, amount, rate, term, start_date, end_date, ...)
- overdraft_limits (id, application_id, limit_amount, rate, status, ...)
```

**External Integration:**
- Core Banking API (Xác thực khách hàng, lương, hạch toán)
- Credit Scoring Service (Điểm tín dụng)

**Quality Gates:**
- Code coverage: ≥ 90%
- Response time: < 500ms
- Hạn mức tính toán chính xác: ≤ ±0.01 VND
- Xác thực khách hàng trước khi xử lý

---

#### Service 2: Credit Scoring Service
**Responsibility:**
- Tích hợp điểm tín dụng từ Credit Scoring và CIC
- Lấy dữ liệu lương và lịch sử tín dụng từ ngân hàng lõi
- Ánh xạ điểm số sang hạn mức và lãi suất
- Kiểm tra DTI (Debt-to-Income Ratio)

**APIs:**
```
POST   /credit-score/calculate
GET    /credit-score/:customer_id
POST   /credit-score/refresh
```

**Database:**
```
- credit_scores (id, customer_id, score, source, calculated_at, ...)
- credit_score_history (id, customer_id, score, calculated_at, ...)
```

**External Integration:**
- Credit Scoring System API (Điểm tín dụng)
- CIC API (Lịch sử tín dụng)
- Core Banking API (Dữ liệu lương, giao dịch)

**Quality Gates:**
- Credit scoring accuracy: backtesting > 85%
- Fail-closed khi Credit Scoring/CIC down
- Độ chính xác tính toán: ≤ ±0.01 VND
- Tích hợp đồng bộ trên luồng đăng ký

---

#### Service 3: Approval Service
**Responsibility:**
- Đánh giá theo quy tắc (rule-based)
- Định tuyến phê duyệt theo phân quyền
- Kiểm tra phân quyền người phê duyệt
- Ghi nhận kết quả phê duyệt/từ chối
- Kiểm soát kép cho hạn mức cao

**APIs:**
```
POST   /approvals/evaluate
POST   /approvals/:id/approve
POST   /approvals/:id/reject
GET    /approvals/:id
GET    /approvals/queue/:approver_id
```

**Database:**
```
- approvals (id, application_id, rule_result, approver, authority_level, decision, timestamp, ...)
- approval_rules (id, rule_name, condition, action, ...)
- approver_authority (id, approver_id, authority_level, ...)
```

**Quality Gates:**
- Rule evaluation accuracy: 100%
- RBAC enforcement: 100%
- Audit log tất cả hành động phê duyệt
- Kiểm soát kép cho hạn mức cao

---

#### Service 4: White/Black List Service
**Responsibility:**
- Quản lý danh sách trắng & danh sách đen
- Kiểm tra danh sách khi đăng ký (cổng chặn)
- Từ chối khách hàng trong danh sách đen
- Ưu tiên khách hàng trong danh sách trắng

**APIs:**
```
POST   /lists/blacklist
POST   /lists/whitelist
DELETE /lists/blacklist/:customer_id
DELETE /lists/whitelist/:customer_id
GET    /lists/check/:customer_id
```

**Database:**
```
- blacklist (id, customer_id, reason, added_by, added_at, ...)
- whitelist (id, customer_id, reason, added_by, added_at, ...)
```

**Quality Gates:**
- Kiểm tra danh sách trước bước chấm điểm tín dụng
- Danh sách đen luôn từ chối (bất kể điểm tín dụng)
- Danh sách trắng không bỏ qua bước chấm điểm
- Chỉ nhân viên có thẩm quyền mới quản lý danh sách

---

#### Service 5: Loan Management Service
**Responsibility:**
- Tạo lịch trả nợ
- Gửi nhắc nợ (trước ngày đến hạn, tăng cường khi trễ hạn)
- Xử lý & hạch toán thanh toán (idempotency)
- Cập nhật lịch trả nợ và lịch sử thanh toán
- Đề xuất nâng hạn mức tự động

**APIs:**
```
POST   /schedules/create
GET    /schedules/:loan_id
POST   /payments/process
GET    /payments/:loan_id
POST   /limit-increase/propose
GET    /limit-increase/:customer_id
```

**Database:**
```
- repayment_schedules (id, loan_id, due_date, amount, status, ...)
- payments (id, schedule_id, amount, date, status, ...)
- payment_history (id, loan_id, amount, date, type, ...)
- limit_increase_proposals (id, customer_id, proposed_limit, status, ...)
```

**External Integration:**
- Core Banking API (Hạch toán thanh toán)
- Notification Service (Nhắc nợ)

**Quality Gates:**
- Idempotency: chỉ xử lý một lần
- Độ chính xác tính toán: ≤ ±0.01 VND
- Nhắc nợ trước ngày đến hạn
- Trả nợ trước hạn không phạt

---

#### Service 6: Notification Service
**Responsibility:**
- SMS notifications
- Push notifications
- Email notifications
- Notification scheduling

**APIs:**
```
POST   /notifications/send
GET    /notifications/user/:user_id
PUT    /notifications/:id/status
```

**Database:**
```
- notifications (id, user_id, type, status, ...)
- notification_queue (id, notification_id, ...)
```

**External Integration:**
- SMS provider (Twilio, AWS SNS)
- Push notification service (Firebase)
- Email service (SendGrid, SES)

**Quality Gates:**
- Delivery rate: ≥ 95%
- Latency: < 1 minute
- No duplicate notifications
- Opt-out respected

---

### 4.2 Service Communication Patterns

#### Synchronous: REST/gRPC
```
Application Service → Credit Scoring Service
  POST /credit-score/calculate
  Response: { credit_score: 750, limit: 50000000, rate: 0.015, ... }
```

**When to use:**
- Request-response pattern
- Real-time data needed (tích hợp điểm tín dụng đồng bộ)
- Few seconds latency acceptable

#### Asynchronous: Message Queue (Kafka/RabbitMQ)
```
Loan Management Service publishes: "PaymentProcessed" event
  → Message Queue
    → Notification Service: Send SMS
    → Analytics Service: Log event
```

**When to use:**
- Event-driven architecture
- Decoupling services
- Eventual consistency acceptable

#### Database Replication (Event Sourcing)
```
Payment Service publishes payment transaction
  → Audit log
  → Analytics DB
  → Report generation
```

---

## 5. Data Architecture

### 5.1 Database Design Principles

| Nguyên tắc | Mô tả | Implementation |
|-----------|------|-----------------|
| **Normalization** | Tránh redundancy | 3NF design |
| **Atomicity** | Transaction ACID compliance | Primary key, FK constraints |
| **Indexing** | Performance optimization | Index on frequently queried columns |
| **Sharding** | Horizontal scaling | Customer ID based sharding |
| **Read Replicas** | High availability | Master-slave replication |
| **Backup** | Data recovery | Daily automated backup |

### 5.2 Database per Service

```
Application Service     → app_db (PostgreSQL)
Credit Scoring Service  → credit_db (PostgreSQL)
Approval Service        → approval_db (PostgreSQL)
White/Black List Svc    → list_db (PostgreSQL)
Loan Management Svc     → loan_db (PostgreSQL)
Notification Service    → notification_db (PostgreSQL)
```

**Why separate databases:**
- ✅ Service independence
- ✅ Different scaling requirements
- ✅ Can use different DB engines
- ✅ Easy to migrate/replace service

**Challenge:** Cross-service queries
- ❌ No joins across DBs
- ✅ Solution: API calls or denormalization

### 5.3 Caching Strategy

```
┌─────────────────────────────┐
│       Application           │
└─────────┬───────────────────┘
          │
    ┌─────▼──────────┐
    │   Cache Layer  │
    │   (Redis)      │
    │                │
    │ Keys:          │
    │ - customer:1:score │
    │ - loan:123     │
    │ - blacklist:1  │
    │ - whitelist:1  │
    │                │
    │ TTL:           │
    │ - score: 1 day │
    │ - blacklist: 1h│
    │ - whitelist: 1h│
    └────────────────┘
          │
    ┌─────▼──────────┐
    │   Database     │
    │   (PostgreSQL) │
    └────────────────┘
```

**Cache Invalidation Strategy:**
- TTL-based: Automatic expiration
- Event-based: Invalidate on update
- Manual: Clear cache after operation

---

## 6. API Design Standards

### 6.1 RESTful API Principles

```
Method   Endpoint                    Purpose
------   --------                    -------
GET      /applications               List applications
POST     /applications               Create application
GET      /applications/:id           Get application details
PUT      /applications/:id           Update application
POST     /approvals/:id/approve      Approve application
POST     /approvals/:id/reject       Reject application
```

### 6.2 API Versioning

```
/api/v1/applications    (Current stable)
/api/v2/applications    (New features)
/api/deprecated/applications (Legacy)
```

**Deprecation Policy:**
- Announce 6 months before
- Support both versions for overlap
- Migrate users gradually

### 6.3 Response Format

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

### 6.4 Error Handling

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

---

## 7. Security Architecture

### 7.1 Defense in Depth

```
Layer 1: API Gateway
  ├─ SSL/TLS encryption
  ├─ Rate limiting
  ├─ DDoS protection
  └─ Request validation

Layer 2: Authentication
  ├─ JWT tokens
  ├─ Token refresh
  └─ Device fingerprint

Layer 3: Authorization
  ├─ Role-based access (RBAC)
  ├─ Scope validation
  ├─ Resource ownership
  └─ Data-level permissions

Layer 4: Data Protection
  ├─ Encryption at rest (AES-256)
  ├─ Encryption in transit (TLS 1.2+)
  ├─ PII masking in logs
  └─ Field-level encryption

Layer 5: Audit & Monitoring
  ├─ All transactions logged
  ├─ Suspicious activity alerts
  ├─ Anomaly detection
  └─ Regular audit reviews
```

### 7.2 Authorization Matrix

```
Role     | View Applications | Approve | Manage Lists | View Reports
---------|-------------------|---------|--------------|---------------
Customer | ✓ (own)           | ✗       | ✗            | ✗
CS       | ✓ others          | ✓       | ✗            | ✗
Ops      | ✓ others          | ✗       | ✓            | ✗
Admin    | ✓ all             | ✓       | ✓            | ✓
```

---

## 8. Scalability Architecture

### 8.1 Horizontal Scaling

```
┌──────────────────────────────────────┐
│         Load Balancer                │
│    (Round-robin / Least connections)│
└──────────────┬───────────────────────┘
               │
    ┌──────────┼──────────┐
    ↓          ↓          ↓
┌────────┐ ┌────────┐ ┌────────┐
│ App    │ │ App    │ │ App    │
│ Svc #1 │ │ Svc #2 │ │ Svc #3 │
└────┬───┘ └────┬───┘ └────┬───┘
     └──────────┼──────────┘
                ↓
        ┌──────────────┐
        │  Shared DB   │
        │  Read Replicas
        └──────────────┘
```

**Auto-scaling Criteria:**
- CPU > 70% → Add instance
- Memory > 80% → Add instance
- Response time > 2s → Scale up
- Min: 2 instances, Max: 10 instances

### 8.2 Database Scaling

**Vertical Scaling:**
- Upgrade server (CPU, RAM, Disk)
- Limited by hardware constraints

**Horizontal Scaling (Sharding):**
```
Range Sharding:
  Customer 1-1M   → DB Shard 1
  Customer 1M-2M  → DB Shard 2
  Customer 2M-3M  → DB Shard 3

Hash Sharding:
  customer_id % 3 → DB Shard (customer_id % 3)
```

### 8.3 Read Replicas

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

---

## 9. Resilience & Fault Tolerance

### 9.1 Circuit Breaker Pattern

```
Service A → [Circuit Breaker] → Service B

States:
  ├─ CLOSED: Normal, requests pass through
  ├─ OPEN: Failures exceed threshold, requests blocked
  └─ HALF_OPEN: Testing if service recovered

Transition:
  CLOSED --[error rate > X]--→ OPEN
  OPEN --[timeout]--→ HALF_OPEN
  HALF_OPEN --[success]--→ CLOSED
  HALF_OPEN --[failure]--→ OPEN
```

### 9.2 Retry Strategy

```
function callWithRetry(fn, maxRetries = 3, delay = 1000) {
  try:
    return fn()
  except Exception as e:
    if maxRetries == 0:
      throw e
    sleep(delay)
    return callWithRetry(fn, maxRetries - 1, delay * 2)  // Exponential backoff
}
```

### 9.3 Timeout Management

| Operation | Timeout | Retry |
|-----------|---------|-------|
| Database query | 5s | 3 |
| Credit Scoring API | 10s | 2 |
| CIC API | 10s | 2 |
| Core Banking API | 10s | 2 |

### 9.4 Graceful Degradation

```
Scenario: Credit Scoring/CIC down
  ├─ Can't process new applications (fail-closed)
  ├─ ✓ Still allow existing loan management
  ├─ ✓ Queue applications for later
  ├─ ✓ Notify user
  └─ ✓ Alert operations team
```

---

## 10. Monitoring & Observability

### 10.1 Three Pillars of Observability

**1. Metrics (Quantitative)**
```
- Request rate
- Response time (p50, p95, p99)
- Error rate
- CPU/Memory usage
- Database connections
- Cache hit rate
- Credit scoring success rate
- Approval rate
```

**2. Logging (Detailed events)**
```
{
  "timestamp": "2024-08-13T10:30:00Z",
  "level": "INFO",
  "service": "approval-service",
  "message": "Application approved",
  "customer_id": "cust_123",
  "application_id": "app_456",
  "approver": "user_789",
  "request_id": "req_xyz"
}
```

**3. Tracing (Request flow)**
```
Request → Application Service → Credit Scoring Service → Approval Service
  │         (100ms)                (200ms)                (150ms)
  └─────────────────────── Total: 450ms
```

### 10.2 Monitoring Stack

```
Application
  ↓
Prometheus (Metrics collection)
  ↓
Grafana (Visualization)
  ↓
ELK Stack (Logging)
  ↓
Jaeger (Distributed tracing)
  ↓
PagerDuty (Alerting)
```

### 10.3 Alert Thresholds

| Alert | Threshold | Action |
|-------|-----------|--------|
| High Error Rate | > 1% | Page on-call |
| High Response Time | p99 > 3s | Investigate |
| DB Connection Pool | > 90% | Scale DB |
| Disk Space | < 10% | Alert ops |
| Credit Scoring Failure | > 5% | Review config |
| Approval Failure | > 5% | Review config |

---

## 11. Deployment Architecture

### 11.1 Containerization (Docker)

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "main.py"]
```

**Quality Gates:**
- Image size < 500MB
- No secrets in image
- Latest base image
- CVE scanning passed

### 11.2 Orchestration (Kubernetes)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: application-service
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
        image: application-service:v1.0.0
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
```

### 11.3 CI/CD Pipeline

```
Git Push
  ↓
Build (Docker image)
  ↓
Unit Tests + Coverage
  ↓
Security Scan
  ↓
Push to Registry
  ↓
Deploy to Dev
  ↓
Integration Tests
  ↓
Deploy to Staging
  ↓
E2E Tests + Performance Tests
  ↓
Manual Approval
  ↓
Deploy to Production
  ↓
Smoke Tests
  ↓
Monitoring
```

---

## 12. Disaster Recovery

### 12.1 RTO/RPO Targets

| Scenario | RTO | RPO |
|----------|-----|-----|
| **Server failure** | 5 min | 0 (replicas) |
| **Database failure** | 15 min | 1 min |
| **Regional outage** | 1 hour | 15 min |
| **Complete failure** | 4 hours | 1 hour |

### 12.2 Backup Strategy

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

### 12.3 Failover Procedure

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

## 13. Architecture Review Checklist

### Before Implementation
- [ ] Architecture Decision Record (ADR) created
- [ ] Reviewed by architect & lead engineer
- [ ] Security review completed
- [ ] Scalability assessment done
- [ ] Cost estimation provided
- [ ] Risk assessment documented

### During Implementation
- [ ] Code follows architecture patterns
- [ ] Database schema matches design
- [ ] API contract defined & documented
- [ ] Error handling implemented
- [ ] Monitoring/alerting configured
- [ ] Security controls implemented

### Post-Implementation
- [ ] Load testing completed
- [ ] Security testing passed
- [ ] Documentation updated
- [ ] Team trained
- [ ] Runbooks created
- [ ] Monitoring validated

---

## 14. Architecture Anti-patterns & Mitigations

| Anti-pattern | Problem | Mitigation |
|-------------|---------|-----------|
| **Circular dependencies** | Service A → B → A | Dependency injection, interfaces |
| **Timeout cascades** | Chain of timeouts | Individual timeouts, circuit breaker |
| **Memory leaks** | Growing memory usage | Profiling, connection pooling |
| **N+1 queries** | Too many DB queries | Batch queries, caching |
| **Overloaded services** | Too many responsibilities | Service decomposition |
| **Shared mutable state** | Race conditions | Immutable data, locking |

---

## 15. Technology Stack Recommendation

### Backend
```
Framework:     FastAPI / Django (Python) hoặc Node.js/Express
Database:      PostgreSQL (ACID, transaction support)
Cache:         Redis (session, rate limiting, credit score)
Message Queue: Kafka (event streaming, async processing)
Search:        Elasticsearch (analytics, reporting)
Rule Engine:   Drools / Python rules lib
```

### Frontend
```
Mobile:        React Native / Native (iOS/Android)
Web:           React / Vue
State:         Redux / MobX / Zustand
HTTP Client:   Axios / TanStack Query
```

### DevOps
```
Containerization:  Docker
Orchestration:     Kubernetes
CI/CD:             Jenkins / GitLab CI / GitHub Actions
IaC:               Terraform / CloudFormation
Monitoring:        Prometheus + Grafana
Logging:           ELK Stack / Loki
Tracing:           Jaeger / Zipkin
```

---

## 16. Compliance & Quality Standards

### 16.1 Architecture Compliance

- [ ] **GDPR** - Data protection
- [ ] **SOC 2** - Security & availability
- [ ] **OWASP Top 10** - Security vulnerabilities
- [ ] **12-Factor App** - Application design
- [ ] **Luật ngân hàng Việt Nam** - Tuân thủ pháp lý

### 16.2 Code Quality Standards

- [ ] Code coverage ≥ 80%
- [ ] No cyclomatic complexity > 10
- [ ] No code duplication > 5%
- [ ] Zero critical security issues
- [ ] All APIs documented

---

## 17. Architecture Evolution

### Phase 1 (MVP - Months 0-4)
```
Monolithic architecture with:
- Single database
- Synchronous APIs
- Basic monitoring
```

### Phase 2 (Enhancement - Months 4-6)
```
Start microservices migration:
- Credit Scoring Service → Separate
- Approval Service → Separate
- Async messaging for notifications
```

### Phase 3 (Scale - Months 6-12)
```
Full microservices:
- All services independent
- Event-driven architecture
- Advanced monitoring & observability
```

---

## Phụ lục: Architecture Decision Records (ADR)

### ADR-001: Microservices Architecture
**Status:** Accepted
**Date:** 2024-08-13

**Context:**
Need scalable, independently deployable services for lending platform.

**Decision:**
Adopt microservices architecture with each service owning its database.

**Consequences:**
- ✅ Independent scaling
- ✅ Technology flexibility
- ❌ Operational complexity
- ❌ Distributed transactions

---

### ADR-002: PostgreSQL as Primary Database
**Status:** Accepted
**Date:** 2024-08-13

**Decision:**
Use PostgreSQL for all services (initially shared, then separate databases).

**Rationale:**
- ACID compliance for financial transactions
- Strong consistency guarantees
- Mature ecosystem

---

### ADR-003: Kafka for Async Messaging
**Status:** Accepted
**Date:** 2024-08-13

**Decision:**
Use Kafka for event streaming and async processing.

**Rationale:**
- Event sourcing capability
- Audit trail
- High throughput
- Replay capability

---

### ADR-004: Credit Scoring Integration (Fail-Closed)
**Status:** Accepted
**Date:** 2024-08-13

**Decision:**
Tích hợp điểm tín dụng từ Credit Scoring và CIC là đồng bộ trên luồng đăng ký, trước bước phê duyệt. Khi hệ thống Credit Scoring/CIC ngừng hoạt động, hệ thống **đóng cửa an toàn** (không thể tiếp tục hồ sơ).

**Rationale:**
- Điểm tín dụng là đầu vào bắt buộc cho quyết định hạn mức và lãi suất
- Không thể phê duyệt hồ sơ mà không có điểm tín dụng
- Đảm bảo tính toàn vẹn của quyết định cho vay

---

### ADR-005: Approval là quy trình hai giai đoạn
**Status:** Accepted
**Date:** 2024-08-13

**Decision:**
Hồ sơ trải qua bước đánh giá theo quy tắc trước, sau đó mới đến bước phê duyệt thủ công theo phân quyền. Quy tắc không thông qua → tự động từ chối. Quy tắc thông qua → cần phê duyệt thủ công kèm kiểm tra phân quyền.

**Rationale:**
- Tự động hóa các hồ sơ đơn giản
- Kiểm soát rủi ro cho các hồ sơ phức tạp
- Kiểm soát kép cho hạn mức cao

---

### ADR-006: Loan Management là dịch vụ có trạng thái
**Status:** Accepted
**Date:** 2024-08-13

**Decision:**
Quản lý khoản vay là một dịch vụ có trạng thái với các khả năng con là lịch trả nợ, nhắc nợ và xử lý trả nợ. Xử lý thanh toán phải đảm bảo idempotency (chỉ xử lý một lần).

**Rationale:**
- Cần theo dõi trạng thái khoản vay qua vòng đời
- Idempotency ngăn chặn xử lý trùng lặp
- Đảm bảo tính toàn vẹn tài chính