# Yêu Cầu Hệ Thống Micro Lending

## 1. Tổng Quan

Hệ thống Micro Lending là một ứng dụng di động cung cấp dịch vụ cho vay nhanh cho khách hàng cá nhân. Hệ thống hỗ trợ hai hình thức cho vay chính: **Tín chấp** (Unsecured Credit) và **Thấu chi** (Overdraft).

---

## 2. Yêu Cầu Chức Năng (Functional Requirements)

### 2.1 Quản Lý Tài Khoản Người Dùng

- **FR1.1:** Người dùng có thể đăng ký tài khoản với số điện thoại, email, mật khẩu
- **FR1.2:** Người dùng có thể đăng nhập/đăng xuất
- **FR1.3:** Xác minh định danh (KYC) - upload CMND/CCCD, chụp ảnh khuôn mặt
- **FR1.4:** Cập nhật thông tin cá nhân (tên, địa chỉ, nghề nghiệp, thu nhập)
- **FR1.5:** Quản lý thông tin ngân hàng (thêm/sửa/xóa tài khoản ngân hàng)
- **FR1.6:** Đặt lại mật khẩu qua email/SMS

### 2.2 Quản Lý Sản Phẩm Cho Vay

#### 2.2.1 Tín Chấp (Unsecured Credit)
- **FR2.1.1:** Hiển thị hạn mức tín dụng có sẵn dựa trên lịch sử tài chính
- **FR2.1.2:** Cho phép người dùng vay theo lần
- **FR2.1.3:** Xác định lãi suất dựa trên hồ sơ tín dụng
- **FR2.1.4:** Hỗ trợ nhiều kỳ hạn (7 ngày, 30 ngày, 90 ngày, v.v.)

#### 2.2.2 Thấu Chi (Overdraft)
- **FR2.2.1:** Cấp hạn mức thấu chi cho tài khoản
- **FR2.2.2:** Cho phép vay khi số dư âm
- **FR2.2.3:** Tính lãi và phí thấu chi tự động
- **FR2.2.4:** Cảnh báo khi gần đến hạn mức

#### 2.2.3 Tích Hợp Dữ Liệu Bên Ngoài Xác Định Hạn Mức Tín Dụng
- **FR2.3.1:** Tích hợp thông tin điểm tín dụng từ hệ thống Credit Rating có sẵn trong ngân hàng
  - Lấy điểm tín dụng (credit score) từ nguồn dữ liệu ngân hàng
  - Sử dụng điểm tín dụng làm cơ sở xác định hạn mức tín dụng cho người vay
  - Cập nhật điểm tín dụng định kỳ (hàng tháng/hàng quý)
  - Áp dụng rule tương ứng: Score cao → Hạn mức cao, Score thấp → Hạn mức thấp

- **FR2.3.2:** Tích hợp thông tin lịch sử giao dịch từ tài khoản ngân hàng
  - Lấy dữ liệu dòng tiền vào (Income/Thu nhập) từ lịch sử giao dịch
  - Phân tích lịch sử thu nhập trung bình (3 tháng, 6 tháng)
  - Sử dụng dữ liệu thu nhập làm cơ sở xác định hạn mức tín dụng
  - Thực hiện kiểm tra Debt-to-Income Ratio (DTI): Hạn mức vay ≤ X% thu nhập
  - Cảnh báo/từ chối vay nếu DTI vượt ngưỡng cho phép

- **FR2.3.3:** Tính toán hạn mức tín dụng tổng hợp
  - Kết hợp điểm tín dụng + lịch sử thu nhập để tính hạn mức
  - Áp dụng trọng số: Credit Score (40%) + Income Analysis (60%)
  - Hạn mức = Min(Credit Score Limit, Income-based Limit)
  - Hạn mức tối đa được phê duyệt tự động

### 2.3 Quá Trình Vay

- **FR3.1:** Người dùng có thể nộp đơn vay trực tuyến
- **FR3.2:** Hệ thống tự động kiểm tra điều kiện (tuổi, thu nhập, lịch sử tín dụng)
- **FR3.3:** Phê duyệt/từ chối tự động hoặc thủ công
- **FR3.4:** Hiển thị kết quả phê duyệt trong vòng vài phút
- **FR3.5:** Hiển thị chi tiết khoản vay (lãi suất, thời hạn, tổng phải trả, lịch trả)
- **FR3.6:** Ký hợp đồng điện tử

### 2.4 Quản Lý Khoản Vay

- **FR4.1:** Hiển thị danh sách tất cả khoản vay (đang vay, đã thanh toán)
- **FR4.2:** Xem chi tiết từng khoản vay
- **FR4.3:** Xem lịch thanh toán (kỳ hạn, số tiền, ngày đến hạn)
- **FR4.4:** Thanh toán khoản vay (toàn bộ hoặc một phần)
- **FR4.5:** Thanh toán sớm mà không bị phạt
- **FR4.6:** Lịch sử giao dịch

### 2.5 Thông Báo & Nhắc Nhở

- **FR5.1:** Thông báo SMS/Push về ngày đến hạn thanh toán
- **FR5.2:** Cảnh báo khi có khoản vay sắp quá hạn
- **FR5.3:** Thông báo phê duyệt/từ chối khoản vay
- **FR5.4:** Thông báo lãi suất mới hoặc chính sách thay đổi

### 2.6 Hỗ Trợ Khách Hàng

- **FR6.1:** Live chat/Support ticket
- **FR6.2:** FAQ/Help center
- **FR6.3:** Liên hệ qua số điện thoại hotline
- **FR6.4:** Xem lịch sử hỗ trợ

---

## 3. Yêu Cầu Phi Chức Năng (Non-Functional Requirements)

### 3.1 Hiệu Suất

- **NFR1.1:** Thời gian phản hồi API < 2 giây
- **NFR1.2:** Trang đăng nhập tải trong < 3 giây
- **NFR1.3:** Hệ thống xử lý ≥ 1000 đơn vay/giờ

### 3.2 Bảo Mật

- **NFR2.1:** Mã hóa dữ liệu cá nhân (AES-256)
- **NFR2.2:** Kết nối HTTPS/TLS 1.2 trở lên
- **NFR2.3:** Xác thực hai yếu tố (2FA) tùy chọn
- **NFR2.4:** Tuân thủ PCI DSS cho thanh toán
- **NFR2.5:** Ngăn chặn tấn công brute force, SQL injection
- **NFR2.6:** Audit log tất cả các giao dịch

### 3.3 Tính Khả Dụng

- **NFR3.1:** Uptime ≥ 99.5%
- **NFR3.2:** Backup dữ liệu hàng ngày
- **NFR3.3:** Disaster recovery plan

### 3.4 Khả Năng Tương Thích

- **NFR4.1:** Hỗ trợ iOS 12+
- **NFR4.2:** Hỗ trợ Android 7+
- **NFR4.3:** Responsive design

### 3.5 Khả Năng Mở Rộng

- **NFR5.1:** Kiến trúc microservices
- **NFR5.2:** Có thể mở rộng theo chiều ngang
- **NFR5.3:** Hỗ trợ ≥ 100,000 người dùng đồng thời

### 3.6 Tuân Thủ Pháp Lý

- **NFR6.1:** Tuân thủ luật ngân hàng và tài chính
- **NFR6.2:** GDPR compliance (nếu có người dùng EU)
- **NFR6.3:** Bảo vệ dữ liệu cá nhân theo pháp luật Việt Nam

---

## 4. Các Tình Huống Sử Dụng (Use Cases)

### UC1: Khách hàng mới đăng ký
1. Người dùng tải app
2. Đăng ký với số điện thoại
3. Xác minh OTP
4. Cập nhật thông tin cá nhân
5. Upload CMND/CCCD
6. Xác thực khuôn mặt
7. Thêm tài khoản ngân hàng
8. Hoàn thành KYC

### UC2: Khách hàng vay tiền
1. Đăng nhập
2. Xem hạn mức tín dụng
3. Chọn khoản vay (loại, số tiền, kỳ hạn)
4. Xem chi tiết lãi suất
5. Nộp đơn vay
6. Chờ phê duyệt
7. Ký hợp đồng điện tử
8. Tiền được chuyển vào tài khoản

### UC3: Khách hàng thanh toán
1. Đăng nhập
2. Xem danh sách khoản vay
3. Chọn khoản vay
4. Xem lịch thanh toán
5. Thực hiện thanh toán (toàn bộ/một phần)
6. Xác nhận giao dịch
7. Nhận biên lai

---

## 5. Ràng Buộc & Giả Định

### 5.1 Ràng Buộc
- Người dùng phải ≥ 18 tuổi
- Có thu nhập ổn định
- Có CMND/CCCD hợp lệ
- Có tài khoản ngân hàng

### 5.2 Giả Định
- Lãi suất không thay đổi trong quá trình vay (fixed rate)
- Tính lãi theo hàng ngày (simple interest)
- Không hỗ trợ trả góp bắt buộc

---

## 6. Mô Hình Dữ Liệu

### Entities chính:
- **User:** ID, Phone, Email, Password, Name, DOB, Address, KYC Status
- **Account:** User ID, Balance, Credit Limit, Status
- **Loan:** ID, User ID, Type, Amount, Interest Rate, Term, Start Date, End Date, Status
- **Transaction:** ID, Loan ID, Amount, Date, Type (Disbursement/Payment)
- **Schedule:** ID, Loan ID, Due Date, Amount, Status

---

## 7. Tiêu Chí Chấp Nhận (Acceptance Criteria)

- [ ] Tất cả FR được implement và test
- [ ] NFR được đo lường và đạt yêu cầu
- [ ] Không có security vulnerabilities
- [ ] UAT pass từ product owner
- [ ] Documentation hoàn chỉnh
- [ ] Production deployment success

---

## 8. Phụ Lục

### 8.1 Thuật ngữ
- **KYC:** Know Your Customer - Xác thực định danh
- **Tín chấp:** Unsecured credit - cho vay không đảm bảo
- **Thấu chi:** Overdraft - vay khi tài khoản âm
- **OTP:** One-Time Password - mật khẩu một lần

### 8.2 Tài Liệu Tham Khảo
- Luật ngân hàng Việt Nam
- PCI DSS Standard
- Mobile App Development Best Practices
