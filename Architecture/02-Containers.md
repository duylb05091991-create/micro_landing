# Sơ Đồ Container (C4 Level 2 - Containers)

## 1. Tổng Quan

Sơ đồ container mô tả kiến trúc công nghệ của hệ thống Micro Lending, thể hiện các container (services, databases, message queues, caches) và cách chúng tương tác với nhau. Đây là mức độ phù hợp cho kiến trúc sư, developer và DevOps.

## 2. Sơ Đồ Container

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        HỆ THỐNG MICRO LENDING                              │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    API Gateway (Kong)                               │    │
│  │  ┌─────────────────────────────────────────────────────────────┐   │    │
│  │  │  • Rate Limiting                                             │   │    │
│  │  │  • Authentication (JWT)                                      │   │    │
│  │  │  • Routing                                                   │   │    │
│  │  │  • SSL/TLS Termination                                       │   │    │
│  │  └─────────────────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  ┌──────────────┬──────────────┬──────────────┬──────────────┬────────────┐ │
│  │              │              │              │              │            │ │
│  ▼              ▼              ▼              ▼              ▼            ▼ │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐│
│ │Application│ │ Credit   │ │ Approval │ │ White/   │ │ Loan     │ │Notif   ││
│ │ Service   │ │ Scoring  │ │ Service  │ │ Black    │ │ Mgmt     │ │Service ││
│ │ (Python)  │ │ Service  │ │ (Python) │ │ List     │ │ Service  │ │(Python)││
│ │           │ │ (Python) │ │          │ │ Service  │ │ (Python) │ │        ││
│ │ Port:8000 │ │ Port:8001│ │ Port:8002│ │ Port:8003│ │ Port:8004│ │Port:8005││
│ └─────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └───┬────┘│
│       │            │            │            │            │            │     │
│  ┌────▼─────┐ ┌────▼─────┐ ┌────▼─────┐ ┌────▼─────┐ ┌────▼─────┐ ┌───▼────┐│
│  │ app_db   │ │ credit_db│ │approval  │ │ list_db  │ │ loan_db  │ │notif_db││
│  │(Postgres)│ │(Postgres)│ │  _db     │ │(Postgres)│ │(Postgres)│ │(Postgres)│
│  │          │ │          │ │(Postgres)│ │          │ │          │ │        ││
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ └────────┘│
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Message Queue (Kafka)                            │    │
│  │  Topics: application-events, credit-score-events, approval-events,  │    │
│  │          payment-events, notification-events, audit-events          │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Cache Layer (Redis)                              │    │
│  │  Keys: customer:{id}:score, customer:{id}:blacklist,                │    │
│  │        customer:{id}:whitelist, loan:{id}, pricing:tier:{score}     │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Monitoring Stack                                 │    │
│  │  Prometheus → Grafana → Alertmanager → PagerDuty                    │    │
│  │  ELK Stack (Elasticsearch, Logstash, Kibana)                        │    │
│  │  Jaeger (Distributed Tracing)                                       │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘

External:
  ┌────────────────┐  ┌──────────────┐  ┌─────────────────┐
  │ Core Banking   │  │ Credit       │  │ CIC             │
  │ (Ledger,       │  │ Scoring      │  │ (Credit Info    │
  │  Salary Data)  │  │ System       │  │  Center)        │
  └────────────────┘  └──────────────┘  └─────────────────┘
```

## 3. Mô Tả Chi Tiết Các Container

### 3.1 API Gateway (Kong)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Kong API Gateway |
| **Chức năng** | Rate limiting, authentication, routing, SSL/TLS termination |
| **Port** | 443 (HTTPS) |
| **Tương tác** | Nhận request từ client, forward đến các services |

### 3.2 Application Service

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Python (FastAPI/Django) |
| **Chức năng** | Đăng ký khoản vay, xác thực khách hàng, tính hạn mức & lãi suất, giải ngân |
| **Port** | 8000 |
| **Database** | app_db (PostgreSQL) |
| **Tương tác** | Core Banking, Credit Scoring Service, White/Black List Service, Kafka |

### 3.3 Credit Scoring Service

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Python (FastAPI/Django) |
| **Chức năng** | Tích hợp điểm tín dụng, kiểm tra DTI, ánh xạ điểm → hạn mức & lãi suất |
| **Port** | 8001 |
| **Database** | credit_db (PostgreSQL) |
| **Tương tác** | Credit Scoring System, CIC, Core Banking, Kafka |

### 3.4 Approval Service

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Python (FastAPI/Django) |
| **Chức năng** | Đánh giá theo quy tắc, định tuyến phê duyệt, kiểm tra phân quyền |
| **Port** | 8002 |
| **Database** | approval_db (PostgreSQL) |
| **Tương tác** | Application Service, Kafka |

### 3.5 White/Black List Service

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Python (FastAPI/Django) |
| **Chức năng** | Quản lý danh sách trắng/đen, kiểm tra danh sách (cổng chặn) |
| **Port** | 8003 |
| **Database** | list_db (PostgreSQL) |
| **Tương tác** | Application Service, Redis (cache) |

### 3.6 Loan Management Service

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Python (FastAPI/Django) |
| **Chức năng** | Tạo lịch trả nợ, xử lý thanh toán (idempotency), đề xuất nâng hạn mức |
| **Port** | 8004 |
| **Database** | loan_db (PostgreSQL) |
| **Tương tác** | Core Banking, Notification Service, Kafka |

### 3.7 Notification Service

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Python (FastAPI/Django) |
| **Chức năng** | Gửi SMS/Push/Email notifications |
| **Port** | 8005 |
| **Database** | notification_db (PostgreSQL) |
| **Tương tác** | Kafka, SMS provider, Push service, Email service |

### 3.8 PostgreSQL Databases

| Database | Service | Mục đích |
|----------|---------|----------|
| app_db | Application Service | Customers, Applications, Loans, Overdraft Limits |
| credit_db | Credit Scoring Service | Credit Scores, DTI Calculations, Pricing Tiers |
| approval_db | Approval Service | Approvals, Rules, Approver Authority |
| list_db | White/Black List Service | Blacklist, Whitelist, List Audit Log |
| loan_db | Loan Management Service | Repayment Schedules, Payments, Limit Proposals |
| notification_db | Notification Service | Notifications, Notification Queue |

### 3.9 Kafka

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Apache Kafka |
| **Chức năng** | Event streaming, async messaging, audit trail |
| **Topics** | application-events, credit-score-events, approval-events, payment-events, notification-events, audit-events |
| **Replication** | 3 brokers, replication factor 3 |

### 3.10 Redis

| Thuộc tính | Mô tả |
|-----------|-------|
| **Công nghệ** | Redis |
| **Chức năng** | Cache credit scores, blacklist/whitelist, rate limiting |
| **Keys** | customer:{id}:score, customer:{id}:blacklist, customer:{id}:whitelist, loan:{id}, pricing:tier:{score} |
| **Cluster** | 3 masters, 3 replicas |

## 4. Ma Trận Tương Tác Giữa Các Container

| Từ → Đến | API Gateway | App Svc | Credit Svc | Approval Svc | List Svc | Loan Mgmt | Notif Svc | Kafka | Redis | DB |
|----------|------------|---------|------------|--------------|----------|-----------|-----------|-------|-------|-----|
| **API Gateway** | - | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| **App Svc** | ✗ | - | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ |
| **Credit Svc** | ✗ | ✓ | - | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✓ |
| **Approval Svc** | ✗ | ✓ | ✗ | - | ✗ | ✗ | ✗ | ✓ | ✗ | ✓ |
| **List Svc** | ✗ | ✓ | ✗ | ✗ | - | ✗ | ✗ | ✗ | ✓ | ✓ |
| **Loan Mgmt** | ✗ | ✓ | ✗ | ✗ | ✗ | - | ✓ | ✓ | ✓ | ✓ |
| **Notif Svc** | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ | - | ✓ | ✗ | ✓ |

## 5. Các Luồng Giao Tiếp Chính

### 5.1 Luồng Đăng Ký Khoản Vay (Synchronous)

```
Client → API Gateway → Application Service
                          ├─→ Core Banking (xác thực khách hàng)
                          ├─→ White/Black List Service (kiểm tra danh sách)
                          ├─→ Credit Scoring Service (chấm điểm)
                          │     ├─→ Credit Scoring System
                          │     ├─→ CIC
                          │     └─→ Core Banking (dữ liệu lương)
                          └─→ Approval Service (phê duyệt)
```

### 5.2 Luồng Xử Lý Thanh Toán (Async + Sync)

```
Client → API Gateway → Loan Management Service
                          ├─→ Core Banking (hạch toán) [Sync]
                          ├─→ Kafka (PaymentProcessed event) [Async]
                          └─→ Notification Service (gửi xác nhận) [Async]
```

### 5.3 Luồng Thông Báo (Async)

```
Loan Management Service → Kafka (PaymentReminder event)
                              └─→ Notification Service
                                    ├─→ SMS Provider
                                    ├─→ Push Service
                                    └─→ Email Service
```

## 6. Các Quyết Định Kiến Trúc Container

| Quyết định | Lý do |
|-----------|-------|
| **6 services riêng biệt** | Single responsibility, independent scaling |
| **Database per service** | Service independence, no shared coupling |
| **Kafka cho async** | Decoupling, event-driven, audit trail |
| **Redis cho cache** | Fast access, TTL-based invalidation |
| **Kong API Gateway** | Centralized auth, rate limiting, routing |
| **Python/FastAPI** | Fast development, async support, type safety |

## 7. Ràng Buộc Kỹ Thuật

- Tất cả services sử dụng Python (FastAPI/Django)
- Tất cả databases sử dụng PostgreSQL
- Giao tiếp nội bộ qua REST/gRPC (sync) và Kafka (async)
- TLS 1.2+ cho mọi kết nối
- mTLS giữa các services