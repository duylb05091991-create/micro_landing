# Tài Liệu Phân Tích Yêu Cầu - Hệ Thống Micro Lending

## 1. Tóm Tắt Phân Tích

Hệ thống Micro Lending là một nền tảng cho vay cung cấp hai sản phẩm cho khách hàng cá nhân **đang đi làm hưởng lương** và **là khách hàng hiện hữu của ngân hàng**: **Tín chấp (Unsecured Loan)** và **Thấu chi (Overdraft)**. Dự án có độ phức tạp **trung bình-cao** do đòi hỏi tích hợp:

- Tích hợp điểm tín dụng từ các hệ thống **Credit Scoring** và **CIC** trên luồng đăng ký
- Lãi suất cá nhân hóa theo điểm tín dụng (tiered pricing)
- Quản lý danh sách trắng & danh sách đen phòng chống gian lận
- Hệ thống phê duyệt hai giai đoạn: theo quy tắc rồi theo phân quyền
- Quản lý khoản vay có trạng thái: lịch trả nợ, nhắc nợ, xử lý trả nợ
- Đề xuất nâng hạn mức tự động dựa trên lịch sử thanh toán

---

## 2. Phân Tích Các Yêu Cầu Chức Năng

### 2.1 Sản Phẩm Tín Chấp (Unsecured Loan) - Priority: CRITICAL

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Đăng ký khoản vay tín chấp** | Thấp | Xác thực khách hàng hiện hữu & hưởng lương | Kiểm tra với ngân hàng lõi |
| **Tích hợp điểm tín dụng** | **Cao** | Tích hợp Credit Scoring & CIC, latency | Gọi đồng bộ trên luồng đăng ký |
| **Tính hạn mức (Max 100M)** | Trung bình | Kết hợp score + lương, DTI check | Rule engine: Min(Score-limit, Income-limit, 100M) |
| **Tính thời hạn (Max 7 năm)** | Thấp | Cấu hình theo sản phẩm | Cấu hình cố định |
| **Lãi suất cá nhân hóa** | Trung bình | Ánh xạ score → rate | Tiered pricing theo score |
| **Giải ngân một lần** | Trung bình | Hạch toán chính xác | Tích hợp ngân hàng lõi |
| **Tính lãi trên dư nợ** | Trung bình | Tính lãi chính xác | Lãi = Dư nợ × Rate × Số ngày / 365 |
| **Trả nợ theo kỳ hạn** | Trung bình | Lịch trả nợ, xử lý thanh toán | Quản lý khoản vay có trạng thái |

**Phân tích sâu:**
- **Vòng đời cố định:** Khoản vay tín chấp có vòng đời theo kỳ hạn cố định với lịch trả nợ định kỳ.
- **Tích hợp điểm tín dụng** phải diễn ra **trước** bước phê duyệt hạn mức.
- **Hạn mức = Min(Score-based, Income-based, Cap 100M)**
- **DTI Check:** Hạn mức ≤ X% thu nhập; vượt ngưỡng → từ chối hoặc hạ hạn mức.

### 2.2 Sản Phẩm Thấu Chi (Overdraft) - Priority: CRITICAL

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Đăng ký hạn mức thấu chi** | Thấp | Xác thực khách hàng hiện hữu & hưởng lương | Kiểm tra với ngân hàng lõi |
| **Tích hợp điểm tín dụng** | **Cao** | Tích hợp Credit Scoring & CIC | Gọi đồng bộ trên luồng đăng ký |
| **Tính hạn mức (Max 100M)** | Trung bình | Kết hợp score + lương, DTI check | Rule engine: Min(Score-limit, Income-limit, 100M) |
| **Lãi suất cá nhân hóa** | Trung bình | Ánh xạ score → rate | Tiered pricing theo score |
| **Kích hoạt hạn mức** | Thấp | Gắn với tài khoản lương | Tích hợp ngân hàng lõi |
| **Số dư âm tối đa bằng hạn mức** | Trung bình | Kiểm soát số dư | Ngân hàng lõi kiểm soát |
| **Tính lãi trên số tiền sử dụng** | Trung bình | Chỉ tính trên số dư âm thực tế | Lãi = Số dư âm × Rate × Số ngày / 365 |
| **Trả nợ theo lịch** | Trung bình | Xử lý thanh toán | Quản lý khoản vay có trạng thái |

**Phân tích sâu:**
- **Vòng đời linh hoạt:** Hạn mức thấu chi là sản phẩm **xoay vòng**, khác với khoản vay tín chấp có kỳ hạn cố định.
- **Lãi chỉ tính trên số tiền thực tế sử dụng** (số dư âm), không phải toàn bộ hạn mức.
- **Tích hợp điểm tín dụng** phải diễn ra **trước** bước phê duyệt hạn mức.

### 2.3 Tích Hợp Điểm Tín Dụng (Credit Scoring & CIC) - Priority: CRITICAL

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Lấy dữ liệu lương & lịch sử tín dụng** | Trung bình | Tích hợp ngân hàng lõi | API ngân hàng lõi |
| **Tích hợp điểm từ Credit Scoring & CIC** | **Cao** | Nhiều nguồn, latency | Gọi đồng bộ, xử lý lỗi |
| **Ánh xạ điểm → hạn mức & lãi suất** | Trung bình | Quy tắc phức tạp | Rule engine |
| **Kiểm tra DTI** | Trung bình | Tính toán chính xác | Rule engine |
| **Chuyển kết quả sang phê duyệt** | Thấp | Truyền dữ liệu | API/event |

**Phân tích sâu:**
- **Dịch vụ dùng chung:** Tích hợp điểm tín dụng là một dịch vụ dùng chung nằm trên luồng đăng ký cho **cả hai sản phẩm**.
- **Đồng bộ:** Cuộc gọi tích hợp điểm tín dụng là **đồng bộ** trên luồng đăng ký, trước bước phê duyệt.
- **Đóng cửa an toàn:** Hệ thống Credit Scoring/CIC ngừng hoạt động → **không thể tiếp tục hồ sơ** (fail-closed).
- **Không đủ dữ liệu** → điểm thấp hơn.

### 2.4 Lãi Suất Cá Nhân Hóa - Priority: HIGH

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Tính lãi suất từ điểm tín dụng** | Trung bình | Ánh xạ score → rate | Tiered pricing |
| **Hiển thị lãi suất cho khách hàng** | Thấp | Trước khi đồng ý | UI |
| **Áp dụng lãi suất trên khoản vay** | Thấp | Cố định tại phê duyệt | Lưu trữ trên khoản vay |

**Phân tích sâu:**
- **Định giá được suy ra từ chấm điểm**, không phải một đầu vào riêng.
- **Điểm càng cao → lãi suất càng thấp; điểm càng thấp → lãi suất càng cao.**
- **Lãi suất cố định tại thời điểm phê duyệt**, không phải theo từng lần sử dụng.
- **Điểm số thay đổi khi xem xét lại** → lãi suất có thể thay đổi cho các lần vay mới.

### 2.5 Quản Lý Danh Sách Trắng & Danh Sách Đen - Priority: CRITICAL

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Thêm/sửa/xóa danh sách** | Thấp | Phân quyền | RBAC |
| **Kiểm tra danh sách khi đăng ký** | Thấp | Cổng chặn đầu luồng | Tra cứu trước chấm điểm |
| **Từ chối danh sách đen** | Thấp | Luôn từ chối | Cổng chặn |
| **Ưu tiên danh sách trắng** | Thấp | Không bỏ qua chấm điểm | Ưu tiên xử lý |

**Phân tích sâu:**
- **Cổng chặn (gate):** Kiểm tra danh sách là một cổng chặn ở **đầu luồng đăng ký**, **trước** bước chấm điểm tín dụng.
- **Danh sách đen luôn từ chối**, bất kể điểm tín dụng.
- **Danh sách trắng không bỏ qua bước chấm điểm tín dụng**, chỉ được ưu tiên xử lý.
- **Chỉ nhân viên có thẩm quyền** mới được quản lý danh sách.

### 2.6 Quản Lý Khoản Vay (Lịch Trả Nợ, Nhắc Nợ, Xử Lý Trả Nợ) - Priority: HIGH

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Tạo lịch trả nợ** | Trung bình | Tính toán chính xác | Sau kích hoạt |
| **Gửi nhắc nợ** | Trung bình | Trước ngày đến hạn | Dịch vụ thông báo |
| **Nhắc nợ tăng cường** | Trung bình | Khi trễ hạn | Dịch vụ thông báo |
| **Xử lý & hạch toán thanh toán** | **Cao** | Idempotency, chính xác | Ngân hàng lõi |
| **Cập nhật lịch & lịch sử** | Trung bình | Trạng thái | Quản lý khoản vay |

**Phân tích sâu:**
- **Dịch vụ có trạng thái:** Quản lý khoản vay là một dịch vụ có trạng thái dùng chung với các khả năng con là lịch trả nợ, nhắc nợ và xử lý trả nợ.
- **Idempotency:** Xử lý thanh toán thất bại → thử lại có tính chất **đảm bảo chỉ xử lý một lần**.
- **Trả nợ trước hạn không phạt** (theo yêu cầu).
- **Trễ hạn → nhắc nợ tăng cường.**

### 2.7 Hệ Thống Phê Duyệt (Theo Quy Tắc & Theo Phân Quyền) - Priority: CRITICAL

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Đánh giá theo quy tắc** | Trung bình | Quy tắc phức tạp | Rule engine |
| **Tự động từ chối khi quy tắc không thông qua** | Thấp | Xử lý đúng | Rule engine |
| **Định tuyến phê duyệt** | Trung bình | Phân quyền | RBAC |
| **Kiểm tra phân quyền** | Thấp | Người phê duyệt thiếu quyền | RBAC |
| **Phê duyệt/từ chối** | Thấp | Ghi nhận kết quả | Audit log |
| **Kiểm soát kép cho hạn mức cao** | Trung bình | Quy trình | Workflow |

**Phân tích sâu:**
- **Quy trình hai giai đoạn:** Quy tắc tự động rồi đến phê duyệt thủ công kèm kiểm tra phân quyền.
- **Quy tắc không thông qua → tự động từ chối.**
- **Quy tắc thông qua → cần phê duyệt thủ công.**
- **Người phê duyệt thiếu phân quyền → không thể phê duyệt.**
- **Không có người phê duyệt có phân quyền → kẹt (cần leo thang).**
- **Kiểm soát kép cho hạn mức cao.**

### 2.8 Đề Xuất Nâng Hạn Mức Tự Động - Priority: MEDIUM

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Phân tích lịch sử thanh toán** | Trung bình | Đọc lịch sử | Truy vấn |
| **Tạo đề xuất** | Trung bình | Chỉ khi thanh toán đúng hạn ổn định | Rule engine |
| **Hiển thị đề xuất** | Thấp | Cho khách hàng | UI |
| **Áp dụng hạn mức mới** | Thấp | Khi khách hàng chấp nhận | Cập nhật |

**Phân tích sâu:**
- **Khả năng đọc/phân tích:** Đây là một **truy vấn trên lịch sử thanh toán**, không phải một dịch vụ mới.
- **Chỉ tạo đề xuất khi có lịch sử thanh toán đúng hạn ổn định.**
- **Trễ hạn → không có đề xuất.**
- **Đề xuất là một lời mời, không tự động**; khách hàng có thể chấp nhận hoặc từ chối.

---

## 3. Phân Tích Yêu Cầu Phi Chức Năng

### 3.1 Bảo Mật (Priority: CRITICAL) ⚠️

| Yêu cầu | Mức độ nguy hiểm | Giải pháp | Chi phí |
|---------|-----------------|----------|---------|
| Mã hóa dữ liệu (AES-256) | Cao | Library: cryptography (Python), bcrypt | Thấp |
| HTTPS/TLS 1.2+ | Cao | SSL certificate, reverse proxy (Nginx) | Thấp |
| RBAC cho người phê duyệt | **Cao** | Role-based access control | Thấp |
| Audit log | Cao | Database log table, ELK stack | Trung bình |
| Ngăn chặn tấn công | Cao | Rate limiting, WAF, CORS | Thấp |

**Rủi ro chính:**
1. **SQL Injection:** Sử dụng ORM (SQLAlchemy, Django ORM)
2. **Unauthorized access:** JWT + role-based access control (RBAC)
3. **Data breach:** End-to-end encryption cho dữ liệu nhạy cảm
4. **Phê duyệt trái phép:** Kiểm tra phân quyền nghiêm ngặt

**Khuyến nghị:**
```
- Chỉ nhân viên có thẩm quyền mới được quản lý danh sách trắng & đen
- Audit log tất cả hành động phê duyệt
- Regular security audit & penetration testing
- Bảo vệ dữ liệu cá nhân theo pháp luật Việt Nam
```

### 3.2 Hiệu Suất (Priority: HIGH)

| Chỉ số | Target | Công nghệ |
|------|--------|-----------|
| Response time API | < 2s | Caching (Redis), Database indexing |
| Tích hợp điểm tín dụng | Đồng bộ, chấp nhận được | Gọi API, xử lý lỗi |
| Throughput | 1000 đơn vay/giờ | Async processing, Job queue |

**Phân tích:**
- **1000 đơn vay/giờ** = ~0.28 requests/second → Acceptable
- Cần caching cho credit score, hạn mức
- Database indexing trên: `customer_id`, `status`, `created_at`

### 3.3 Tính Khả Dụng (Priority: HIGH)

| Yêu cầu | Giải pháp | Chi phí |
|---------|----------|---------|
| Uptime 99.5% | Load balancer + Auto-scaling | Trung bình |
| Backup hàng ngày | Automated DB backup, replication | Thấp |
| Disaster recovery | Multi-region deployment | **Cao** |

**RTO/RPO:**
- **RTO (Recovery Time Objective):** < 1 giờ
- **RPO (Recovery Point Objective):** < 15 phút

### 3.4 Độ Tin Cậy & Toàn Vẹn Dữ Liệu (Priority: CRITICAL)

| Yêu cầu | Giải pháp |
|---------|----------|
| Idempotency xử lý thanh toán | Idempotency key, chỉ xử lý một lần |
| Độ chính xác tính toán | ≤ ±0.01 VND |
| Fail-closed khi Credit Scoring/CIC down | Không thể tiếp tục hồ sơ |

---

## 4. Phân Tích Rủi Ro

### 4.1 Rủi ro Cao

| Rủi ro | Tác động | Khả năng | Giảm thiểu |
|--------|---------|---------|-----------|
| **Fraud - Khách hàng gian lận** | Mất tiền | Cao | Danh sách đen, kiểm tra cổng chặn |
| **Data breach - Rò rỉ tài chính** | Legal liability | Trung bình | Encryption, audit log, tuân thủ pháp luật |
| **System outage - Không thể vay** | Mất doanh thu | Thấp | Redundancy, monitoring, alert system |
| **Credit model sai - Bad debt tăng** | Mất tiền | Trung bình | Validation, backtesting, human review |
| **Credit Scoring/CIC down** | Không thể xử lý hồ sơ | Trung bình | Fail-closed, monitoring |

### 4.2 Rủi ro Trung Bình

- Lãi suất tính sai
- Khách hàng không thanh toán (credit risk)
- Người phê duyệt thiếu phân quyền gây kẹt hồ sơ

### 4.3 Giải pháp Chung

```
1. Testing: Unit + Integration + E2E tests
2. Monitoring: Real-time alerts, logging, metrics
3. Documentation: API docs, runbooks, incident procedures
4. Governance: Code review, approval workflows
```

---

## 5. Phân Tích Độ Phức Tạp & Ước Tính Effort

### 5.1 Chia Thành Modules

| Module | Độ phức tạp | Story Points | Timeline |
|--------|-----------|-------------|----------|
| **Backend - Credit Scoring Integration** | Cao | 50 | 5 tuần |
| **Backend - Loan Engine (Tín chấp + Thấu chi)** | Cao | 50 | 5 tuần |
| **Backend - Approval System** | Cao | 40 | 4 tuần |
| **Backend - Loan Management** | Cao | 40 | 4 tuần |
| **Backend - White/Black List** | Trung bình | 20 | 2 tuần |
| **Frontend - UI/UX** | Trung bình | 30 | 3 tuần |
| **Admin Dashboard** | Trung bình | 25 | 2.5 tuần |
| **Testing + QA** | Trung bình | 35 | 3.5 tuần |
| **DevOps + Deployment** | Trung bình | 20 | 2 tuần |

**Total: ~310 story points → ~7 tháng (4 người)**

### 5.2 Công nghệ Đề Xuất

**Backend:**
```
- Framework: Django/FastAPI (Python) hoặc Node.js/Express
- Database: PostgreSQL (ACID compliance)
- Cache: Redis
- Message Queue: RabbitMQ/Kafka
- Rule Engine: Drools / Python rules lib
- Credit Scoring: Tích hợp Credit Scoring & CIC API
```

**Frontend (Mobile):**
```
- Framework: React Native hoặc Native (iOS/Android)
- State management: Redux/MobX
- HTTP Client: Axios/Fetch
```

**DevOps:**
```
- Containerization: Docker
- Orchestration: Kubernetes (nếu scale)
- CI/CD: Jenkins/GitLab CI
- Monitoring: Prometheus + Grafana
```

---

## 6. Prioritize Yêu Cầu (MoSCoW)

### MUST HAVE (Giải pháp tối thiểu - MVP)
1. Tín chấp (Unsecured Loan)
2. Thấu chi (Overdraft)
3. Tích hợp điểm tín dụng (Credit Scoring & CIC)
4. Lãi suất cá nhân hóa
5. Quản lý danh sách trắng & đen
6. Hệ thống phê duyệt (quy tắc + phân quyền)
7. Quản lý khoản vay (lịch trả nợ, nhắc nợ, trả nợ)

### SHOULD HAVE (Nên có)
1. Đề xuất nâng hạn mức tự động
2. Admin dashboard
3. Nhắc nợ tăng cường khi trễ hạn

### COULD HAVE (Tùy chọn)
1. Advanced credit scoring (ML)
2. Analytics nâng cao

### WON'T HAVE (Loại trừ - theo Domain.md)
1. Các sản phẩm vay khác (thế chấp, vay mua xe, thẻ tín dụng)
2. Khách hàng không hưởng lương
3. Khách hàng không phải khách hàng hiện hữu
4. Quản lý tài khoản, đăng ký, đăng nhập, KYC
5. Hợp đồng điện tử
6. Cổng thanh toán bên ngoài
7. Hỗ trợ đa ngôn ngữ

---

## 7. Phân Tích Dữ Liệu

### 7.1 Lượng Dữ Liệu Dự Kiến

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

→ Storage: 100 GB (với backup) là đủ cho năm đầu

### 7.2 Schema Chính

```sql
-- Simplified ERD
Customers (id, name, salary, employment_status, credit_score, blacklist_flag, whitelist_flag)
  ↓
CreditScores (id, customer_id, score, source, calculated_at)
  ↓
Loans (id, customer_id, type, amount, rate, term, start_date, end_date, status)
  ↓
RepaymentSchedules (id, loan_id, due_date, amount, status)
  ↓
Payments (id, schedule_id, amount, date, status)
  ↓
Approvals (id, application_id, rule_result, approver, authority_level, decision, timestamp)
  ↓
LimitIncreaseProposals (id, customer_id, proposed_limit, status, created_at)
```

---

## 8. Các Vấn Đề Cần Làm Rõ

| Vấn đề | Câu hỏi | Ảnh hưởng |
|--------|--------|---------|
| **Lãi suất** | Fixed hay floating? Tính hàng ngày hay hàng tháng? | High |
| **Late payment** | Phí quá hạn bao nhiêu? Bao lâu thì ghi nợ? | High |
| **Credit limit** | Cách tính hạn mức lần đầu? Tăng như thế nào? | High |
| **DTI threshold** | Ngưỡng DTI cho phép là bao nhiêu? | High |
| **Phân quyền phê duyệt** | Các mức phân quyền cụ thể? Kiểm soát kép ở hạn mức nào? | High |
| **Compliance** | Cần giấy phép từ SBV? Tuân thủ Circular nào? | High |

---

## 9. Khuyến Nghị

### Giai đoạn 1 (MVP - 4 tháng)
- [ ] Tín chấp (Unsecured Loan)
- [ ] Thấu chi (Overdraft)
- [ ] Tích hợp điểm tín dụng (Credit Scoring & CIC)
- [ ] Lãi suất cá nhân hóa
- [ ] Quản lý danh sách trắng & đen
- [ ] Hệ thống phê duyệt (quy tắc + phân quyền)
- [ ] Quản lý khoản vay cơ bản

### Giai đoạn 2 (Enhancement - 2 tháng)
- [ ] Đề xuất nâng hạn mức tự động
- [ ] Admin dashboard
- [ ] Nhắc nợ tăng cường
- [ ] Analytics

### Giai đoạn 3 (Scale - 1 tháng)
- [ ] Performance optimization
- [ ] Security audit + penetration test
- [ ] Compliance review
- [ ] Load testing

---

## 10. Kết Luận

Hệ thống Micro Lending là dự án **phức tạp, rủi ro cao** nhưng **tiềm năng**. Thành công phụ thuộc vào:

1. ✅ **Tích hợp điểm tín dụng** - Chính xác, fail-closed
2. ✅ **Hệ thống phê duyệt** - Hai giai đoạn, kiểm tra phân quyền
3. ✅ **Quản lý danh sách trắng & đen** - Cổng chặn phòng chống gian lận
4. ✅ **Quản lý khoản vay** - Có trạng thái, idempotency
5. ✅ **Bảo mật** - Tuân thủ pháp luật, RBAC

**Deadline thực tế:** 7-9 tháng cho production-ready system

---

## Phụ lục: Checklist Pre-Development

- [ ] Xác định pháp luật (SBV, NHNN yêu cầu)
- [ ] Tuyển người chuyên môn (Credit scoring, Payment, Security)
- [ ] Lựa chọn vendor Credit Scoring/CIC
- [ ] Thiết kế chi tiết API specification
- [ ] Setup CI/CD pipeline
- [ ] Tạo test plan
- [ ] Review với legal team