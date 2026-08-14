# Tài Liệu Kiến Trúc Chi Tiết - Hệ Thống Micro Lending

## 1. Tổng Quan

Tài liệu này mô tả kiến trúc chi tiết cho hệ thống Micro Lending, cung cấp hai sản phẩm cho khách hàng cá nhân **đang đi làm hưởng lương** và **là khách hàng hiện hữu của ngân hàng**: **Tín chấp (Unsecured Loan)** và **Thấu chi (Overdraft)**. Kiến trúc được thiết kế theo mô hình **Microservices** với **Domain-Driven Design (DDD)**, đảm bảo khả năng mở rộng, bảo trì, độ tin cậy và bảo mật cao.

## 2. Mục Tiêu Kiến Trúc

| Mục tiêu | Mô tả | Đo lường |
|----------|-------|----------|
| **Scalability** | Hệ thống có thể mở rộng theo chiều ngang | Xử lý ≥ 1000 đơn vay/giờ |
| **Reliability** | Độ tin cậy cao, ít downtime | Uptime ≥ 99.5% |
| **Security** | Bảo mật dữ liệu và giao dịch | AES-256, TLS 1.2+, RBAC |
| **Maintainability** | Dễ bảo trì, mở rộng | Microservices, loose coupling |
| **Performance** | Phản hồi nhanh | API response < 2 giây |
| **Compliance** | Tuân thủ pháp lý | Luật ngân hàng Việt Nam |

## 3. Nguyên Tắc Kiến Trúc

### 3.1 Core Principles

| Nguyên tắc | Mô tả | Implementation |
|-----------|------|-----------------|
| **Bounded Context** | Một bối cảnh có giới hạn duy nhất với hai sản phẩm dùng chung dịch vụ nội bộ | Context/container diagrams |
| **Microservices** | Chia nhỏ thành các service độc lập | 6 services riêng biệt |
| **Database per Service** | Mỗi service sở hữu database riêng | 6 database riêng biệt |
| **Event-Driven** | Giao tiếp bất đồng bộ qua message queue | Kafka |
| **Loose Coupling** | Service độc lập, giao tiếp qua API | REST/gRPC, async messaging |
| **Single Responsibility** | Mỗi service chỉ handle một domain | Service separation |
| **Security by Design** | Bảo mật là priority từ đầu | AuthN, AuthZ, encryption |
| **Fail-Closed** | Từ chối khi không chắc chắn | Credit Scoring/CIC down → đóng hồ sơ |

### 3.2 Anti-patterns Cần Tránh

| Anti-pattern | Tác hại | Thay thế |
|-------------|--------|---------|
| **Monolith** | Khó scale, deploy chậm | Microservices |
| **Shared Database** | Coupling cao, khó rollback | Database per service |
| **Synchronous calls** | Cascading failures | Async messaging (Kafka) |
| **God Objects** | Phức tạp, khó test | Separation of concerns |
| **Hard-coded values** | Khó maintain, inflexible | Configuration management |
| **Tight coupling** | Khó thay đổi, phụ thuộc lẫn nhau | Dependency injection, interfaces |

## 4. Cấu Trúc Tài Liệu

| Phần | File | Nội dung |
|------|------|----------|
| Tổng quan | `00-Overview.md` | Giới thiệu chung, mục tiêu, nguyên tắc |
| Context | `01-Context.md` | Sơ đồ ngữ cảnh hệ thống (C4 Level 1) |
| Containers | `02-Containers.md` | Sơ đồ container (C4 Level 2) |
| Components | `03-Components.md` | Sơ đồ component chi tiết (C4 Level 3) |
| Services | `04-Services.md` | Kiến trúc chi tiết từng service |
| Data Architecture | `05-DataArchitecture.md` | Kiến trúc dữ liệu, database, cache |
| Security Architecture | `06-SecurityArchitecture.md` | Kiến trúc bảo mật |
| Deployment Architecture | `07-DeploymentArchitecture.md` | Kiến trúc triển khai, CI/CD |
| Scalability | `08-Scalability.md` | Khả năng mở rộng & hiệu suất |
| Resilience | `09-Resilience.md` | Độ tin cậy & khả năng chịu lỗi |
| Observability | `10-Observability.md` | Giám sát & quan sát hệ thống |
| ADR | `11-ADR.md` | Architecture Decision Records |
| Checklist | `12-Checklist.md` | Checklist kiến trúc |

## 5. Tổng Quan Kiến Trúc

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

## 6. Các Quyết Định Kiến Trúc Chính

| Quyết định | Lựa chọn | Lý do |
|-----------|---------|-------|
| **Kiến trúc** | Microservices | Khả năng mở rộng, triển khai độc lập |
| **Database** | PostgreSQL | ACID compliance cho giao dịch tài chính |
| **Message Queue** | Kafka | Event streaming, audit trail, high throughput |
| **Cache** | Redis | Truy cập nhanh, TTL-based invalidation |
| **API Gateway** | Kong | Rate limiting, auth, routing |
| **Tích hợp Credit Scoring** | Đồng bộ, fail-closed | Điểm tín dụng là đầu vào bắt buộc |
| **Phê duyệt** | Hai giai đoạn (quy tắc + phân quyền) | Tự động hóa + kiểm soát rủi ro |
| **Xử lý thanh toán** | Idempotency | Đảm bảo xử lý một lần |

## 7. Công Nghệ Sử Dụng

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

## 8. Ràng Buộc Kiến Trúc

- Hạn mức tối đa: **100 triệu VND** (cả tín chấp và thấu chi)
- Thời hạn tối đa: **7 năm** (chỉ tín chấp)
- Lãi suất được cá nhân hóa theo điểm tín dụng
- Phê duyệt yêu cầu **cả** quy tắc thông qua lẫn người phê duyệt có thẩm quyền
- Tích hợp Credit Scoring/CIC là **đồng bộ** trên luồng đăng ký
- Credit Scoring/CIC down → **đóng cửa an toàn** (fail-closed)
- Xử lý thanh toán phải đảm bảo **idempotency**
- Tuân thủ luật ngân hàng và tài chính Việt Nam