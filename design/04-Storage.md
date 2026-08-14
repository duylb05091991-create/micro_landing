# PHẦN D: STORAGE

## D.1 Chiến Lược Lưu Trữ Tổng Quan

### D.1.1 Các Loại Storage

| Loại Storage | Công nghệ | Mục đích | Dữ liệu |
|-------------|-----------|---------|---------|
| **Relational DB** | PostgreSQL | Dữ liệu giao dịch chính | Customers, Loans, Payments, Approvals |
| **Cache** | Redis | Dữ liệu truy cập nhanh | Credit scores, Blacklist, Whitelist |
| **Message Queue** | Kafka | Event streaming | Events, Audit trail |
| **Object Storage** | S3 | Backup, logs, documents | Backups, audit logs |
| **Search** | Elasticsearch | Logging & analytics | Application logs, metrics |

### D.1.2 Database per Service

```
Application Service     → app_db (PostgreSQL)
Credit Scoring Service  → credit_db (PostgreSQL)
Approval Service        → approval_db (PostgreSQL)
White/Black List Svc    → list_db (PostgreSQL)
Loan Management Svc     → loan_db (PostgreSQL)
Notification Service    → notification_db (PostgreSQL)
```

**Lý do tách database:**
- ✅ Service independence
- ✅ Khác nhau về scaling requirements
- ✅ Có thể dùng DB engine khác nhau
- ✅ Dễ migrate/thay thế service

**Thách thức:**
- ❌ Không có joins across DBs
- ✅ Giải pháp: API calls hoặc denormalization

---

## D.2 PostgreSQL Configuration

### D.2.1 Database Configuration

```yaml
# postgresql.conf
max_connections = 200
shared_buffers = 2GB
effective_cache_size = 6GB
work_mem = 16MB
maintenance_work_mem = 512MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 16MB
min_wal_size = 1GB
max_wal_size = 4GB
max_worker_processes = 8
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4
```

### D.2.2 Connection Pooling

```
Application → PgBouncer (Connection Pool) → PostgreSQL

Pool Configuration:
  ├─ pool_mode = transaction
  ├─ max_client_conn = 1000
  ├─ default_pool_size = 50
  ├─ min_pool_size = 10
  └─ reserve_pool_size = 5
```

### D.2.3 Read Replicas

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

**Read/Write Splitting:**
- Writes → Master
- Reads → Replicas (round-robin)
- Critical reads (idempotency check) → Master

---

## D.3 Redis Cache Configuration

### D.3.1 Redis Cluster

```
┌─────────────────────────────────────────────┐
│              Redis Cluster                  │
│                                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │ Master 1│  │ Master 2│  │ Master 3│     │
│  │  Node   │  │  Node   │  │  Node   │     │
│  └────┬────┘  └────┬────┘  └────┬────┘     │
│       │            │            │           │
│  ┌────▼────┐  ┌────▼────┐  ┌────▼────┐     │
│  │ Replica │  │ Replica │  │ Replica │     │
│  │  Node   │  │  Node   │  │  Node   │     │
│  └─────────┘  └─────────┘  └─────────┘     │
└─────────────────────────────────────────────┘

Configuration:
  ├─ 3 masters, 3 replicas
  ├─ cluster-enabled yes
  ├─ cluster-node-timeout 5000
  ├─ maxmemory 4GB
  ├─ maxmemory-policy allkeys-lru
  └─ appendonly yes
```

### D.3.2 Cache Keys & TTL

| Cache Key | Nội dung | TTL | Invalidation |
|-----------|---------|-----|-------------|
| `customer:{id}:score` | Điểm tín dụng | 1 ngày | Khi score mới |
| `customer:{id}:blacklist` | Trạng thái danh sách đen | 1 giờ | Khi cập nhật danh sách |
| `customer:{id}:whitelist` | Trạng thái danh sách trắng | 1 giờ | Khi cập nhật danh sách |
| `loan:{id}` | Thông tin khoản vay | 5 phút | Khi cập nhật |
| `pricing:tier:{score}` | Bảng giá theo điểm | 1 ngày | Khi cập nhật bảng giá |
| `application:{id}` | Thông tin hồ sơ | 5 phút | Khi cập nhật |
| `rate:limit:{ip}` | Rate limiting | 1 phút | Tự động |

### D.3.3 Cache Invalidation Strategy

```
1. TTL-based: Tự động hết hạn sau thời gian TTL
2. Event-based: Invalidate khi có sự kiện cập nhật
   - Credit score mới → Xóa cache score cũ
   - Cập nhật danh sách → Xóa cache danh sách
   - Thanh toán → Xóa cache khoản vay
3. Manual: Xóa cache sau thao tác quản trị
```

---

## D.4 Kafka Configuration

### D.4.1 Kafka Cluster

```
┌─────────────────────────────────────────────┐
│              Kafka Cluster                  │
│                                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │ Broker 1│  │ Broker 2│  │ Broker 3│     │
│  │  Node   │  │  Node   │  │  Node   │     │
│  └─────────┘  └─────────┘  └─────────┘     │
└─────────────────────────────────────────────┘

Configuration:
  ├─ 3 brokers
  ├─ replication.factor = 3
  ├─ min.insync.replicas = 2
  ├─ default.replication.factor = 3
  ├─ log.retention.hours = 168 (7 days)
  ├─ log.segment.bytes = 1GB
  └─ auto.create.topics.enable = false
```

### D.4.2 Topics

| Topic | Partitions | Retention | Mục đích |
|-------|-----------|-----------|----------|
| `application-events` | 6 | 7 days | Sự kiện đăng ký |
| `credit-score-events` | 6 | 7 days | Sự kiện chấm điểm |
| `approval-events` | 6 | 7 days | Sự kiện phê duyệt |
| `payment-events` | 6 | 7 days | Sự kiện thanh toán |
| `notification-events` | 6 | 7 days | Sự kiện thông báo |
| `audit-events` | 6 | 30 days | Audit trail |

### D.4.3 Consumer Groups

```
Consumer Group: application-service
  ├─ application-events
  └─ credit-score-events

Consumer Group: approval-service
  ├─ application-events
  └─ approval-events

Consumer Group: loan-management-service
  ├─ approval-events
  ├─ payment-events
  └─ notification-events

Consumer Group: notification-service
  ├─ payment-events
  └─ notification-events
```

---

## D.5 Object Storage (S3)

### D.5.1 S3 Buckets

| Bucket | Mục đích | Lifecycle |
|--------|---------|-----------|
| `micro-lending-backups` | Database backups | 30 days → Glacier |
| `micro-lending-logs` | Application logs | 7 days → Glacier |
| `micro-lending-documents` | Tài liệu (nếu có) | 7 years |
| `micro-lending-audit` | Audit logs | 7 years |

### D.5.2 Backup Strategy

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

---

## D.6 Ước Tính Dung Lượng Lưu Trữ

### D.6.1 Dữ Liệu Dự Kiến

Giả sử: 100,000 users, 10 khoản vay/user/năm

| Table | Rows | Disk |
|-------|------|------|
| customers | 100K | 50 MB |
| credit_scores | 1M | 200 MB |
| loans | 1M | 200 MB |
| overdraft_limits | 100K | 50 MB |
| repayment_schedules | 10M | 1 GB |
| payments | 5M | 500 MB |
| approvals | 1M | 200 MB |
| limit_increase_proposals | 500K | 100 MB |
| audit_logs | 50M | 5 GB |
| **Total** | **~70M** | **~7.5 GB** |

### D.6.2 Dung Lượng Theo Service

| Database | Dung lượng | Backup (30 ngày) | Total |
|----------|-----------|------------------|-------|
| app_db | 1.5 GB | 45 GB | 46.5 GB |
| credit_db | 500 MB | 15 GB | 15.5 GB |
| approval_db | 500 MB | 15 GB | 15.5 GB |
| list_db | 100 MB | 3 GB | 3.1 GB |
| loan_db | 2 GB | 60 GB | 62 GB |
| notification_db | 500 MB | 15 GB | 15.5 GB |
| **Total** | **5.1 GB** | **153 GB** | **158.1 GB** |

### D.6.3 Dung Lượng Cache & MQ

| Component | Dung lượng | Ghi chú |
|-----------|-----------|---------|
| Redis | 4 GB | maxmemory |
| Kafka | 50 GB | 7 days retention |
| Elasticsearch | 100 GB | Logs & metrics |
| **Total** | **154 GB** | |

### D.6.4 Tổng Dung Lượng

```
Database:      ~160 GB (với backup)
Cache + MQ:    ~154 GB
Object Storage: ~200 GB (backups, logs, audit)
─────────────────────────────
Total:         ~514 GB

→ Khuyến nghị: 1 TB storage cho năm đầu
```

---

## D.7 Data Retention & Archival

### D.7.1 Retention Policy

| Dữ liệu | Retention | Archival |
|---------|-----------|----------|
| Customers | Vĩnh viễn | - |
| Loans | 7 năm (pháp lý) | S3 Glacier |
| Payments | 7 năm (pháp lý) | S3 Glacier |
| Audit logs | 7 năm (pháp lý) | S3 Glacier |
| Credit scores | 2 năm | S3 Glacier |
| Notifications | 1 năm | S3 Glacier |
| Application logs | 30 ngày | S3 Glacier |
| Cache | TTL-based | - |
| Kafka events | 7 ngày | - |

### D.7.2 Archival Process

```
Production DB
  ↓
Daily: Backup → S3 (hot)
  ↓
Monthly: Archive → S3 Glacier (cold)
  ↓
Quarterly: Verify archive integrity
  ↓
Annually: Test restore from archive
```

---

## D.8 Data Security

### D.8.1 Encryption

```
At Rest:
  ├─ PostgreSQL: Transparent Data Encryption (TDE)
  ├─ Redis: Encryption at rest
  ├─ Kafka: Encryption at rest
  ├─ S3: Server-side encryption (SSE-KMS)
  └─ Keys: AWS KMS / HashiCorp Vault

In Transit:
  ├─ PostgreSQL: SSL/TLS
  ├─ Redis: TLS
  ├─ Kafka: TLS
  ├─ S3: HTTPS
  └─ All: TLS 1.2+
```

### D.8.2 PII Data Protection

```
Dữ liệu nhạy cảm (PII):
  ├─ Tên khách hàng
  ├─ Lương
  ├─ Số tài khoản
  ├─ Lịch sử tín dụng
  └─ Thông tin liên hệ

Biện pháp:
  ├─ Field-level encryption (AES-256)
  ├─ PII masking trong logs
  ├─ Access control (RBAC)
  ├─ Audit logging cho data access
  └─ Tuân thủ pháp luật Việt Nam
```

---

## D.9 Backup & Restore

### D.9.1 Backup Schedule

| Loại Backup | Frequency | Thời điểm | Retention |
|------------|-----------|----------|-----------|
| Full backup | Hàng ngày | 1 AM UTC | 30 ngày |
| WAL archiving | Liên tục | Real-time | 7 ngày |
| Replication | Real-time | Continuous | - |
| Test restore | Hàng tuần | Chủ nhật | - |

### D.9.2 Restore Procedure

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

---

## D.10 Storage Monitoring

### D.10.1 Metrics Cần Theo Dõi

| Metric | Threshold | Action |
|--------|-----------|--------|
| Disk usage | > 80% | 🟡 Alert |
| Disk usage | > 90% | 🔴 Page on-call |
| DB connections | > 80% pool | 🟡 Alert |
| Replication lag | > 5s | 🟡 Alert |
| Cache hit rate | < 80% | 🟡 Review |
| Kafka lag | > 1000 messages | 🟡 Alert |
| Backup success | 100% | 🔴 Fail → Alert |

### D.10.2 Storage Alerts

```
Alert: Disk usage > 80%
  ├─ Check disk usage
  ├─ Clean old logs
  ├─ Archive old data
  └─ Scale up if needed

Alert: Backup failed
  ├─ Check backup logs
  ├─ Retry backup
  ├─ Investigate root cause
  └─ Verify data integrity
```

---
