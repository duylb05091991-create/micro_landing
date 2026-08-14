# Checklist Kiến Trúc (Architecture Checklist)

## 1. Tổng Quan

Tài liệu này là checklist tổng hợp các tiêu chí kiểm tra kiến trúc cho hệ thống Micro Lending. Sử dụng checklist này để đánh giá kiến trúc đã đáp ứng tất cả các yêu cầu hay chưa.

## 2. Checklist Kiến Trúc Tổng Quan

### 2.1 Kiến Trúc Hệ Thống

- [ ] **Bounded Context**: Một bối cảnh có giới hạn duy nhất với hai sản phẩm dùng chung dịch vụ nội bộ
- [ ] **Microservices**: 6 services riêng biệt với trách nhiệm rõ ràng
- [ ] **Database per Service**: Mỗi service sở hữu database riêng
- [ ] **Event-Driven**: Sử dụng Kafka cho async messaging
- [ ] **Loose Coupling**: Service độc lập, giao tiếp qua API
- [ ] **Single Responsibility**: Mỗi service chỉ handle một domain
- [ ] **Fail-Closed**: Credit Scoring/CIC down → đóng hồ sơ
- [ ] **Security by Design**: Bảo mật là priority từ đầu
- [ ] **Scalability**: Khả năng mở rộng theo chiều ngang
- [ ] **Resilience**: Circuit breaker, retry, timeout management

### 2.2 Kiến Trúc Dữ Liệu

- [ ] **ACID Compliance**: PostgreSQL transactions đảm bảo toàn vẹn
- [ ] **Normalization (3NF)**: Tránh redundancy dữ liệu
- [ ] **Indexing**: Index trên cột truy vấn thường xuyên
- [ ] **Idempotency**: Đảm bảo xử lý thanh toán một lần
- [ ] **Audit Trail**: Ghi log mọi giao dịch
- [ ] **Encryption at Rest**: AES-256
- [ ] **Backup hàng ngày**: Full backup + WAL archiving
- [ ] **Retention policy**: Rõ ràng cho từng loại dữ liệu
- [ ] **Read Replicas**: Master-slave replication
- [ ] **Connection Pooling**: PgBouncer

### 2.3 Kiến Trúc Ứng Dụng

- [ ] **API Gateway (Kong)**: Rate limiting, auth, routing
- [ ] **RESTful API**: Thiết kế chuẩn
- [ ] **API Versioning**: `/api/v1/...`
- [ ] **Error Handling**: Mã lỗi rõ ràng
- [ ] **Retry Strategy**: Exponential backoff
- [ ] **Circuit Breaker**: cho external calls
- [ ] **Fail-Closed**: Credit Scoring/CIC down
- [ ] **RBAC**: Role-based access control
- [ ] **Audit Logging**: Action được audit
- [ ] **Idempotency**: Payment processing

### 2.4 Kiến Trúc Hạ Tầng

- [ ] **Load Balancer**: Nginx/ALB
- [ ] **Auto-scaling**: 2-10 instances
- [ ] **CI/CD Pipeline**: Lint → Test → Build → Deploy
- [ ] **Monitoring**: Prometheus + Grafana
- [ ] **Logging**: ELK Stack / Loki
- [ ] **Tracing**: Jaeger
- [ ] **Alerting**: PagerDuty
- [ ] **Disaster Recovery**: RTO/RPO targets
- [ ] **Security**: WAF, TLS 1.2+
- [ ] **Secrets Management**: Vault/Secrets Manager

### 2.5 Cấu Hình

- [ ] **12-Factor App**: Config qua environment variables
- [ ] **Environment Separation**: Dev/Staging/Prod riêng biệt
- [ ] **Version Control**: Config được quản lý phiên bản
- [ ] **Secrets Separation**: Secrets không trong code
- [ ] **Centralized Management**: Config Service/Consul
- [ ] **Auditability**: Mọi thay đổi cấu hình được log
- [ ] **Rollback**: Có thể rollback cấu hình
- [ ] **Business Rules Configurable**: Pricing tiers, approval rules

## 3. Checklist Theo Service

### 3.1 Application Service

- [ ] Hạn mức tối đa: **≤ 100 triệu VND**
- [ ] Thời hạn tối đa: **≤ 7 năm** (tín chấp)
- [ ] Xác thực khách hàng hiện hữu & hưởng lương
- [ ] Xác thực trước khi xử lý
- [ ] Tính lãi suất cá nhân hóa theo điểm tín dụng
- [ ] Giải ngân & kích hoạt hạn mức đúng quy trình
- [ ] Gửi sự kiện ApplicationSubmitted → Kafka

### 3.2 Credit Scoring Service

- [ ] Hệ thống tích hợp Credit Scoring (đồng bộ)
- [ ] Hệ thống tích hợp CIC (đồng bộ)
- [ ] Fail-closed khi Credit Scoring/CIC down
- [ ] Kiểm tra DTI với ngưỡng phù hợp
- [ ] Lấy dữ liệu lương từ Core Banking
- [ ] Ánh xạ điểm → hạn mức & lãi suất (pricing_tiers)
- [ ] Gửi sự kiện CreditScored → Kafka

### 3.3 Approval Service

- [ ] Đánh giá theo quy tắc (rule-based)
- [ ] Quy tắc không thông qua → tự động từ chối
- [ ] Định tuyến phê duyệt theo phân quyền
- [ ] Kiểm tra phân quyền người phê duyệt
- [ ] Kiểm soát kép cho hạn mức ≥ 50M VND
- [ ] Escalation khi không có người phê duyệt
- [ ] Audit log tất cả hành động phê duyệt

### 3.4 White/Black List Service

- [ ] Kiểm tra danh sách trước bước chấm điểm tín dụng
- [ ] Blacklist: danh sách đen luôn từ chối (bất kể điểm tín dụng)
- [ ] Whitelist: không bỏ qua bước chấm điểm (chỉ ưu tiên xử lý)
- [ ] Chỉ nhân viên có thẩm quyền mới quản lý danh sách
- [ ] Cache danh sách trong Redis

### 3.5 Loan Management Service

- [ ] Tạo lịch trả nợ sau khi kích hoạt
- [ ] Gửi nhắc nợ trước ngày đến hạn
- [ ] Gửi nhắc nợ tăng cường khi trễ hạn
- [ ] Xử lý thanh toán với idempotency key
- [ ] Cập nhật lịch trả nợ và lịch sử thanh toán
- [ ] Xử lý thanh toán thất bại bằng retry
- [ ] Trả nợ trước hạn không phạt
- [ ] Đề xuất nâng hạn mức chỉ khi thanh toán đúng hạn

### 3.6 Notification Service

- [ ] Gửi SMS/Push/Email
- [ ] Scheduling notifications
- [ ] Delivery rate ≥ 95%
- [ ] Latency < 1 minute
- [ ] No duplicate notifications

## 4. Checklist Bảo Mật

### 4.1 Authentication & Authorization

- [ ] JWT tokens với expiry ngắn
- [ ] Token refresh
- [ ] RBAC enforcement
- [ ] Scope validation
- [ ] Resource ownership check
- [ ] Data-level permissions
- [ ] Device fingerprint

### 4.2 Encryption

- [ ] TLS 1.2+ cho mọi kết nối
- [ ] AES-256 encryption at rest
- [ ] Field-level encryption cho PII
- [ ] PII masking trong logs
- [ ] Key management (KMS/Vault)
- [ ] Key rotation (90 ngày)
- [ ] mTLS giữa các services

### 4.3 API Security

- [ ] Rate limiting
- [ ] Input validation
- [ ] SQL injection prevention
- [ ] XSS prevention
- [ ] CSRF protection
- [ ] Security headers

### 4.4 Secrets Management

- [ ] Secrets không nằm trong code
- [ ] Secrets lưu trong Vault/Secrets Manager
- [ ] Rotation định kỳ
- [ ] IAM roles cho access
- [ ] Secrets scanning trong CI/CD

### 4.5 Audit & Compliance

- [ ] Audit log tất cả các actions
- [ ] Audit log immutable
- [ ] Retention policy cho audit logs
- [ ] Tuân thủ pháp luật Việt Nam
- [ ] OWASP Top 10 scan

## 5. Checklist Độ Tin Cậy & dự phòng

### 5.1 Độ tin cậy

- [ ] Uptime ≥ 99.5%
- [ ] RTO ≤ 1 giờ
- [ ] RPO ≤ 15 phút
- [ ] Payment xử lý 100% chính xác
- [ ] Idempotency đảm bảo
- [ ] Retry & timeout cho external calls
- [ ] Circuit breaker đã cấu hình

### 5.2 Dự phòng

- [ ] Backup hàng ngày
- [ ] Backup lưu trong S3
- [ ] Backup được mã hóa
- [ ] Test restore hàng tuần
- [ ] Standby database (different region)
- [ ] Point-in-time recovery
- [ ] Monthly DR drill

## 6. Checklist Giám sát

### 6.1 Metrics

- [ ] Prometheus thu thập metrics
- [ ] Grafana dashboards
- [ ] Performance metrics (p50, p95, p99)
- [ ] Business metrics (approval rate, payment rate)
- [ ] Resource metrics (CPU, memory, disk)
- [ ] Database metrics (connections, query latency)

### 6.2 Logging

- [ ] Elasticsearch thu thập logs
- [ ] Structured logging (JSON)
- [ ] Log masking cho PII
- [ ] Log retention policy
- [ ] Log aggregation

### 6.3 Tracing

- [ ] Jaeger distributed tracing
- [ ] Trace IDs xuyên service
- [ ] Span attribution
- [ ] Performance profiling

## 7. Checklist Kiến trúc Evolution

### Phase 1 (MVP - Months 0-4)

- [ ] Monolithic architecture with single database
- [ ] Synchronous APIs
- [ ] Basic monitoring

### Phase 2 (Enhancement - Months 4-6)

- [ ] Start microservices migration
- [ ] Credit Scoring Service → Separate
- [ ] Approval Service → Separate
- [ ] Async messaging for notifications

### Phase 3 (Scale - Months 6-12)

- [ ] All services independent
- [ ] Event-driven architecture
- [ ] Advanced monitoring & observability

## 8. Checklist Triển Khai

### 8.1 Trước Triển Khai

- [ ] Docker image built
- [ ] Image scanned (CVE)
- [ ] Secrets configured
- [ ] Database migrations ready
- [ ] Health checks ready
- [ ] Rollback plan ready

### 8.2 Trong Triển Khai

- [ ] Blue-green or rolling update
- [ ] Smoke tests passed
- [ ] Monitoring checks
- [ ] Alerting configured
- [ ] Runbooks updated

### 8.3 Sau Triển Khai

- [ ] Monitoring verified
- [ ] Alerts working
- [ ] Backup running
- [ ] Disaster recovery plan valid

## 9. Checklist Compliance

- [ ] GDPR - Data protection
- [ ] SOC 2 - Security & availability
- [ ] OWASP Top 10 - Security vulnerabilities
- [ ] 12-Factor App - Application design
- [ ] Luật ngân hàng Việt Nam - Tuân thủ pháp lý

## 10. Code Quality Standards

- [ ] Code coverage ≥ 80%
- [ ] No cyclomatic complexity > 10
- [ ] No code duplication > 5%
- [ ] Zero critical security issues
- [ ] All APIs documented
- [ ] All dependencies scanned
- [ ] No hardcoded secrets
- [ ] Error handling consistent