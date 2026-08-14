## Phụ Lục: Checklist Thiết Kế

### Data Checklist
- [ ] Database per service
- [ ] ACID compliance
- [ ] Indexing trên cột truy vấn thường xuyên
- [ ] Idempotency key cho thanh toán
- [ ] Audit log cho mọi giao dịch
- [ ] Encryption at rest (AES-256)
- [ ] Backup hàng ngày
- [ ] Retention policy

### App Checklist
- [ ] 6 services riêng biệt
- [ ] API Gateway (Kong)
- [ ] RESTful API design
- [ ] Event-driven (Kafka)
- [ ] Circuit breaker pattern
- [ ] Retry strategy
- [ ] Fail-closed khi Credit Scoring/CIC down
- [ ] RBAC enforcement
- [ ] Audit logging

### Infrastructure Checklist
- [ ] Load balancer
- [ ] Auto-scaling (2-10 instances)
- [ ] CI/CD pipeline
- [ ] Monitoring (Prometheus + Grafana)
- [ ] Logging (ELK Stack)
- [ ] Tracing (Jaeger)
- [ ] Alerting (PagerDuty)
- [ ] Disaster recovery plan
- [ ] Security (WAF, TLS 1.2+)

### Storage Checklist
- [ ] PostgreSQL cho dữ liệu giao dịch
- [ ] Redis cho cache
- [ ] Kafka cho event streaming
- [ ] S3 cho backup & logs
- [ ] Read replicas
- [ ] Connection pooling (PgBouncer)
- [ ] Backup & restore procedure
- [ ] Data retention policy
- [ ] Storage monitoring
