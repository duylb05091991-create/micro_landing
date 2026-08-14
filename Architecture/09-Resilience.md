# Độ Tin Cậy & Khả Năng Chịu Lỗi (Resilience & Fault Tolerance)

## 1. Tổng Quan

Tài liệu này mô tả kiến trúc độ tin cậy và khả năng chịu lỗi của hệ thống Micro Lending, bao gồm circuit breaker, retry strategy, timeout management, graceful degradation, và fail-safe behaviors.

## 2. Mục Tiêu Độ Tin Cậy

| Chỉ số | Mục tiêu | Ghi chú |
|--------|----------|---------|
| **Availability** | ≥ 99.5% | Uptime |
| **RPO** | ≤ 15 min | Maximum data loss |
| **RTO** | ≤ 1 hour | Maximum downtime |
| **Payment reliability** | 100% | Idempotency |
| **Data accuracy** | ≤ ±0.01 VND | Financial accuracy |

## 3. Resilience Patterns

### 3.1 Circuit Breaker Pattern

```
Service A → [Circuit Breaker] → Service B

States:
  ├─ CLOSED: Normal, requests pass through
  ├─ OPEN: Failures exceed threshold (5%), requests blocked
  └─ HALF_OPEN: Testing if service recovered (after 30s)

Transition:
  CLOSED --[error rate > 5%]--→ OPEN
  OPEN --[timeout 30s]--→ HALF_OPEN
  HALF_OPEN --[success]--→ CLOSED
  HALF_OPEN --[failure]--→ OPEN
```

**Configuration:**
```
Circuit Breaker Config:
  ├─ failure_threshold: 5%
  ├─ timeout_ms: 30000
  ├─ half_open_max_calls: 3
  └─ success_threshold: 2
```

### 3.2 Retry Strategy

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

**Retry Configuration:**
```
Retry Config:
  ├─ max_retries: 3
  ├─ initial_delay_ms: 1000
  ├─ backoff: exponential (1s, 2s, 4s)
  └─ jitter: ±20%
```

### 3.3 Timeout Management

| Operation | Timeout | Retry |
|-----------|---------|-------|
| Database query | 5s | 3 |
| Credit Scoring API | 10s | 2 |
| CIC API | 10s | 2 |
| Core Banking API | 10s | 2 |
| Payment processing | 10s | 3 |

### 3.4 Graceful Degradation

```
Scenario: Credit Scoring/CIC down
  ├─ Không thể xử lý hồ sơ mới (fail-closed)
  ├─ ✓ Vẫn cho phép quản lý khoản vay hiện có
  ├─ ✓ Gửi thông báo cho khách hàng
  └─ ✓ Alert operations team

Scenario: Notification Service down
  ├─ ✓ Vẫn xử lý thanh toán
  ├─ ✓ Lưu notification vào queue
  └─ ✓ Retry khi service hồi phục

Scenario: Cache (Redis) down
  ├─ ✓ Vẫn truy cập database trực tiếp
  ├─ ✓ Giảm hiệu suất nhưng hệ thống hoạt động
  └─ ✓ Alert operations team
```

## 4. Fail-Closed Behavior

### 4.1 Fail-Closed Scenarios

| Scenario | Behavior | Fallback |
|----------|----------|----------|
| **Credit Scoring/CIC down** | Không thể tiếp tục hồ sơ | Queue applications |
| **Core Banking down** | Không thể hạch toán | Retry, queue |
| **Database down** | Không thể truy cập dữ liệu | Failover to replica |
| **Kafka down** | Không thể gửi sự kiện | Buffer events |

### 4.2 Fail-Closed Policy

```
1. Credit Scoring/CIC unavailable
   → Không thể xử lý hồ sơ mới
   → Thông báo lỗi CREDIT_SCORING_UNAVAILABLE
   → Queue hồ sơ cho xử lý sau (nếu cần)

2. Core Banking unavailable
   → Không thể xác thực/hạch toán
   → Retry (3 lần, exponential backoff)
   → Circuit breaker cho external calls
   → Fail-closed cho quyết định cho vay

3. Database unavailable
   → Failover sang standby/replica
   → Khởi động lại service
   → Restore từ backup nếu cần
```

## 5. Data Consistency & Idempotency

### 5.1 Idempotency

```
Payment Processing với idempotency:
1. Client gửi payment với idempotency_key
2. Service kiểm tra idempotency_key trong database
3. Nếu key đã tồn tại:
   - Trả về kết quả trước đó
   - Không xử lý lại
4. Nếu key chưa tồn tại:
   - Xử lý thanh toán
   - Ghi kết quả với idempotency_key
   - Trả về kết quả
```

**Source of errors:**
- Client retries: Client gửi lại do timeout
- Network events: Mất kết nối giữa chừng
- Service retries: Internal retry logic

**Solution:**
- Unique constraint trên idempotency_key
- Check-then-act pattern
- Transaction isolation

### 5.2 Transactional Outbox

```
Application → Transaction (DB + Outbox)
  └─ DB transaction thành công → Ghi event vào outbox table
  └─ Outbox worker → Publish event đến Kafka
  └─ Kafka publish thành công → Đánh dấu event đã gửi
```

## 6. Data Backup & Recovery

### 6.1 Backup Strategy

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

### 6.2 Restore Procedure

```
1. Xác định thời điểm restore (point-in-time)
2. Chọn backup phù hợp
3. Restore full backup
4. Apply WAL logs đến thời điểm mong muốn
5. Verify data consistency
6. Switch application to restored DB
7. Monitor metrics
8. Post-restore review
```

## 7. High Availability (HA) Architecture

### 7.1 High Availability Design

```
┌──────────────────────────────────────────────────────────────┐
│                     Availability Zones                        │
│                                                              │
│  ┌────────────────────┐    ┌────────────────────┐             │
│  │   Zone A           │    │   Zone B           │             │
│  │  ┌──────────────┐  │    │  ┌──────────────┐  │             │
│  │  │ App Svc      │  │    │  │ App Svc      │  │             │
│  │  │ (2 pods)     │  │    │  │ (2 pods)     │  │             │
│  │  └──────────────┘  │    │  └──────────────┘  │             │
│  │  ┌──────────────┐  │    │  ┌──────────────┐  │             │
│  │  │ DB Master    │  │    │  │ DB Standby   │  │             │
│  │  └──────────────┘  │    │  └──────────────┘  │             │
│  └────────────────────┘    └────────────────────┘             │
└──────────────────────────────────────────────────────────────┘

Load Balancer: Round-robin across zones
Database: Master in Zone A, Standby in Zone B (real-time sync)
```

### 7.2 Failover Procedure

```
1. Detect failure (health check fails)
2. Alert operations team
3. Promote read replica to master
4. Update DNS/connection strings
5. Verify data consistency
6. Monitor metrics
7. Post-incident review
```

## 8. Resilience Monitoring

### 8.1 Key Resilience Metrics

| Metric | Threshold | Alert |
|--------|-----------|-------|
| Error rate | < 1% | Warning |
| Circuit breaker | OPEN > 30s | Critical |
| Retry rate | < 5% | Warning |
| Timeout rate | < 2% | Warning |
| Failover | - | Information |
| Backup success | 100% | Critical |
| Backup lag | < 1 min | Warning |

### 8.2 Alerting

```
Alert: Circuit breaker OPEN
  ├─ Xác định service bị ảnh hưởng
  ├─ Kiểm tra trạng thái service phụ thuộc
  ├─ Điều tra root cause
  └─ Chờ service hồi phục hoặc scale

Alert: Availability < 99.5%
  ├─ Đo lường availability trong 30 ngày
  ├─ Xác định các sự cố gây downtime
  ├─ Cải thiện high availability
  └─ Update incident report
```

## 9. Chaos Engineering

### 9.1 Chaos Test Scenarios

| Scenario | Purpose | Interval |
|----------|---------|----------|
| **Kill service** | Test failover | Monthly |
| **Network partition** | Test resilience | Quarterly |
| **Database failover** | Test HA | Quarterly |
| **Load spike** | Test scaling | Monthly |
| **Credit Scoring down** | Test fail-closed | Monthly |

### 9.2 Rollback Strategy

```
Rollback triggers:
  ├─ Error rate > 5%
  ├─ p99 > 3s
  ├─ Circuit breaker OPEN trên critical dependencies
  └─ Data consistency issues

Rollback procedure:
1. Trigger rollback to previous version
2. Restore from backup if needed
3. Verify system integrity
4. Monitor metrics
5. Post-mortem review
```

## 10. Resilience Quality Gates

- [ ] All services have health checks
- [ ] All external calls have timeout
- [ ] All external calls have retry
- [ ] Circuit breaker enabled for all external calls
- [ ] Payments have idempotency keys
- [ ] Database has backup schedule
- [ ] Disaster recovery plan documented
- [ ] Chaos testing performed monthly
- [ ] Failover tested monthly
- [ ] Alerting configured for all critical metrics