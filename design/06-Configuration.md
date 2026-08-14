# PHẦN F: CONFIGURATION DESIGN (Thiết Kế Cấu Hình)

## F.1 Nguyên Tắc Quản Lý Cấu Hình

### F.1.1 Configuration Management Principles

| Nguyên tắc | Mô tả | Implementation |
|-----------|------|-----------------|
| **12-Factor App** | Cấu hình qua environment variables | Không hardcode |
| **Environment Separation** | Dev/Staging/Prod riêng biệt | Config per environment |
| **Version Control** | Cấu hình được quản lý phiên bản | Git + Config files |
| **Secrets Separation** | Secrets không nằm trong code | Vault / Secrets Manager |
| **Centralized Management** | Quản lý tập trung | Config Service / Consul |
| **Auditability** | Mọi thay đổi cấu hình được ghi log | Audit trail |
| **Rollback Capability** | Có thể rollback cấu hình | Versioned configs |

### F.1.2 Cấu Trúc Cấu Hình

```
config/
├── base/                          # Cấu hình chung
│   ├── application.yaml
│   ├── database.yaml
│   ├── redis.yaml
│   ├── kafka.yaml
│   └── security.yaml
├── development/                   # Cấu hình Dev
│   ├── application.yaml
│   ├── database.yaml
│   └── secrets.env
├── staging/                       # Cấu hình Staging
│   ├── application.yaml
│   ├── database.yaml
│   └── secrets.env
└── production/                    # Cấu hình Production
    ├── application.yaml
    ├── database.yaml
    └── secrets.env (Vault)
```

---

## F.2 Cấu Hình Theo Môi Trường

### F.2.1 Environment Configuration Matrix

| Cấu hình | Development | Staging | Production |
|----------|------------|---------|------------|
| **Log level** | DEBUG | INFO | WARN |
| **Debug mode** | true | false | false |
| **Database** | Local PostgreSQL | RDS PostgreSQL | RDS PostgreSQL HA |
| **Redis** | Local | ElastiCache | ElastiCache Cluster |
| **Kafka** | Local | MSK | MSK Cluster |
| **API Gateway** | Local Kong | Kong | Kong HA |
| **Rate limiting** | Thấp | Trung bình | Cao |
| **Encryption** | Disabled | Enabled | Enabled |
| **Monitoring** | Basic | Full | Full + Alerting |

### F.2.2 Environment Variables

```yaml
# Ví dụ: application-service configuration
application:
  name: application-service
  port: 8000
  environment: ${ENV:development}
  log_level: ${LOG_LEVEL:INFO}
  debug: ${DEBUG:false}

database:
  host: ${DB_HOST:localhost}
  port: ${DB_PORT:5432}
  name: ${DB_NAME:app_db}
  user: ${DB_USER:app_user}
  password: ${DB_PASSWORD}  # Từ Vault/Secrets Manager
  max_connections: ${DB_MAX_CONNECTIONS:50}
  min_connections: ${DB_MIN_CONNECTIONS:5}

redis:
  host: ${REDIS_HOST:localhost}
  port: ${REDIS_PORT:6379}
  password: ${REDIS_PASSWORD}
  max_connections: ${REDIS_MAX_CONNECTIONS:50}

kafka:
  bootstrap_servers: ${KAFKA_BOOTSTRAP_SERVERS:localhost:9092}
  group_id: ${KAFKA_GROUP_ID:application-service}
  auto_offset_reset: ${KAFKA_AUTO_OFFSET_RESET:earliest}
```

---

## F.3 Cấu Hình Service

### F.3.1 Application Service Configuration

```yaml
# application-service.yaml
service:
  name: application-service
  version: 1.0.0
  port: 8000

business_rules:
  max_loan_amount: 100000000        # 100M VND
  max_loan_term_months: 84          # 7 năm
  max_overdraft_limit: 100000000    # 100M VND
  income_multiplier: 10             # Hạn mức = lương × 10
  dti_threshold: 0.40               # 40% DTI
  dual_control_threshold: 50000000  # Kiểm soát kép ≥ 50M

interest_calculation:
  method: daily_balance             # Tính lãi trên dư nợ hàng ngày
  days_in_year: 365
  rounding: 2                       # 2 chữ số thập phân
  precision: 0.01                   # ±0.01 VND

integration:
  core_banking:
    base_url: ${CORE_BANKING_URL}
    timeout_ms: 10000
    retries: 2
    circuit_breaker:
      failure_threshold: 5
      timeout_ms: 30000
  credit_scoring:
    base_url: ${CREDIT_SCORING_URL}
    timeout_ms: 10000
    retries: 2
    fail_closed: true               # Đóng cửa an toàn khi down
```

### F.3.2 Credit Scoring Service Configuration

```yaml
# credit-scoring-service.yaml
service:
  name: credit-scoring-service
  version: 1.0.0
  port: 8001

credit_scoring:
  sources:
    - name: credit_scoring_system
      weight: 0.6                  # Trọng số 60%
      timeout_ms: 10000
      retries: 2
      fail_closed: true
    - name: cic
      weight: 0.4                  # Trọng số 40%
      timeout_ms: 10000
      retries: 2
      fail_closed: true

  score_range:
    min: 300
    max: 850

  dti:
    threshold: 0.40
    hard_reject: 0.50              # Từ chối nếu DTI > 50%

  cache:
    score_ttl_seconds: 86400       # 1 ngày
    pricing_ttl_seconds: 86400     # 1 ngày
```

### F.3.3 Approval Service Configuration

```yaml
# approval-service.yaml
service:
  name: approval-service
  version: 1.0.0
  port: 8002

approval:
  rules_engine: drools             # Rule engine
  dual_control:
    enabled: true
    threshold: 50000000            # ≥ 50M VND
  escalation:
    timeout_hours: 24              # Leo thang sau 24h
    max_escalation_level: 3

authority_levels:
  - level: 1
    max_limit: 20000000            # ≤ 20M
    requires_dual: false
  - level: 2
    max_limit: 50000000            # ≤ 50M
    requires_dual: false
  - level: 3
    max_limit: 100000000           # ≤ 100M
    requires_dual: true
```

### F.3.4 Loan Management Service Configuration

```yaml
# loan-management-service.yaml
service:
  name: loan-management-service
  version: 1.0.0
  port: 8004

repayment:
  schedule_generation: monthly
  grace_period_days: 3             # Thời gian gia hạn
  overdue_reminder_days: [1, 3, 7] # Nhắc nợ tăng cường
  early_repayment_penalty: 0       # Không phạt trả trước

payment:
  idempotency:
    enabled: true
    key_ttl_days: 90
  retry:
    max_retries: 3
    backoff: exponential
    initial_delay_ms: 1000

limit_increase:
  proposal:
    min_stable_months: 6           # ≥ 6 tháng thanh toán đúng hạn
    max_increase_percent: 50       # Tăng tối đa 50%
    proposal_expiry_days: 30       # Hết hạn sau 30 ngày
```

### F.3.5 Notification Service Configuration

```yaml
# notification-service.yaml
service:
  name: notification-service
  version: 1.0.0
  port: 8005

notification:
  channels:
    sms:
      provider: twilio
      enabled: true
      priority: high
    push:
      provider: firebase
      enabled: true
      priority: high
    email:
      provider: ses
      enabled: true
      priority: medium

  templates:
    payment_reminder:
      before_due_days: [3, 1]      # Nhắc trước 3 ngày và 1 ngày
    overdue_reminder:
      after_due_days: [1, 3, 7]    # Nhắc sau 1, 3, 7 ngày trễ
    limit_increase:
      immediate: true

  retry:
    max_retries: 3
    backoff: exponential
    initial_delay_ms: 5000
```

---

## F.4 Cấu Hình Database

### F.4.1 PostgreSQL Configuration

```yaml
# database.yaml
postgresql:
  common:
    max_connections: 200
    shared_buffers: 2GB
    effective_cache_size: 6GB
    work_mem: 16MB
    maintenance_work_mem: 512MB
    checkpoint_completion_target: 0.9
    wal_buffers: 16MB
    min_wal_size: 1GB
    max_wal_size: 4GB
    max_worker_processes: 8
    max_parallel_workers_per_gather: 4
    max_parallel_workers: 8
    max_parallel_maintenance_workers: 4

  databases:
    app_db:
      host: ${APP_DB_HOST}
      port: 5432
      name: app_db
      pool_size: 50
      min_pool_size: 10
      max_pool_size: 100
      ssl: required
    credit_db:
      host: ${CREDIT_DB_HOST}
      port: 5432
      name: credit_db
      pool_size: 30
      min_pool_size: 5
      max_pool_size: 50
      ssl: required
    approval_db:
      host: ${APPROVAL_DB_HOST}
      port: 5432
      name: approval_db
      pool_size: 30
      min_pool_size: 5
      max_pool_size: 50
      ssl: required
    list_db:
      host: ${LIST_DB_HOST}
      port: 5432
      name: list_db
      pool_size: 20
      min_pool_size: 5
      max_pool_size: 30
      ssl: required
    loan_db:
      host: ${LOAN_DB_HOST}
      port: 5432
      name: loan_db
      pool_size: 50
      min_pool_size: 10
      max_pool_size: 100
      ssl: required
    notification_db:
      host: ${NOTIF_DB_HOST}
      port: 5432
      name: notification_db
      pool_size: 20
      min_pool_size: 5
      max_pool_size: 30
      ssl: required

  connection_pooling:
    pg_bouncer:
      pool_mode: transaction
      max_client_conn: 1000
      default_pool_size: 50
      min_pool_size: 10
      reserve_pool_size: 5
      server_idle_timeout: 300
```

### F.4.2 Read Replica Configuration

```yaml
read_replicas:
  app_db:
    replicas: 2
    read_write_splitting: true
    critical_reads_to_master: true   # Idempotency check → Master
  loan_db:
    replicas: 2
    read_write_splitting: true
    critical_reads_to_master: true
  credit_db:
    replicas: 1
    read_write_splitting: true
  approval_db:
    replicas: 1
    read_write_splitting: true
```

---

## F.5 Cấu Hình Cache & Message Queue

### F.5.1 Redis Configuration

```yaml
# redis.yaml
redis:
  cluster:
    enabled: true
    nodes: 3
    replicas_per_node: 1
    cluster_node_timeout: 5000

  memory:
    maxmemory: 4GB
    maxmemory_policy: allkeys-lru
    maxmemory_samples: 10

  persistence:
    appendonly: yes
    appendfsync: everysec
    save:
      - "900 1"
      - "300 10"
      - "60 10000"

  security:
    requirepass: ${REDIS_PASSWORD}
    tls: true
    rename_commands:
      - "FLUSHALL"
      - "FLUSHDB"
      - "CONFIG"

  keys:
    customer_score:
      ttl_seconds: 86400           # 1 ngày
    blacklist:
      ttl_seconds: 3600            # 1 giờ
    whitelist:
      ttl_seconds: 3600            # 1 giờ
    loan:
      ttl_seconds: 300             # 5 phút
    pricing_tier:
      ttl_seconds: 86400           # 1 ngày
    application:
      ttl_seconds: 300             # 5 phút
    rate_limit:
      ttl_seconds: 60              # 1 phút
```

### F.5.2 Kafka Configuration

```yaml
# kafka.yaml
kafka:
  cluster:
    brokers: 3
    replication_factor: 3
    min_insync_replicas: 2

  topics:
    application-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168         # 7 ngày
    credit-score-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168
    approval-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168
    payment-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168
    notification-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 168
    audit-events:
      partitions: 6
      replication_factor: 3
      retention_hours: 720         # 30 ngày

  producer:
    acks: all
    retries: 3
    batch_size: 16384
    linger_ms: 5
    compression_type: lz4

  consumer:
    auto_offset_reset: earliest
    enable_auto_commit: false
    max_poll_records: 500
    session_timeout_ms: 30000
    heartbeat_interval_ms: 3000
```

---

## F.6 Cấu Hình Business Rules

### F.6.1 Pricing Tiers Configuration

```yaml
# pricing-tiers.yaml
pricing_tiers:
  unsecured_loan:
    - tier: A
      min_score: 750
      max_score: 850
      max_limit: 100000000         # 100M VND
      interest_rate: 0.008         # 0.8%/tháng
    - tier: B
      min_score: 700
      max_score: 749
      max_limit: 80000000          # 80M VND
      interest_rate: 0.010         # 1.0%/tháng
    - tier: C
      min_score: 650
      max_score: 699
      max_limit: 60000000          # 60M VND
      interest_rate: 0.012         # 1.2%/tháng
    - tier: D
      min_score: 600
      max_score: 649
      max_limit: 40000000          # 40M VND
      interest_rate: 0.015         # 1.5%/tháng
    - tier: E
      min_score: 550
      max_score: 599
      max_limit: 20000000          # 20M VND
      interest_rate: 0.018         # 1.8%/tháng
    - tier: F
      min_score: 300
      max_score: 549
      max_limit: 0                 # Từ chối
      interest_rate: 0.000

  overdraft:
    - tier: A
      min_score: 750
      max_score: 850
      max_limit: 100000000
      interest_rate: 0.010
    - tier: B
      min_score: 700
      max_score: 749
      max_limit: 80000000
      interest_rate: 0.012
    - tier: C
      min_score: 650
      max_score: 699
      max_limit: 60000000
      interest_rate: 0.014
    - tier: D
      min_score: 600
      max_score: 649
      max_limit: 40000000
      interest_rate: 0.017
    - tier: E
      min_score: 550
      max_score: 599
      max_limit: 20000000
      interest_rate: 0.020
    - tier: F
      min_score: 300
      max_score: 549
      max_limit: 0
      interest_rate: 0.000
```

### F.6.2 Approval Rules Configuration

```yaml
# approval-rules.yaml
approval_rules:
  - rule_name: "DTI_CHECK"
    description: "Kiểm tra tỷ lệ nợ trên thu nhập"
    condition:
      field: dti_ratio
      operator: "<="
      value: 0.40
    action: PASS
    priority: 100

  - rule_name: "MIN_CREDIT_SCORE"
    description: "Điểm tín dụng tối thiểu"
    condition:
      field: credit_score
      operator: ">="
      value: 550
    action: PASS
    priority: 90

  - rule_name: "BLACKLIST_CHECK"
    description: "Không nằm trong danh sách đen"
    condition:
      field: blacklist_flag
      operator: "=="
      value: false
    action: PASS
    priority: 100

  - rule_name: "EMPLOYMENT_CHECK"
    description: "Khách hàng đang đi làm hưởng lương"
    condition:
      field: employment_status
      operator: "=="
      value: "SALARIED"
    action: PASS
    priority: 80

  - rule_name: "MAX_AMOUNT_CHECK"
    description: "Hạn mức không vượt 100M VND"
    condition:
      field: amount
      operator: "<="
      value: 100000000
    action: PASS
    priority: 70

  - rule_name: "MAX_TERM_CHECK"
    description: "Thời hạn không vượt 7 năm (tín chấp)"
    condition:
      field: term
      operator: "<="
      value: 84
    action: PASS
    priority: 70
```

### F.6.3 DTI Thresholds Configuration

```yaml
# dti-config.yaml
dti:
  thresholds:
    - max_dti: 0.30
      action: APPROVE_FULL        # Duyệt hạn mức đầy đủ
    - max_dti: 0.40
      action: APPROVE_REDUCED     # Duyệt hạn mức giảm 20%
    - max_dti: 0.50
      action: APPROVE_REDUCED_50  # Duyệt hạn mức giảm 50%
    - max_dti: 1.00
      action: REJECT              # Từ chối

  calculation:
    include_existing_debt: true    # Bao gồm nợ hiện có
    include_new_loan: true         # Bao gồm khoản vay mới
    monthly_income_source: core_banking  # Lương từ ngân hàng lõi
```

### F.6.4 Limit Increase Rules Configuration

```yaml
# limit-increase-rules.yaml
limit_increase:
  eligibility:
    min_stable_months: 6           # ≥ 6 tháng thanh toán đúng hạn
    max_overdue_count: 0           # Không có khoản trễ hạn
    min_active_months: 12          # Khoản vay hoạt động ≥ 12 tháng

  proposal:
    max_increase_percent: 50       # Tăng tối đa 50%
    min_increase_amount: 5000000   # Tăng tối thiểu 5M VND
    proposal_expiry_days: 30       # Hết hạn sau 30 ngày
    max_active_proposals: 1        # Tối đa 1 đề xuất đang chờ

  recalculation:
    use_latest_credit_score: true  # Dùng điểm tín dụng mới nhất
    use_latest_salary: true        # Dùng lương mới nhất
    recheck_dti: true              # Kiểm tra lại DTI
```

---

## F.7 Feature Flags

### F.7.1 Feature Flag Configuration

```yaml
# feature-flags.yaml
feature_flags:
  unsecured_loan:
    enabled: true
    rollout_percent: 100

  overdraft:
    enabled: true
    rollout_percent: 100

  credit_scoring_integration:
    enabled: true
    rollout_percent: 100

  limit_increase_proposal:
    enabled: true
    rollout_percent: 50           # Triển khai dần 50%

  dual_control_approval:
    enabled: true
    rollout_percent: 100

  early_repayment_no_penalty:
    enabled: true
    rollout_percent: 100

  enhanced_reminder:
    enabled: false                # Chưa bật
    rollout_percent: 0
```

### F.7.2 Feature Flag Management

```
Feature Flag Service:
  ├─ Centralized management (LaunchDarkly / Config Service)
  ├─ Real-time updates
  ├─ A/B testing support
  ├─ Kill switch (tắt nhanh khi có sự cố)
  └─ Audit log cho mọi thay đổi

Rollout Strategy:
  1. Canary: 5% users → 2 tuần
  2. Gradual: 25% → 50% → 75%
  3. Full: 100%
  4. Rollback: Tắt ngay nếu có vấn đề
```

---

## F.8 Cấu Hình Monitoring & Alerting

### F.8.1 Monitoring Configuration

```yaml
# monitoring.yaml
prometheus:
  scrape_interval: 15s
  evaluation_interval: 15s
  retention: 15d

grafana:
  dashboards:
    - overview
    - services
    - database
    - business_metrics
    - security

alerting:
  rules:
    - name: "HighErrorRate"
      condition: "error_rate > 1%"
      severity: critical
      action: page_on_call

    - name: "HighResponseTime"
      condition: "p99_response_time > 3s"
      severity: warning
      action: alert_team

    - name: "DBConnectionPool"
      condition: "db_connections > 90%"
      severity: warning
      action: alert_team

    - name: "DiskSpace"
      condition: "disk_free < 10%"
      severity: critical
      action: page_on_call

    - name: "CreditScoringFailure"
      condition: "credit_scoring_error_rate > 5%"
      severity: warning
      action: alert_team

    - name: "PaymentFailure"
      condition: "payment_error_rate > 1%"
      severity: critical
      action: page_on_call

    - name: "Uptime"
      condition: "uptime < 99.5%"
      severity: critical
      action: page_on_call
```

### F.8.2 Logging Configuration

```yaml
# logging.yaml
logging:
  format: json
  level: ${LOG_LEVEL:INFO}

  fields:
    - timestamp
    - level
    - service
    - message
    - request_id
    - customer_id
    - duration_ms

  sensitive_fields:
    - password
    - token
    - api_key
    - salary
    - phone_number
    - email

  masking:
    enabled: true
    patterns:
      - pattern: "\\d{10,}"
        replacement: "***"
      - pattern: "[\\w.+-]+@[\\w-]+\\.[\\w.]+"
        replacement: "***@***"

  retention:
    hot_days: 30
    warm_days: 180
    cold_years: 7
```

---

## F.9 Configuration Versioning & Audit

### F.9.1 Configuration Versioning

```
Config Repository (Git):
  ├─ Branch per environment (dev, staging, prod)
  ├─ Tag per release (v1.0.0, v1.1.0)
  ├─ Code review cho mọi thay đổi
  ├─ CI validation (schema check, syntax check)
  └─ Rollback capability (git revert)

Config Service (Runtime):
  ├─ Versioned configs
  ├─ Hot reload
  ├─ Audit trail
  └─ Rollback support
```

### F.9.2 Configuration Audit

```sql
-- Bảng config_audit_log
CREATE TABLE config_audit_log (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    config_key    VARCHAR(200) NOT NULL,
    old_value     JSONB,
    new_value     JSONB,
    changed_by    UUID NOT NULL,
    changed_at    TIMESTAMPTZ DEFAULT NOW(),
    environment   VARCHAR(20) NOT NULL,
    reason        TEXT,
    request_id    VARCHAR(100)
);

-- Indexes
CREATE INDEX idx_config_audit_key ON config_audit_log(config_key);
CREATE INDEX idx_config_audit_time ON config_audit_log(changed_at);
CREATE INDEX idx_config_audit_env ON config_audit_log(environment);
```

### F.9.3 Configuration Change Process

```
1. Developer tạo change request
2. Code review (2 reviewers)
3. CI validation (schema, syntax, security scan)
4. Deploy to Dev → Test
5. Deploy to Staging → Test
6. Approval (Release Manager)
7. Deploy to Production
8. Verify (monitoring, smoke tests)
9. Audit log ghi nhận
10. Rollback plan sẵn sàng
```

---

## F.10 Configuration Checklist

### Security Configuration Checklist
- [ ] TLS 1.2+ cho mọi kết nối
- [ ] AES-256 encryption at rest
- [ ] Field-level encryption cho PII
- [ ] JWT tokens với expiry ngắn
- [ ] RBAC enforcement
- [ ] Rate limiting
- [ ] Secrets trong Vault (không trong code)
- [ ] Audit log đầy đủ
- [ ] Security headers
- [ ] Fail-closed behavior

### Service Configuration Checklist
- [ ] Environment variables (không hardcode)
- [ ] Config per environment (dev/staging/prod)
- [ ] Business rules configurable
- [ ] Timeout & retry configuration
- [ ] Circuit breaker configuration
- [ ] Feature flags
- [ ] Versioned configs
- [ ] Config audit trail

### Database Configuration Checklist
- [ ] Connection pooling (PgBouncer)
- [ ] Read replicas
- [ ] Backup schedule
- [ ] Retention policy
- [ ] Encryption at rest
- [ ] Indexing strategy
- [ ] Query timeout

### Monitoring Configuration Checklist
- [ ] Prometheus metrics
- [ ] Grafana dashboards
- [ ] Alert rules
- [ ] Log aggregation (ELK)
- [ ] Distributed tracing (Jaeger)
- [ ] Log masking cho PII
- [ ] Retention policy cho logs

---
