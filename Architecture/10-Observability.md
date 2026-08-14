# Giám Sát & Quan Sát Hệ Thống (Observability)

## 1. Tổng Quan

Tài liệu này mô tả kiến trúc giám sát và quan sát của hệ thống Micro Lending, bao gồm ba trụ cột quan sát (metrics, logging, tracing), monitoring stack, và alerting.

## 2. Ba Trụ Cột Quan Sát (Three Pillars of Observability)

### 2.1 Metrics (Định Lượng)

```
- Request rate
- Response time (p50, p95, p99)
- Error rate
- CPU/Memory usage
- Database connections
- Cache hit rate
- Credit scoring success rate
- Approval rate
- Payment success rate
```

### 2.2 Logging (Sự Kiện Chi Tiết)

```json
{
  "timestamp": "2024-08-13T10:30:00Z",
  "level": "INFO",
  "service": "approval-service",
  "message": "Application approved",
  "customer_id": "cust_123",
  "application_id": "app_456",
  "approver": "user_789",
  "request_id": "req_xyz",
  "duration_ms": 150
}
```

### 2.3 Tracing (Luồng Request)

```
Request → Application Service → Credit Scoring Service → Approval Service
  │         (100ms)                (200ms)                (150ms)
  └─────────────────────── Total: 450ms
```

## 3. Monitoring Stack

### 3.1 Kiến Trúc Monitoring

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

### 3.2 Thành Phần Giám Sát

| Component | Công nghệ | Mục đích |
|-----------|----------|----------|
| **Metrics Collection** | Prometheus | Thu thập metrics |
| **Visualization** | Grafana | Hiển thị dashboards |
| **Logging** | ELK Stack (Elasticsearch, Logstash, Kibana) | Log aggregation |
| **Tracing** | Jaeger / Zipkin | Distributed tracing |
| **Alerting** | Alertmanager → PagerDuty | Gửi alert |
| **Uptime** | Health checks | Kiểm tra availability |

## 4. Metrics Chi Tiết

### 4.1 Performance Metrics

| Loại | Metrics | Threshold |
|------|---------|-----------|
| **Performance** | Response time (p50, p95, p99) | p99 < 2s |
| **Performance** | Request rate | - |
| **Performance** | Error rate | < 1% |
| **Resource** | CPU usage | < 70% |
| **Resource** | Memory usage | < 80% |
| **Resource** | Disk space | > 10% free |

### 4.2 Database Metrics

| Metric | Threshold |
|--------|-----------|
| Connection pool | < 90% |
| Query latency | < 100ms |
| Replication lag | < 5s |
| Cache hit rate | > 80% |
| Backup success | 100% |

### 4.3 Business Metrics

| Metric | Threshold | Mô tả |
|--------|-----------|-------|
| Credit scoring success rate | > 95% | Tỷ lệ chấm điểm thành công |
| Approval rate | - | Tỷ lệ phê duyệt |
| Payment success rate | > 99% | Tỷ lệ thanh toán thành công |
| Application conversion rate | - | Tỷ lệ chuyển đổi đơn |
| Average loan amount | - | Hạn mức trung bình |
| Average interest rate | - | Lãi suất trung bình |

## 5. Logging Strategy

### 5.1 Log Format

```json
{
  "timestamp": "2024-08-13T10:30:00Z",
  "level": "INFO",
  "service": "application-service",
  "message": "Application created",
  "customer_id": "cust_123",
  "application_id": "app_456",
  "amount": 50000000,
  "type": "UNSECURED_LOAN",
  "request_id": "req_xyz",
  "duration_ms": 150
}
```

### 5.2 Log Levels

| Level | Sử dụng cho |
|-------|------------|
| **DEBUG** | Debug chi tiết (chỉ dev) |
| **INFO** | Sự kiện thông thường |
| **WARN** | Cảnh báo, không nguy hiểm |
| **ERROR** | Lỗi cần xử lý |
| **CRITICAL** | Lỗi nghiêm trọng |

### 5.3 Log Masking (PII)

```yaml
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
```

### 5.4 Log Retention

```
Hot storage (Elasticsearch): 30 ngày
Warm storage (S3): 6 tháng
Cold storage (S3 Glacier): 7 năm (pháp lý)
```

## 6. Distributed Tracing

### 6.1 Trace Flow

```
Client Request
  ↓
API Gateway (request_id: req_xyz)
  ↓
Application Service (span: apply_application, 100ms)
  ↓
Credit Scoring Service (span: calculate_score, 200ms)
  ↓
Approval Service (span: evaluate_approval, 150ms)

Total: 450ms
```

### 6.2 Trace Fields

```
Trace:
  ├─ trace_id: trace_123
  ├─ span_id: span_456
  ├─ service: application-service
  ├─ operation: POST /applications/apply
  ├─ duration_ms: 100
  └─ status: SUCCESS
```

### 6.3 Tracing Config

```
Jaeger Configuration:
  ├─ sampling_rate: 100% (production)
  ├─ max_traces: 10000
  ├─ service_names: all services
  └─ storage: Elasticsearch
```

## 7. Dashboards

### 7.1 Dashboard Overview

| Dashboard | Metrics | Audience |
|-----------|---------|----------|
| **Overview** | System-wide health | Ops |
| **Services** | Per-service metrics | Dev, Ops |
| **Database** | DB performance | DBA |
| **Business** | Business KPIs | Business, Ops |
| **Security** | Security events | Security |

### 7.2 Example Dashboard Metrics

```
Service Overview:
  ├─ CPU usage
  ├─ Memory usage
  ├─ Request rate
  ├─ Error rate
  ├─ Response time (p50, p95, p99)
  └─ Health status

Database Dashboard:
  ├─ Connections
  ├─ Query latency
  ├─ Cache hit rate
  ├─ Replication lag
  └─ Backup status
```

## 8. Alerts

### 8.1 Alert Thresholds

| Alert | Threshold | Action |
|-------|-----------|--------|
| High Error Rate | > 1% | 🔴 Page on-call |
| High Response Time | p99 > 3s | 🟡 Investigate |
| DB Connection Pool | > 90% | 🟡 Scale DB |
| Disk Space | < 10% | 🟡 Alert ops |
| Credit Scoring Failure | > 5% | 🟡 Review config |
| Approval Failure | > 5% | 🟡 Review config |
| Payment Failure | > 1% | 🔴 Page on-call |
| Uptime | < 99.5% | 🔴 Page on-call |

### 8.2 Alert Channels

```
Email: notification@example.com (P3)
Slack: #micro-lending-alerts (P2)
SMS: Operations team (P1)
PagerDuty: On-call (P0)
```

### 8.3 Alert Rules

```yaml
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

## Alert Flow

```
Metrics/Logs/Traces
  ├─ Prometheus (metrics) → Grafana (dashboards) → Alertmanager → PagerDuty
  ├─ ELK Stack (logs) → Kibana (dashboards) → Alerting
  ├─ Jaeger (traces) → Kibana (dashboards)
  └─ Alertmanager rules → PagerDuty / Email / Slack
```

## Observability Quality Gates

- [ ] All services export metrics
- [ ] All services have health checks
- [ ] All services have liveness probes
- [ ] All external calls traced
- [ ] All business events logged
- [ ] PII masked in logs
- [ ] Dashboards for all metrics
- [ ] Alerting configured
- [ ] Alert thresholds documented
- [ ] Runbooks created