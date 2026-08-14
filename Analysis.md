# Tài Liệu Phân Tích Yêu Cầu - Hệ Thống Micro Lending

## 1. Tóm Tắt Phân Tích

Hệ thống Micro Lending là một ứng dụng mobile cung cấp dịch vụ thấu chi cho nhân viên lương tháng (Overdraft). Dự án có độ phức tạp **trung bình-cao** do đòi hỏi tích hợp:
- Credit Scoring tự động near real-time từ bank system
- Lãi suất tùy chỉnh theo score cá nhân (tiered pricing)
- Quản lý white list/black list phòng chống gian lận
- Hệ thống rules-based approval (tự động phê duyệt)
- Phân quyền phê duyệt theo tầng bậc
- Thanh toán trực tuyến và quản lý lịch trả nợ

---

## 2. Phân Tích Các Yêu Cầu Chức Năng

### 2.1 Quản Lý Tài Khoản (Priority: CRITICAL)

| Yêu cầu | Độ phức tạp | Rủi ro | Ghi chú |
|---------|-----------|--------|---------|
| Đăng ký/Đăng nhập | Thấp | Thấp | Sử dụng OAuth2, JWT |
| KYC (KYC định danh) | **Cao** | **Cao** | Cần tích hợp dịch vụ bên thứ 3 (nhận diện khuôn mặt, xác thực CMND) |
| Quản lý tài khoản ngân hàng | Trung bình | Trung bình | PCI DSS compliance bắt buộc |

**Phân tích sâu:**
- KYC là bước quan trọng nhất, quyết định khả năng cho vay
- Cần partner với dịch vụ nhận diện khuôn mặt (Face recognition API)
- Lưu trữ CMND/CCCD tuân thủ luật bảo vệ dữ liệu cá nhân

### 2.2 Sản Phẩm Thấu Chi (Overdraft) - Priority: CRITICAL

| Yêu cầu | Độ phức tạp | Thách thức | Giải pháp |
|---------|-----------|----------|----------|
| **Credit Scoring near real-time** | **Cao** | Tích hợp bank API, latency < 5 phút | Webhook từ bank, caching score |
| **Tiered Pricing (Lãi suất theo score)** | Trung bình | Tính lãi compound hàng ngày chính xác | Tính lãi = Daily balance × Rate/30 |
| **Xác định hạn mức (Max 100M)** | Trung bình | Kết hợp score + lương, DTI check | Rule engine: Min(Score-limit, Income-limit, 100M) |
| **White/Black list check** | Thấp | Kiểm tra realtime, caching list | In-memory cache, invalidate hourly |
| **Rule-based Auto Approval** | Trung bình | Quy tắc phức tạp, edge cases | Rule engine (Drools / Python rules lib) |
| **Phân quyền phê duyệt** | Thấp | Role hierarchy, audit trail | RBAC, auto-log all decisions |

**Phân tích sâu:**
- **Credit Scoring Integration:**
  - Kết nối API bank → Lấy score mỗi login / hàng ngày
  - Caching 5 phút để tránh gọi API liên tục
  - Fallback: dùng score cũ nếu bank API down

- **Tiered Lãi Suất (Customized by Score):**
  - Score 800+: 1.5%/tháng
  - Score 700-799: 2.0%/tháng
  - Score 600-699: 2.5%/tháng
  - Score < 600: Từ chối hoặc manual review

- **Hạn mức = Min(Score-based, Income-based, Cap 100M)**
  - Score-based: Tiered rules → Max 50-100M
  - Income-based: 50% lương trung bình (6 tháng)
  - DTI Check: Hạn mức ≤ 50% lương

- **White/Black List:**
  - White: Tự động phê duyệt nếu thỏa score
  - Black: Tự động từ chối, khóa thấu chi
  - Update: Hàng ngày batch, realtime trigger

---

### 2.3 Quy Trình Vay (Priority: CRITICAL)

```
[Nộp đơn] → [Kiểm tra điều kiện] → [Phê duyệt/Từ chối] → [Ký hợp đồng] → [Giải ngân]
```

**Phân tích:**
- **Kiểm tra tự động (Auto-approval):**
  - Score > X & No bad history → Phê duyệt tự động
  - Thời gian: < 5 phút
  - Giảm workload manual

- **Phê duyệt thủ công (Manual review):**
  - Cần dashboard riêng cho team xét duyệt
  - Quy trình MOU (Manager Overwrite)
  - Audit trail bắt buộc

- **Ký hợp đồng điện tử:**
  - Sử dụng e-signature (VietSign hoặc tương tự)
  - Lưu trữ hợp đồng PDF
  - Thời hạn bảo lưu: 7 năm (theo luật)

---

### 2.4 Quản Lý Khoản Vay (Priority: HIGH)

**Chức năng cần:**
- Danh sách khoản vay + filter (đang vay, quá hạn, đã thanh toán)
- Xem chi tiết: lãi suất, thời hạn, tổng phải trả
- **Lịch thanh toán:** Tính toán tự động từ hợp đồng

**Thách thức:**
- Tính toán lãi chính xác (Fixed vs. Floating)
- Xử lý thanh toán sớm (tính lãi đến ngày thanh toán)
- Quản lý khoản vay quá hạn (late fees, interest penalties)

**Giải pháp:**
- Database: Lưu schedule cụ thể từ ngày vay
- Tính lãi: `Lãi = Số tiền × Lãi suất × Số ngày / 365`
- Thanh toán sớm: Tính lãi tỷ lệ, không phạt

---

### 2.5 Thông Báo & Nhắc Nhở (Priority: MEDIUM)

| Loại thông báo | Channel | Timing | Ưu tiên |
|---------------|---------|--------|---------|
| Phê duyệt khoản vay | Push + SMS | Realtime | HIGH |
| Nhắc nhở đến hạn | SMS | 3 ngày trước | HIGH |
| Quá hạn + phí | Push + SMS | Hàng ngày | HIGH |
| Thông tin lãi suất | Push | Theo tháng | MEDIUM |

**Triển khai:**
- Sử dụng message queue (RabbitMQ/Kafka)
- Job scheduler (Cron/APScheduler) gửi SMS hàng đêm
- Push notification: Firebase Cloud Messaging (FCM)

---

### 2.6 Hỗ Trợ Khách Hàng (Priority: MEDIUM)

**Yêu cầu:**
- Live chat / Ticketing system
- FAQ tích hợp trong app
- Hotline (integration với call center)

**Giải pháp:**
- Sử dụng third-party (Zendesk, Freshdesk)
- Hoặc xây dựng custom với socket.io

---

## 3. Phân Tích Yêu Cầu Phi Chức Năng

### 3.1 Bảo Mật (Priority: CRITICAL) ⚠️

| Yêu cầu | Mức độ nguy hiểm | Giải pháp | Chi phí |
|---------|-----------------|----------|---------|
| Mã hóa dữ liệu (AES-256) | Cao | Library: cryptography (Python), bcrypt | Thấp |
| HTTPS/TLS 1.2+ | Cao | SSL certificate, reverse proxy (Nginx) | Thấp |
| 2FA | Cao | OTP via SMS/Email/Authenticator | Thấp |
| PCI DSS | **Cao** | Sử dụng payment gateway (Stripe, Paypal) | **Trung bình** |
| Ngăn chặn tấn công | Cao | Rate limiting, WAF, CORS | Thấp |
| Audit log | Cao | Database log table, ELK stack | Trung bình |

**Rủi ro chính:**
1. **SQL Injection:** Sử dụng ORM (SQLAlchemy, Django ORM)
2. **Unauthorized access:** JWT + role-based access control (RBAC)
3. **Data breach:** End-to-end encryption cho dữ liệu nhạy cảm
4. **Payment fraud:** PCI DSS compliance, tokenization

**Khuyến nghị:**
```
- Không lưu trữ số thẻ/CVV trực tiếp
- Sử dụng payment tokenization
- Regular security audit & penetration testing
- GDPR + PDPA compliance
```

### 3.2 Hiệu Suất (Priority: HIGH)

| Chỉ số | Target | Công nghệ |
|------|--------|-----------|
| Response time API | < 2s | Caching (Redis), Database indexing |
| Load time frontend | < 3s | Minify, Lazy loading, CDN |
| Throughput | 1000 loans/hour | Async processing, Job queue |

**Phân tích:**
- **1000 đơn vay/giờ** = ~0.28 requests/second → Acceptable
- Cần caching cho credit score, hạn mức
- Database indexing trên: `user_id`, `status`, `created_at`

### 3.3 Tính Khả Dụng (Priority: HIGH)

| Yêu cầu | Giải pháp | Chi phí |
|---------|----------|---------|
| Uptime 99.5% | Load balancer + Auto-scaling | Trung bình |
| Backup hàng ngày | Automated DB backup, replication | Thấp |
| Disaster recovery | Multi-region deployment | **Cao** |

**RTO/RPO:**
- **RTO (Recovery Time Objective):** < 1 giờ
- **RPO (Recovery Point Objective):** < 15 phút

---

## 4. Phân Tích Rủi ro

### 4.1 Rủi ro Cao

| Rủi ro | Tác động | Khả năng | Giảm thiểu |
|--------|---------|---------|-----------|
| **Fraud - Người dùng giả mạo** | Mất tiền | Cao | KYC mạnh, biometric, liveness check |
| **Data breach - Rò rỉ CMND/tài chính** | Legal liability | Trung bình | Encryption, audit log, GDPR compliance |
| **System outage - Không thể vay** | Mất doanh thu | Thấp | Redundancy, monitoring, alert system |
| **Credit model sai - Bad debt tăng** | Mất tiền | Trung bình | Validation, backtesting, human review |

### 4.2 Rủi ro Trung Bình

- Lãi suất tính sai
- Khách hàng không thanh toán (credit risk)
- Third-party API fail (payment gateway)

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
| **Backend - Auth + KYC** | Cao | 40 | 4 tuần |
| **Backend - Loan Engine** | Cao | 50 | 5 tuần |
| **Backend - Payment Integration** | Cao | 40 | 4 tuần |
| **Frontend - UI/UX** | Trung bình | 30 | 3 tuần |
| **Admin Dashboard** | Trung bình | 25 | 2.5 tuần |
| **Testing + QA** | Trung bình | 35 | 3.5 tuần |
| **DevOps + Deployment** | Trung bình | 20 | 2 tuần |

**Total: ~240 story points → ~6 tháng (4 người)**

### 5.2 Công nghệ Đề Xuất

**Backend:**
```
- Framework: Django/FastAPI (Python) hoặc Node.js/Express
- Database: PostgreSQL (ACID compliance)
- Cache: Redis
- Message Queue: RabbitMQ/Kafka
- Payment: Stripe/PayPal API
- KYC: Third-party (VietID, iFlix, ...)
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
1. Đăng ký/Đăng nhập
2. KYC cơ bản
3. Tính tín chấp & vay
4. Lịch thanh toán
5. Thanh toán
6. Thông báo cơ bản

### SHOULD HAVE (Nên có)
1. Thấu chi
2. Phê duyệt tự động advanced
3. Support chat
4. Admin dashboard

### COULD HAVE (Tùy chọn)
1. Advanced credit scoring (ML)
2. Referral program
3. Multi-language
4. Offline mode

### WON'T HAVE (Loại trừ)
1. Crypto integration
2. International expansion (giai đoạn 1)

---

## 7. Phân Tích Dữ Liệu

### 7.1 Lượng Dữ Liệu Dự Kiến

Giả sử: 100,000 users, 10 khoản vay/user/năm

| Table | Rows | Disk |
|-------|------|------|
| users | 100K | 50 MB |
| loans | 1M | 200 MB |
| transactions | 5M | 500 MB |
| schedules | 10M | 1 GB |
| audit_logs | 50M | 5 GB |
| **Total** | **~70M** | **~7 GB** |

→ Storage: 100 GB (với backup) là đủ cho năm đầu

### 7.2 Schema Chính

```sql
-- Simplified ERD
Users (id, phone, email, kyc_status, credit_score)
  ↓
Accounts (id, user_id, balance, credit_limit)
  ↓
Loans (id, account_id, type, amount, rate, start_date, end_date)
  ↓
Schedules (id, loan_id, due_date, amount)
  ↓
Transactions (id, schedule_id, amount, date, type)
```

---

## 8. Các Vấn Đề Cần Làm Rõ

| Vấn đề | Câu hỏi | Ảnh hưởng |
|--------|--------|---------|
| **Lãi suất** | Fixed hay floating? Tính hàng ngày hay hàng tháng? | High |
| **Late payment** | Phí quá hạn bao nhiêu? Bao lâu thì ghi nợ? | High |
| **Credit limit** | Cách tính hạn mức lần đầu? Tăng như thế nào? | High |
| **KYC** | Yêu cầu ngoài CMND/khuôn mặt? (Thẻ ngân hàng, hóa đơn?) | Medium |
| **Geography** | Chỉ TP.HCM/Hà Nội? Toàn Việt Nam? | Medium |
| **Compliance** | Cần giấy phép từ SBV? Tuân thủ Circular nào? | High |

---

## 9. Khuyến Nghị

### Giai đoạn 1 (MVP - 3 tháng)
- [ ] Auth + KYC
- [ ] Tín chấp đơn giản (fixed rate)
- [ ] Thanh toán cơ bản
- [ ] Push notification

### Giai đoạn 2 (Enhancement - 2 tháng)
- [ ] Thấu chi
- [ ] Admin dashboard
- [ ] Advanced analytics
- [ ] Support system

### Giai đoạn 3 (Scale - 1 tháng)
- [ ] Performance optimization
- [ ] Security audit + penetration test
- [ ] Compliance review
- [ ] Load testing

---

## 10. Kết Luận

Hệ thống Micro Lending là dự án **phức tạp, rủi ro cao** nhưng **tỉnh lợi**. Thành công phụ thuộc vào:

1. ✅ **Bảo mật** - Tuân thủ PCI DSS, GDPR, pháp luật
2. ✅ **Credit Model** - Chính xác, có backtesting
3. ✅ **KYC** - Anti-fraud mạnh
4. ✅ **Monitoring** - Real-time alerts & logging
5. ✅ **Team** - Gồm finance, tech, compliance experts

**Deadline thực tế:** 6-9 tháng cho production-ready system

---

## Phụ lục: Checklist Pre-Development

- [ ] Xác định pháp luật (SBV, NHNN yêu cầu)
- [ ] Tuyển người chuyên môn (Credit scoring, Payment, Security)
- [ ] Lựa chọn vendor KYC/Payment
- [ ] Thiết kế chi tiết API specification
- [ ] Setup CI/CD pipeline
- [ ] Tạo test plan
- [ ] Review với legal team
