# Khả Năng Mở Rộng & Hiệu Suất (Scalability & Performance)

## 1. Tổng Quan

Tài liệu này mô tả kiến trúc khả năng mở rộng và hiệu suất của hệ thống Micro Lending, bao gồm chiến lược scale, tối ưu hiệu suất, và các tiêu chí chất lượng.

## 2. Mục Tiêu Hiệu Suất

| Chỉ số | Mục tiêu | Cách đo |
|--------|----------|---------|
| **Response time** | < 2 giây | API p99 |
| **Throughput** | ≥ 1000 đơn/giờ | Requests/sec |
| **Availability** | ≥ 99.5% | Uptime |
| **Credit scoring** | < 5 giây | Integration latency |
| **Payment processing** | < 2 giây | Transaction time |

## 3. Chiến Lược Mở Rộng (Scaling Strategy)

### 3.1 Horizontal Scaling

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

### 3.2 Database Scaling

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

### 3.3 Read Replicas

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

## 4. Tối Ưu Hiệu Suất Service

### 4.1 Application Service

| Khu vực | Tối ưu | Kỹ thuật |
|---------|--------|----------|
| **API** | Response < 500ms | Async handlers, DB indexing |
| **Database** | Query < 100ms | Index, connection pooling |
| **Cache** | Hit rate > 80% | Redis caching |
| **Integration** | Core Banking < 10s | Timeout, retry |

**Optimization Strategy:**
```
1. Database indexing on frequently queried columns
2. Redis cache for credit scores & blacklist
3. PgBouncer for connection pooling
4. Async processing for non-critical operations
```

### 4.2 Credit Scoring Service

| Khu vực | Tối ưu | Kỹ thuật |
|----------|--------|----------|
| **API** | Response < 5s | Parallel API calls |
| **Integration** | Credit Scoring + CIC | Circuit breaker |
| **Cache** | Score cache | Redis TTL 1 day |

**Optimization Strategy:**
```
1. Parallel calls to Credit Scoring and CIC
2. Cache scores for 1 day
3. Batch DTI calculations
4. Circuit breaker for external systems
```

### 4.3 Approval Service

| Khu vực | Tối ưu | Kỹ thuật |
|----------|--------|----------|
| **Rule Engine** | Evaluation < 1s | Drools optimized |
| **Database** | Query < 100ms | Index on status |
| **Queue** | Consumer lag < 1000 | Consumer group scaling |

### 4.4 Loan Management Service

| Khu vực | Tối ưu | Kỹ thuật |
|----------|--------|----------|
| **Payment** | Idempotency check | Redis + DB |
| **Schedule** | Generation | Batch processing |
| **Queue** | Event processing | Kafka consumer group |

## 5. Tối Ưu Hiệu Suất Database

### 5.1 Indexing Strategy

```sql
-- Indexes cho truy vấn thường xuyên
CREATE INDEX idx_customers_salary ON customers(salary);
CREATE INDEX idx_customers_credit_score ON customers(credit_score);
CREATE INDEX idx_applications_customer ON applications(customer_id);
CREATE INDEX idx_applications_status ON applications(status);
CREATE INDEX idx_loans_customer ON loans(customer_id);
CREATE INDEX idx_loans_status ON loans(status);
CREATE INDEX idx_payments_idempotency ON payments(idempotency_key);
CREATE INDEX idx_schedules_due_date ON repayment_schedules(due_date);
```

### 5.2 Query Optimization

```
Original: SELECT * FROM payments WHERE schedule_id = ?
Optimized: SELECT id, amount, status FROM payments WHERE schedule_id = ?
```

**Best Practices:**
- Use SELECT only needed columns
- Use LIMIT for pagination
- Avoid SELECT N+1 queries
- Use JOINs sparingly across services

### 5.3 Connection Pooling

```
Application → PgBouncer (Connection Pool) → PostgreSQL

Pool Configuration:
  ├─ pool_mode = transaction
  ├─ max_client_conn = 1000
  ├─ default_pool_size = 50
  ├─ min_pool_size = 10
  └─ reserve_pool_size = 5
```

### 5.4 Caching Strategy

| Cache Key | Content | TTL | Purpose |
|-----------|---------|-----|---------|
| `customer:{id}:score` | Credit score | 1 day | Fast access |
| `customer:{id}:blacklist` | Blacklist status | 1 hour | Fast check |
| `customer:{id}:whitelist` | Whitelist status | 1 hour | Fast check |
| `pricing:tier:{score}` | Pricing tiers | 1 day | Fast lookup |
| `application:{id}` | Application details | 5 min | Fast access |

## 6. Tối Ưu Hiệu Suất Kafka

### 6.1 Kafka Configuration

```
Kafka Cluster:
  ├─ 3 brokers
  ├─ 6 partitions per topic
  ├─ replication factor = 3
  └─ max throughput: 10K msg/sec

Topic Configuration:
  ├─ retention.ms = 604800000 (7 days)
  ├─ compression = lz4
  └─ acks = all
```

### 6.2 Consumer Scaling

```
Consumer Group: loan-management-service
  ├─ 3 consumers (one per partition)
  ├─ max.poll.records = 500
  └─ auto.offset.reset = earliest
```

## 7. Performance Testing

### 7.1 Load Testing Scenarios

| Scenario | Load | Duration | Metric |
|----------|------|----------|--------|
| **Normal load** | 1000 req/s | 1 hour | Baseline |
| **Peak load** | 5000 req/s | 30 min | Peak performance |
| **Stress test** | 10000 req/s | 15 min | Failure point |
| **Soak test** | 2000 req/s | 24 hours | Memory leak |

### 7.2 Performance Test Tools

```
Load Testing: JMeter, k6, Gatling
Monitoring:   Prometheus, Grafana
Profiling:    py-spy, cProfile
```

### 7.3 Performance Quality Gates

- API p99 response < 2s
- Database query < 100ms
- Cache hit rate > 80%
- Throughput ≥ 1000 requests/hour
- CPU usage < 70%
- Memory usage < 80%

## 8. Scale-out Strategy

### 8.1 When to Scale

| Indication | Action |
|------------|--------|
| CPU > 70% | Scale out application |
| Memory > 80% | Scale out application |
| p99 > 2s | Scale out + optimize |
| DB connections > 80% | Scale database |
| Kafka lag > 1000 | Scale consumer |

### 8.2 Scale Limits

| Service | Min | Max | Auto-scale |
|---------|-----|-----|------------|
| Application | 2 | 10 | ✓ |
| Credit Scoring | 2 | 5 | ✓ |
| Approval | 2 | 5 | ✓ |
| Loan Management | 2 | 10 | ✓ |
| Notification | 2 | 5 | ✓ |

## 9. Capacity Planning

### 9.1 Current Estimate

```
Users: 100K
Applications/hour: 500
Peak: 1000/hour
Transactions: 10K/day

Service CPU (peak): 40%
Service Memory (peak): 60%
DB CPU (peak): 35%
DB Connections (peak): 60% pool
```

### 9.2 Growth Projection

| Year | Users | Transactions | Throughput |
|------|-------|-------------|------------|
| Year 1 | 100K | 1M | 1000/hour |
| Year 2 | 250K | 2.5M | 2500/hour |
| Year 3 | 500K | 5M | 5000/hour |

### 9.3 Resources Required

| Year | Application | Database | Storage |
|------|-------------|----------|---------|
| Year 1 | 6 instances | 6 nodes | 1 TB |
| Year 2 | 12 instances | 12 nodes | 2 TB |
| Year 3 | 24 instances | 24 nodes | 4 TB |

## 10. Performance Monitoring

### 10.1 Key Metrics

| Metric | Threshold | Alert |
|--------|-----------|-------|
| Response time (p50) | < 500ms | Warning |
| Response time (p95) | < 1s | Warning |
| Response time (p99) | < 2s | Danger |
| Error rate | < 1% | Danger |
| Request rate | Stable | Warning |
| CPU usage | < 70% | Warning |
| Memory | < 80% | Warning |
| Database connections | < 90% | Warning |
| Cache hit rate | > 80% | Warning |

### 10.2 Alerts

```
Warning: p95 response time > 1s
Danger: p99 response time > 2s
Critical: Error rate > 5%
Critical: Credit Scoring API error > 5%
```

## 11. Best Practices

### 11.1 Code Optimization

- Use async/await
- Minimize I/O operations
- Optimize SQL queries
- Use connection pooling
- Cache frequently used data

### 11.2 Architecture Optimization

- **Scale out horizontally** (not up vertically)
- **Decouple services** with message queue
- **Asynchronous** for non-critical operations
- **Circuit breaker** for external calls
- **Cache** at multiple levels
