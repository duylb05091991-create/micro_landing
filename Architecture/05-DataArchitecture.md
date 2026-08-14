# Kiến Trúc Dữ Liệu (Data Architecture)

## 1. Tổng Quan

Tài liệu này mô tả kiến trúc dữ liệu của hệ thống Micro Lending, bao gồm chiến lược lưu trữ, database per service, caching, message queue, và các quy tắc nghiệp vụ dữ liệu.

## 2. Chiến Lược Lưu Trữ Tổng Quan

### 2.1 Các Loại Storage

| Loại Storage | Công nghệ | Mục đích | Dữ liệu |
|-------------|-----------|---------|---------|
| **Relational DB** | PostgreSQL | Dữ liệu giao dịch chính | Customers, Loans, Payments, Approvals |
| **Cache** | Redis | Dữ liệu truy cập nhanh | Credit scores, Blacklist, Whitelist |
| **Message Queue** | Kafka | Event streaming | Events, Audit trail |
| **Object Storage** | S3 | Backup, logs, documents | Backups, audit logs |
| **Search** | Elasticsearch | Logging & analytics | Application logs, metrics |

### 2.2 Database per Service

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

## 3. Sơ Đồ ERD (Entity Relationship Diagram)

```
┌─────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│    Customer     │ 1    N│  CreditScore     │ 1    N│   Application    │
│─────────────────│───────│──────────────────│───────│──────────────────│
│ id (PK)         │       │ id (PK)          │       │ id (PK)          │
│ name            │       │ customer_id (FK) │       │ customer_id (FK) │
│ salary          │       │ score            │       │ type             │
│ employment_status│      │ source           │       │ amount           │
│ credit_score    │       │ calculated_at    │       │ term             │
│ blacklist_flag  │       │ status           │       │ status           │
│ whitelist_flag  │       └──────────────────┘       │ created_at       │
│ created_at      │                                  │ updated_at       │
│ updated_at      │                                  └────────┬─────────┘
└────────┬────────┘                                           │
         │ 1                                                  │ N
         │                                                    │
         │ 1                                                  │ 1
┌────────▼────────┐                                  ┌────────▼─────────┐
│  Blacklist      │                                  │     Approval     │
│─────────────────│                                  │──────────────────│
│ id (PK)         │                                  │ id (PK)          │
│ customer_id (FK)│                                  │ application_id(FK)│
│ reason          │                                  │ rule_result      │
│ added_by        │                                  │ approver         │
│ added_at        │                                  │ authority_level  │
└─────────────────┘                                  │ decision         │
                                                     │ timestamp        │
┌─────────────────┐                                  │ dual_control     │
│  Whitelist      │                                  └──────────────────┘
│─────────────────│
│ id (PK)         │       ┌──────────────────┐       ┌──────────────────┐
│ customer_id (FK)│       │      Loan        │       │ OverdraftLimit   │
│ reason          │       │──────────────────│       │──────────────────│
│ added_by        │       │ id (PK)          │       │ id (PK)          │
│ added_at        │       │ application_id(FK)│      │ application_id(FK)│
└─────────────────┘       │ customer_id (FK) │       │ customer_id (FK) │
                          │ amount           │       │ limit_amount     │
                          │ interest_rate    │       │ interest_rate    │
                          │ term             │       │ status           │
                          │ start_date       │       │ activated_at     │
                          │ end_date         │       │ created_at       │
                          │ status           │       └────────┬─────────┘
                          └────────┬─────────┘                │
                                   │ 1                        │ 1
                                   │ N                        │ N
                          ┌────────▼─────────┐       ┌────────▼─────────┐
                          │ RepaymentSchedule│       │ RepaymentSchedule│
                          │──────────────────│       │──────────────────│
                          │ id (PK)          │       │ id (PK)          │
                          │ loan_id (FK)     │       │ overdraft_id (FK)│
                          │ due_date         │       │ due_date         │
                          │ amount           │       │ amount           │
                          │ status           │       │ status           │
                          └────────┬─────────┘       └────────┬─────────┘
                                   │ 1                        │ 1
                                   │ N                        │ N
                          ┌────────▼─────────┐       ┌────────▼─────────┐
                          │     Payment      │       │     Payment      │
                          │──────────────────│       │──────────────────│
                          │ id (PK)          │       │ id (PK)          │
                          │ schedule_id (FK) │       │ schedule_id (FK) │
                          │ amount           │       │ amount           │
                          │ date             │       │ date             │
                          │ status           │       │ status           │
                          │ idempotency_key  │       │ idempotency_key  │
                          └──────────────────┘       └──────────────────┘

┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│ LimitIncrease    │       │   AuditLog       │       │  Notification    │
│ Proposal         │       │──────────────────│       │──────────────────│
│──────────────────│       │ id (PK)          │       │ id (PK)          │
│ id (PK)          │       │ customer_id (FK) │       │ customer_id (FK) │
│ customer_id (FK) │       │ action           │       │ type             │
│ proposed_limit   │       │ resource         │       │ status           │
│ status           │       │ timestamp        │       │ sent_at          │
│ created_at       │       │ ip_address       │       │ channel          │
│ accepted_at      │       │ user_agent       │       │ content          │
│ rejected_at      │       │ result           │       └──────────────────┘
└──────────────────┘       └──────────────────┘
```

## 4. Nguyên Tắc Thiết Kế Dữ Liệu

| Nguyên tắc | Mô tả | Implementation |
|-----------|------|-----------------|
| **Database per Service** | Mỗi service sở hữu database riêng | 6 database riêng biệt |
| **ACID Compliance** | Đảm bảo toàn vẹn giao dịch tài chính | PostgreSQL transactions |
| **Normalization (3NF)** | Tránh redundancy dữ liệu | Thiết kế chuẩn hóa |
| **Indexing** | Tối ưu hiệu suất truy vấn | Index trên cột truy vấn thường xuyên |
| **Idempotency** | Đảm bảo xử lý thanh toán một lần | Idempotency key |
| **Audit Trail** | Ghi log mọi giao dịch | AuditLog table |
| **Encryption at Rest** | Mã hóa dữ liệu nhạy cảm | AES-256 |

## 5. PostgreSQL Configuration

### 5.1 Database Configuration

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
min_wal_size = 1GB
max_wal_size = 4GB
max_worker_processes = 8
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4
```

### 5.2 Connection Pooling

```
Application → PgBouncer (Connection Pool) → PostgreSQL

Pool Configuration:
  ├─ pool_mode = transaction
  ├─ max_client_conn = 1000
  ├─ default_pool_size = 50
  ├─ min_pool_size = 10
  └─ reserve_pool_size = 5
```

### 5.3 Read Replicas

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

## 6. Redis Cache Configuration

### 6.1 Redis Cluster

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

### 6.2 Cache Keys & TTL

| Cache Key | Nội dung | TTL | Invalidation |
|-----------|---------|-----|-------------|
| `customer:{id}:score` | Điểm tín dụng | 1 ngày | Khi score mới |
| `customer:{id}:blacklist` | Trạng thái danh sách đen | 1 giờ | Khi cập nhật danh sách |
| `customer:{id}:whitelist` | Trạng thái danh sách trắng | 1 giờ | Khi cập nhật danh sách |
| `loan:{id}` | Thông tin khoản vay | 5 phút | Khi cập nhật |
| `pricing:tier:{score}` | Bảng giá theo điểm | 1 ngày | Khi cập nhật bảng giá |
| `application:{id}` | Thông tin hồ sơ | 5 phút | Khi cập nhật |
| `rate:limit:{ip}` | Rate limiting | 1 phút | Tự động |

### 6.3 Cache Invalidation Strategy

```
1. TTL-based: Tự động hết hạn sau thời gian TTL
2. Event-based: Invalidate khi có sự kiện cập nhật
   - Credit score mới → Xóa cache score cũ
   - Cập nhật danh sách → Xóa cache danh sách
   - Thanh toán → Xóa cache khoản vay
3. Manual: Xóa cache sau thao tác quản trị
```

## 7. Kafka Configuration

### 7.1 Kafka Cluster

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

### 7.2 Topics

| Topic | Partitions | Retention | Mục đích |
|-------|-----------|-----------|----------|
| `application-events` | 6 | 7 days | Sự kiện đăng ký |
| `credit-score-events` | 6 | 7 days | Sự kiện chấm điểm |
| `approval-events` | 6 | 7 days | Sự kiện phê duyệt |
| `payment-events` | 6 | 7 days | Sự kiện thanh toán |
| `notification-events` | 6 | 7 days | Sự kiện thông báo |
| `audit-events` | 6 | 30 days | Audit trail |

### 7.3 Consumer Groups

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

## 8. Quy Tắc Nghiệp Vụ Dữ Liệu (Business Rules)

### 8.1 Quy Tắc Hạn Mức

```
Hạn mức tín chấp = MIN(Score-based limit, Income-based limit, 100,000,000 VND)
Hạn mức thấu chi = MIN(Score-based limit, Income-based limit, 100,000,000 VND)

Trong đó:
- Score-based limit: Tra cứu từ pricing_tiers theo điểm tín dụng
- Income-based limit: Dựa trên lương hàng tháng × hệ số (ví dụ: 10× lương)
- DTI check: Tổng nợ / Thu nhập hàng tháng ≤ Ngưỡng (ví dụ: 40%)
  - Vượt ngưỡng → Từ chối hoặc hạ hạn mức
```

### 8.2 Quy Tắc Lãi Suất

```
Lãi suất = Tra cứu từ pricing_tiers theo điểm tín dụng
- Điểm càng cao → Lãi suất càng thấp
- Điểm càng thấp → Lãi suất càng cao
- Lãi suất cố định tại thời điểm phê duyệt
- Điểm thay đổi khi xem xét lại → Lãi suất mới cho lần vay mới
```

### 8.3 Quy Tắc Tính Lãi

```
Tín chấp (Lãi trên dư nợ):
  Lãi kỳ = Dư nợ gốc × Lãi suất tháng × Số ngày trong kỳ / 30

Thấu chi (Lãi trên số tiền sử dụng):
  Lãi kỳ = Số dư âm bình quân × Lãi suất tháng × Số ngày / 30
```

### 8.4 Quy Tắc Phê Duyệt

```
Giai đoạn 1 - Đánh giá theo quy tắc:
  - Quy tắc không thông qua → Tự động từ chối
  - Quy tắc thông qua → Chuyển sang giai đoạn 2

Giai đoạn 2 - Phê duyệt theo phân quyền:
  - Định tuyến đến người phê duyệt có thẩm quyền
  - Người phê duyệt thiếu phân quyền → Không thể phê duyệt
  - Kiểm soát kép cho hạn mức cao (≥ 50M VND)
  - Không có người phê duyệt → Leo thang
```

### 8.5 Quy Tắc Danh Sách Trắng & Đen

```
Kiểm tra danh sách (cổng chặn đầu luồng):
  - Trùng danh sách đen → Từ chối (bất kể điểm tín dụng)
  - Trùng danh sách trắng → Ưu tiên xử lý (không bỏ qua chấm điểm)
  - Không trùng → Xử lý bình thường
```

### 8.6 Quy Tắc Nâng Hạn Mức

```
Điều kiện tạo đề xuất:
  - Lịch sử thanh toán đúng hạn ổn định (≥ 6 tháng)
  - Không có khoản trễ hạn nào
  - Đề xuất là lời mời (không tự động nâng hạn mức)
  - Khách hàng chấp nhận → Áp dụng hạn mức mới
  - Khách hàng từ chối → Không áp dụng
```

## 9. Ước Tính Dung Lượng Lưu Trữ

### 9.1 Dữ Liệu Dự Kiến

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

### 9.2 Dung Lượng Theo Service

| Database | Dung lượng | Backup (30 ngày) | Total |
|----------|-----------|------------------|-------|
| app_db | 1.5 GB | 45 GB | 46.5 GB |
| credit_db | 500 MB | 15 GB | 15.5 GB |
| approval_db | 500 MB | 15 GB | 15.5 GB |
| list_db | 100 MB | 3 GB | 3.1 GB |
| loan_db | 2 GB | 60 GB | 62 GB |
| notification_db | 500 MB | 15 GB | 15.5 GB |
| **Total** | **5.1 GB** | **153 GB** | **158.1 GB** |

### 9.3 Dung Lượng Cache & MQ

| Component | Dung lượng | Ghi chú |
|-----------|-----------|---------|
| Redis | 4 GB | maxmemory |
| Kafka | 50 GB | 7 days retention |
| Elasticsearch | 100 GB | Logs & metrics |
| **Total** | **154 GB** | |

### 9.4 Tổng Dung Lượng

```
Database:      ~160 GB (với backup)
Cache + MQ:    ~154 GB
Object Storage: ~200 GB (backups, logs, audit)
─────────────────────────────
Total:         ~514 GB

→ Khuyến nghị: 1 TB storage cho năm đầu
```

## 10. Data Retention & Archival

### 10.1 Retention Policy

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

### 10.2 Archival Process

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

## 11. Data Security

### 11.1 Encryption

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

### 11.2 PII Data Protection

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

## 12. Backup & Restore

### 12.1 Backup Schedule

| Loại Backup | Frequency | Thời điểm | Retention |
|------------|-----------|----------|-----------|
| Full backup | Hàng ngày | 1 AM UTC | 30 ngày |
| WAL archiving | Liên tục | Real-time | 7 ngày |
| Replication | Real-time | Continuous | - |
| Test restore | Hàng tuần | Chủ nhật | - |

### 12.2 Restore Procedure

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

## 13. Storage Monitoring

### 13.1 Metrics Cần Theo Dõi

| Metric | Threshold | Action |
|--------|-----------|--------|
| Disk usage | > 80% | 🟡 Alert |
| Disk usage | > 90% | 🔴 Page on-call |
| DB connections | > 80% pool | 🟡 Alert |
| Replication lag | > 5s | 🟡 Alert |
| Cache hit rate | < 80% | 🟡 Review |
| Kafka lag | > 1000 messages | 🟡 Alert |
| Backup success | 100% | 🔴 Fail → Alert |

### 13.2 Storage Alerts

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
