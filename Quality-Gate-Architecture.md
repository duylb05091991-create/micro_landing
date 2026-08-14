# Quality Gate Architecture - Hệ Thống Micro Lending

## 1. Tổng Quan

Quality Gate Architecture định nghĩa các tiêu chí chất lượng kiến trúc, nguyên tắc thiết kế, và tiêu chuẩn kỹ thuật cho hệ thống Micro Lending. Đảm bảo hệ thống có khả năng mở rộng, bảo trì, độ tin cậy, và tính bảo mật cao.

---

## 2. Nguyên Tắc Kiến Trúc (Architectural Principles)

### 2.1 Core Principles

| Nguyên tắc | Mô tả | Validation |
|-----------|------|-----------|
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
    │   Auth        │  │  Loan        │  │  Payment    │ │
    │   Service     │  │  Service     │  │  Service    │ │
    │   (JWT)       │  │  (Scoring)   │  │  (Payment   │ │
    │               │  │  (Approval)  │  │   Gateway)  │ │
    └────┬──────────┘  └──────┬───────┘  └──────┬──────┘ │
         │                    │                 │        │
    ┌────▼──────────┐  ┌──────▼───────┐  ┌─────▼──────┐ │
    │  Auth DB      │  │  Loan DB     │  │ Payment DB │ │
    │  (PostgreSQL) │  │ (PostgreSQL)  │  │(PostgreSQL)│ │
    └───────────────┘  └──────────────┘  └────────────┘ │
         │                                                │
    ┌────▼──────────────────────────────────────────────┐│
    │         Message Queue (Kafka / RabbitMQ)          ││
    │  (Notifications, Async Events, Event Streaming)  ││
    └────┬──────────────────────────────────────────────┘│
         │                                                │
    ┌────▼──────────┐  ┌──────────────┐  ┌─────────────┐ │
    │ Notification  │  │  Analytics   │  │  Admin      │ │
    │ Service       │  │  Service     │  │  Service    │ │
    └───────────────┘  └──────────────┘  └─────────────┘ │
         │                                                │
    ┌────▼──────────────────────────────────────────────┐│
    │     Cache Layer (Redis / Memcached)               ││
    │     (Session, Credit Score Cache, Rate Limits)    ││
    └─────────────────────────────────────────────────────┘

External Integrations:
┌────────────────┐ ┌──────────────┐ ┌─────────────────┐
│ Bank API       │ │ KYC Provider │ │ Payment Gateway │
│ (Credit Score) │ │ (Face Recog) │ │ (Stripe/PayPal) │
└────────────────┘ └──────────────┘ └─────────────────┘
```

---

## 4. Service Architecture

### 4.1 Service Separation

#### Service 1: Auth Service
**Responsibility:**
- User registration, login, logout
- Password management
- JWT token generation/validation
- 2FA (SMS/Email)

**APIs:**
```
POST   /auth/register
POST   /auth/login
POST   /auth/logout
POST   /auth/refresh-token
POST   /auth/2fa/send
POST   /auth/2fa/verify
PUT    /auth/password/change
```

**Database:**
```
- users (id, phone, email, password_hash, ...)
- sessions (id, user_id, token, expires_at, ...)
- audit_logs (id, user_id, action, timestamp, ...)
```

**Quality Gates:**
- Code coverage: ≥ 95%
- Response time: < 500ms
- No plaintext passwords
- JWT validation every request

---

#### Service 2: User/KYC Service
**Responsibility:**
- User profile management
- KYC verification
- Document storage
- Bank account management

**APIs:**
```
GET    /users/:id
PUT    /users/:id
POST   /kyc/verify
GET    /kyc/status
POST   /bank-accounts
GET    /bank-accounts
DELETE /bank-accounts/:id
```

**Database:**
```
- user_profiles (id, kyc_status, verified_at, ...)
- kyc_documents (id, user_id, type, url, ...)
- bank_accounts (id, user_id, account_number, ...)
```

**External Integration:**
- KYC provider API (Face recognition, CMND validation)
- Bank API (Account verification)

**Quality Gates:**
- KYC verification success rate > 95%
- Document storage encrypted
- PII data anonymized in logs

---

#### Service 3: Loan Service
**Responsibility:**
- Loan application processing
- Credit scoring
- Loan approval/rejection
- Loan management

**APIs:**
```
POST   /loans/apply
GET    /loans/:id
GET    /loans/user/:user_id
PUT    /loans/:id/approve
PUT    /loans/:id/reject
GET    /loans/:id/schedule
POST   /loans/:id/disburse
```

**Database:**
```
- loans (id, user_id, type, amount, rate, ...)
- loan_schedules (id, loan_id, due_date, amount, ...)
- credit_scores (user_id, score, calculated_at, ...)
```

**External Integration:**
- Bank Credit Rating API (Score lookup)
- Transaction history API (Income analysis)

**Quality Gates:**
- Credit scoring accuracy: backtesting > 85%
- Approval/rejection rate: business-defined
- Calculation precision: ≤ ±0.01 VND

---

#### Service 4: Payment Service
**Responsibility:**
- Payment processing
- Transaction management
- Payment reconciliation
- Refund handling

**APIs:**
```
POST   /transactions/payment
GET    /transactions/:id
GET    /transactions/user/:user_id
POST   /transactions/:id/refund
PUT    /transactions/:id/reconcile
```

**Database:**
```
- transactions (id, loan_id, amount, status, ...)
- payment_methods (id, user_id, type, ...)
- reconciliation_logs (id, transaction_id, ...)
```

**External Integration:**
- Payment gateway (Stripe, PayPal)
- Bank transfer API
- Webhook handling

**Quality Gates:**
- PCI DSS compliance ✓
- Payment success rate: ≥ 99.9%
- Reconciliation accuracy: 100%
- No sensitive data in logs

---

#### Service 5: Notification Service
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

#### Service 6: Admin Service
**Responsibility:**
- Admin dashboard
- User management
- Loan review/override
- Reporting

**APIs:**
```
GET    /admin/dashboard
GET    /admin/users
PUT    /admin/users/:id
GET    /admin/loans
PUT    /admin/loans/:id
GET    /admin/reports
```

**Database:**
```
- admin_actions (id, admin_id, action, resource_id, ...)
- reports (id, type, data, generated_at, ...)
```

**Quality Gates:**
- Role-based access control (RBAC)
- All actions logged
- No direct database access

---

### 4.2 Service Communication Patterns

#### Synchronous: REST/gRPC
```
Loan Service → User Service
  POST /users/1/credit-score
  Response: { credit_score: 750, ... }
```

**When to use:**
- Request-response pattern
- Real-time data needed
- Few seconds latency acceptable

#### Asynchronous: Message Queue (Kafka/RabbitMQ)
```
Loan Service publishes: "LoanApproved" event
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
| **Sharding** | Horizontal scaling | User ID based sharding |
| **Read Replicas** | High availability | Master-slave replication |
| **Backup** | Data recovery | Daily automated backup |

### 5.2 Database per Service

```
Auth Service       → auth_db (PostgreSQL)
User/KYC Service   → user_db (PostgreSQL)
Loan Service       → loan_db (PostgreSQL)
Payment Service    → payment_db (PostgreSQL)
Notification Svc   → notification_db (PostgreSQL)
Analytics Service  → analytics_db (PostgreSQL)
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
    │ - user:1:score │
    │ - loan:123     │
    │ - session:xyz  │
    │                │
    │ TTL:           │
    │ - score: 1 day │
    │ - session: 1h  │
    │ - rate:limit:5m│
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
GET      /loans                      List loans
POST     /loans                      Create loan
GET      /loans/:id                  Get loan details
PUT      /loans/:id                  Update loan
DELETE   /loans/:id                  Delete loan
```

### 6.2 API Versioning

```
/api/v1/loans    (Current stable)
/api/v2/loans    (New features)
/api/deprecated/loans (Legacy)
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
    "id": "loan_123",
    "amount": 5000000,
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
    "code": "INVALID_LOAN_AMOUNT",
    "message": "Loan amount exceeds credit limit",
    "details": {
      "max_allowed": 20000000,
      "requested": 30000000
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
  ├─ Device fingerprint
  └─ 2FA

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

### 7.2 Authentication Flow

```
Client → POST /auth/login
  (username, password)
  ↓
Server → Validate credentials
  ↓
Server → Generate JWT
  (payload: user_id, roles, exp)
  ↓
Client → Store JWT in secure storage
  ↓
Client → Include JWT in Authorization header
  (Authorization: Bearer <token>)
  ↓
Server → Validate JWT on each request
  ↓
Server → Return resource/403 Forbidden
```

### 7.3 Authorization Matrix

```
Role     | View My Loans | Approve | Disburse | View Reports
---------|---------------|---------|----------|---------------
User     | ✓             | ✗       | ✗        | ✗
CS (CS) | ✓ others      | ✓       | ✗        | ✗
Ops      | ✓ others      | ✗       | ✓        | ✗
Admin    | ✓ all         | ✓       | ✓        | ✓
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
│ Loan   │ │ Loan   │ │ Loan   │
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
  User 1-1M   → DB Shard 1
  User 1M-2M  → DB Shard 2
  User 2M-3M  → DB Shard 3

Hash Sharding:
  user_id % 3 → DB Shard (user_id % 3)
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
| External API | 10s | 2 |
| File upload | 30s | 1 |
| Payment gateway | 15s | 2 |

### 9.4 Graceful Degradation

```
Scenario: Payment gateway down
  ├─ Can't process new payments
  ├─ ✓ Still allow loan applications
  ├─ ✓ Queue payment for later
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
```

**2. Logging (Detailed events)**
```
{
  "timestamp": "2024-08-13T10:30:00Z",
  "level": "INFO",
  "service": "loan-service",
  "message": "Loan application submitted",
  "user_id": "user_123",
  "loan_id": "loan_456",
  "request_id": "req_xyz"
}
```

**3. Tracing (Request flow)**
```
Request → Auth Service → User Service → Loan Service → Payment Service
  │         (100ms)        (50ms)         (200ms)        (150ms)
  └─────────────────────── Total: 500ms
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
| Loan Approval Failure | > 5% | Review config |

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
  name: loan-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: loan-service
  template:
    metadata:
      labels:
        app: loan-service
    spec:
      containers:
      - name: loan-service
        image: loan-service:v1.0.0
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

- [ ] **PCI DSS** - Payment data security
- [ ] **GDPR** - Data protection
- [ ] **SOC 2** - Security & availability
- [ ] **OWASP Top 10** - Security vulnerabilities
- [ ] **12-Factor App** - Application design

### 16.2 Code Quality Standards

- [ ] Code coverage ≥ 80%
- [ ] No cyclomatic complexity > 10
- [ ] No code duplication > 5%
- [ ] Zero critical security issues
- [ ] All APIs documented

---

## 17. Architecture Evolution

### Phase 1 (MVP - Months 0-3)
```
Monolithic architecture with:
- Single database
- Synchronous APIs
- Basic monitoring
```

### Phase 2 (Enhancement - Months 3-6)
```
Start microservices migration:
- Auth Service → Separate
- Loan Service → Separate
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

