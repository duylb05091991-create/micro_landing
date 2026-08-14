# Architecture Decision Records (ADR)

## 1. Tổng Quan

Tài liệu này ghi lại các quyết định kiến trúc quan trọng (Architecture Decision Records) cho hệ thống Micro Lending. Mỗi ADR ghi nhận bối cảnh, quyết định, và hậu quả của một quyết định kiến trúc.

## 2. Danh Sách ADR

| ADR | Quyết định | Status | Ngày |
|-----|-----------|--------|------|
| ADR-001 | Microservices Architecture | Accepted | 2024-08-13 |
| ADR-002 | PostgreSQL as Primary Database | Accepted | 2024-08-13 |
| ADR-003 | Kafka for Async Messaging | Accepted | 2024-08-13 |
| ADR-004 | Credit Scoring Integration (Fail-Closed) | Accepted | 2024-08-13 |
| ADR-005 | Approval là quy trình hai giai đoạn | Accepted | 2024-08-13 |
| ADR-006 | Loan Management là dịch vụ có trạng thái | Accepted | 2024-08-13 |
| ADR-007 | Idempotency cho xử lý thanh toán | Accepted | 2024-08-13 |

---

## ADR-001: Microservices Architecture

**Status:** Accepted
**Date:** 2024-08-13

### Context

Hệ thống Micro Lending cần kiến trúc có khả năng mở rộng, triển khai độc lập, và hỗ trợ hai sản phẩm (tín chấp và thấu chi) với các đặc điểm khác nhau.

### Decision

Áp dụng kiến trúc **microservices** với mỗi service sở hữu database riêng. Chia hệ thống thành 6 services độc lập:
1. Application Service
2. Credit Scoring Service
3. Approval Service
4. White/Black List Service
5. Loan Management Service
6. Notification Service

### Consequences

**Ưu điểm:**
- ✅ Khả năng mở rộng độc lập
- ✅ Công nghệ linh hoạt
- ✅ Triển khai độc lập
- ✅ Khả năng cách ly lỗi

**Nhược điểm:**
- ❌ Phức tạp vận hành
- ❌ Distributed transactions
- ❌ Cross-service queries

### Alternatives Considered
- **Monolithic:** Dễ phát triển nhưng khó scale
- **Modular Monolith:** Trung gian nhưng giới hạn scaling

---

## ADR-002: PostgreSQL as Primary Database

**Status:** Accepted
**Date:** 2024-08-13

### Context

Hệ thống tài chính cần database có ACID compliance, strong consistency, và hỗ trợ transaction cho các giao dịch tài chính.

### Decision

Sử dụng **PostgreSQL** cho tất cả services (ban đầu dùng chung, sau đó tách riêng theo service).

### Rationale

- ACID compliance cho giao dịch tài chính
- Strong consistency guarantees
- Mature ecosystem
- JSONB support cho dữ liệu linh hoạt
- Read replicas & sharding capabilities

### Consequences

- ✅ Transaction safety đảm bảo
- ✅ Extensions phong phú (pg_cron, postgis)
- ❌ Cần quản lý connection pools
- ❌ Sharding phức tạp hơn NoSQL

---

## ADR-003: Kafka for Async Messaging

**Status:** Accepted
**Date:** 2024-08-13

### Context

Hệ thống cần event-driven architecture để giảm coupling, hỗ trợ async processing, và lưu trữ audit trail. Các services cần giao tiếp bất đồng bộ.

### Decision

Sử dụng **Apache Kafka** cho event streaming và async processing.

### Rationale

- Event sourcing capability
- Audit trail tự nhiên
- High throughput (có thể xử lý 10K+ msg/sec)
- Replay capability (có thể phát lại sự kiện)
- Consumer groups để scale

### Consequences

**✅ Ưu điểm:**
- Decoupling services
- Event-driven architecture
- Audit trail tự nhiên
- High throughput

**❌ Nhược điểm:**
- Thêm thành phần cần quản lý
- Eventual consistency
- Cần theo dõi consumer lag

### Topics
| Topic | Partitions | Retention |
|-------|-----------|-----------|
| `application-events` | 6 | 7 days |
| `credit-score-events` | 6 | 7 days |
| `approval-events` | 6 | 7 days |
| `payment-events` | 6 | 7 days |
| `notification-events` | 6 | 7 days |
| `audit-events` | 6 | 30 days |

---

## ADR-004: Credit Scoring Integration (Fail-Closed)

**Status:** Accepted
**Date:** 2024-08-13

### Context

Credit Scoring và CIC là hệ thống bên ngoài cung cấp điểm tín dụng, là đầu vào bắt buộc cho quyết định hạn mức và lãi suất. Cần định nghĩa cách tích hợp và xử lý khi hệ thống này không khả dụng.

### Decision

Tích hợp điểm tín dụng từ Credit Scoring và CIC là **đồng bộ** trên luồng đăng ký, trước bước phê duyệt. Khi hệ thống Credit Scoring/CIC ngừng hoạt động, hệ thống **đóng cửa an toàn** (không thể tiếp tục hồ sơ).

### Rationale

- Điểm tín dụng là đầu vào bắt buộc cho quyết định hạn mức và lãi suất
- Không thể phê duyệt hồ sơ mà không có điểm tín dụng
- Đảm bảo tính toàn vẹn của quyết định cho vay

### Consequences

- ✅ Ngăn chặn quyết định sai khi thiếu dữ liệu
- ✅ Tính toàn vẹn hệ thống
- ❌ Down time của Credit Scoring/CIC → Tạm dừng hồ sơ mới
- ✅ Vẫn cho phép quản lý khoản vay hiện có

---

## ADR-005: Approval là quy trình hai giai đoạn

**Status:** Accepted
**Date:** 2024-08-13

### Context

Hệ thống phê duyệt cần tự động hóa các hồ sơ đơn giản nhưng vẫn kiểm soát rủi ro cho các hồ sơ phức tạp. Cần định nghĩa quy trình phê duyệt.

### Decision

Hồ sơ trải qua bước **đánh giá theo quy tắc** (rule-based) trước, sau đó mới đến bước **phê duyệt thủ công theo phân quyền** (authority-based). Quy tắc không thông qua → tự động từ chối. Quy tắc thông qua → cần phê duyệt thủ công kèm kiểm tra phân quyền. Kiểm soát kép cho hạn mức ≥ 50M VND.

### Rationale

- Tự động hóa các hồ sơ đơn giản
- Kiểm soát rủi ro cho các hồ sơ phức tạp
- Kiểm soát kép cho hạn mức cao
- Tuân thủ phân quyền (RBAC)

### Consequences

- ✅ Tự động hóa hồ sơ hợp lệ
- ✅ Kiểm soát rủi ro
- ✅ Audit trail đầy đủ cho phê duyệt
- ❌ Phê duyệt thủ công gây trễ

---

## ADR-006: Loan Management là dịch vụ có trạng thái

**Status:** Accepted
**Date:** 2024-08-13

### Context

Quản lý khoản vay/hạn mức cần theo dõi trạng thái qua vòng đời. Xử lý thanh toán phải đảm bảo xử lý một lần (idempotency) để tránh lỗi tài chính.

### Decision

Quản lý khoản vay là **một dịch vụ có trạng thái** với các khả năng con: lịch trả nợ, nhắc nợ, xử lý trả nợ. Xử lý thanh toán phải đảm bảo **idempotency** (chỉ xử lý một lần).

### Rationale

- Cần theo dõi trạng thái khoản vay qua vòng đời
- Idempotency ngăn chặn xử lý trùng lặp
- Đảm bảo tính toàn vẹn tài chính
- Trả nợ trước hạn không bị phạt (theo yêu cầu)

### Consequences

- ✅ Theo dõi trạng thái chính xác
- ✅ Idempotency ngăn lỗi tài chính
- ✅ Hỗ trợ trả trước hạn
- ❌ Cần quản lý state cho dịch vụ này

---

## ADR-007: Redis đảm bảo Idempotency cho thanh toán

**Status:** Accepted
**Date:** 2024-08-13

### Context

Xử lý thanh toán trong hệ thống tài chính phải đảm bảo mỗi giao dịch chỉ được xử lý một lần, ngay cả khi có retry từ phía client hoặc khi gặp lỗi mạng.

### Decision

Sử dụng **Idempotency Key** kết hợp với cơ chế **check-then-act** trong database và **Redis cache** để đảm bảo chỉ xử lý một lần.

### Rationale

- Client có thể retry do timeout
- Đảm bảo tính toàn vẹn tài chính
- Tránh xử lý trùng lặp gây lỗi tài chính

### Consequences

**✅ Ưu điểm:**
- Đảm bảo tính toàn vẹn
- Xử lý đúng một lần
- Hỗ trợ retry an toàn

**❌ Nhược điểm:**
- Cần lưu trữ idempotency key
- Thêm độ phức tạp

---

## Phụ lục: ADR Process

### How to Add a New ADR

1. Tạo file mới theo mẫu: `ADR-XXX-TieuDe.md`
2. Điền trường thông tin
3. PR và review bởi kiến trúc sư
4. Sau khi approved, thêm vào danh sách ADR