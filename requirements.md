# Yêu Cầu Hệ Thống Micro Lending

## 1. Tổng Quan

Hệ thống Micro Lending là nền tảng cho vay cung cấp hai sản phẩm dành cho khách hàng cá nhân **đang đi làm hưởng lương** và **là khách hàng hiện hữu của ngân hàng**:

1. **Tín chấp (Unsecured Loan)** - Khoản vay không tài sản đảm bảo, hạn mức tối đa **100 triệu VND**, thời hạn tối đa **7 năm**.
2. **Thấu chi (Overdraft)** - Hạn mức tín dụng xoay vòng gắn với tài khoản lương, cho phép số dư âm tối đa bằng hạn mức đã duyệt (tối đa **100 triệu VND**), lãi chỉ tính trên số tiền thực tế sử dụng.

Prototype bao phủ toàn bộ vòng đời: chấm điểm tín dụng, phê duyệt hạn mức, giải ngân, trả nợ và xem xét nâng hạn mức.

---

## 2. Yêu Cầu Chức Năng (Functional Requirements)

### 2.1 Sản Phẩm Tín Chấp (Unsecured Loan)

- **FR1.1:** Hệ thống cho phép khách hàng đăng ký khoản vay tín chấp.
- **FR1.2:** Hệ thống xác thực khách hàng là khách hàng hiện hữu và đang đi làm hưởng lương.
- **FR1.3:** Hệ thống tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC trước khi phê duyệt hạn mức.
- **FR1.4:** Hệ thống tính hạn mức vay tối đa **100 triệu VND** dựa trên lương và điểm tín dụng.
- **FR1.5:** Hệ thống tính thời hạn vay tối đa **7 năm**.
- **FR1.6:** Hệ thống tính lãi suất cá nhân hóa theo điểm tín dụng của từng khách hàng.
- **FR1.7:** Hệ thống phê duyệt đánh giá theo quy tắc và chuyển phê duyệt theo phân quyền.
- **FR1.8:** Hệ thống giải ngân khoản vay một lần sau khi phê duyệt.
- **FR1.9:** Hệ thống tính lãi trên dư nợ.
- **FR1.10:** Hệ thống cho phép khách hàng trả nợ theo kỳ hạn.

### 2.2 Sản Phẩm Thấu Chi (Overdraft)

- **FR2.1:** Hệ thống cho phép khách hàng đăng ký hạn mức thấu chi.
- **FR2.2:** Hệ thống xác thực khách hàng là khách hàng hiện hữu và đang đi làm hưởng lương.
- **FR2.3:** Hệ thống tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC trước khi phê duyệt hạn mức.
- **FR2.4:** Hệ thống tính hạn mức thấu chi tối đa **100 triệu VND** dựa trên lương và điểm tín dụng.
- **FR2.5:** Hệ thống tính lãi suất cá nhân hóa theo điểm tín dụng.
- **FR2.6:** Hệ thống phê duyệt đánh giá theo quy tắc và chuyển phê duyệt theo phân quyền.
- **FR2.7:** Hệ thống kích hoạt hạn mức thấu chi sau khi phê duyệt.
- **FR2.8:** Hệ thống cho phép tài khoản lương của khách hàng bị âm tối đa bằng hạn mức đã duyệt.
- **FR2.9:** Hệ thống tính lãi chỉ trên số tiền thực tế sử dụng (số dư âm).
- **FR2.10:** Hệ thống cho phép khách hàng trả nợ theo lịch.

### 2.3 Tích Hợp Điểm Tín Dụng (Credit Scoring & CIC)

- **FR3.1:** Hệ thống lấy dữ liệu lương và lịch sử tín dụng từ ngân hàng lõi.
- **FR3.2:** Hệ thống tích hợp điểm tín dụng từ các hệ thống **Credit Scoring** và **CIC**.
- **FR3.3:** Hệ thống ánh xạ điểm số sang hạn mức và lãi suất.
- **FR3.4:** Hệ thống chuyển kết quả chấm điểm sang hệ thống phê duyệt.
- **FR3.5:** Hệ thống xác minh lương và kiểm tra lịch sử tín dụng.
- **FR3.6:** Hệ thống thực hiện kiểm tra tỷ lệ nợ trên thu nhập (DTI); từ chối hoặc hạ hạn mức nếu DTI vượt ngưỡng.

### 2.4 Lãi Suất Cá Nhân Hóa

- **FR4.1:** Hệ thống tính lãi suất từ điểm tín dụng của từng khách hàng (điểm càng cao → lãi suất càng thấp; điểm càng thấp → lãi suất càng cao).
- **FR4.2:** Hệ thống hiển thị lãi suất cho khách hàng trước khi khách hàng đồng ý.
- **FR4.3:** Hệ thống áp dụng lãi suất trên khoản vay/hạn mức.
- **FR4.4:** Lãi suất được cố định tại thời điểm phê duyệt, không phải theo từng lần sử dụng.
- **FR4.5:** Khi điểm số thay đổi khi xem xét lại, lãi suất có thể thay đổi cho các lần vay mới.

### 2.5 Quản Lý Danh Sách Trắng & Danh Sách Đen

- **FR5.1:** Hệ thống cho phép nhân viên vận hành/rủi ro có thẩm quyền thêm/sửa/xóa khách hàng trong danh sách trắng và danh sách đen.
- **FR5.2:** Hệ thống kiểm tra danh sách trắng và danh sách đen ở đầu luồng đăng ký, **trước** bước chấm điểm tín dụng.
- **FR5.3:** Khách hàng trùng danh sách đen → **từ chối** (bất kể điểm tín dụng).
- **FR5.4:** Khách hàng trùng danh sách trắng → **ưu tiên xử lý** (không bỏ qua bước chấm điểm tín dụng).
- **FR5.5:** Khách hàng không trùng danh sách nào → xử lý bình thường.

### 2.6 Quản Lý Khoản Vay (Lịch Trả Nợ, Nhắc Nợ, Xử Lý Trả Nợ)

- **FR6.1:** Hệ thống tạo lịch trả nợ sau khi khoản vay/hạn mức được kích hoạt.
- **FR6.2:** Hệ thống gửi nhắc nợ trước ngày đến hạn.
- **FR6.3:** Hệ thống gửi nhắc nợ tăng cường khi khách hàng trễ hạn.
- **FR6.4:** Hệ thống xử lý và hạch toán khoản thanh toán của khách hàng.
- **FR6.5:** Hệ thống cập nhật lịch trả nợ và lịch sử thanh toán sau mỗi giao dịch.
- **FR6.6:** Hệ thống xử lý thanh toán thất bại bằng cơ chế thử lại có tính chất **đảm bảo chỉ xử lý một lần (idempotency)**.
- **FR6.7:** Hệ thống cho phép trả nợ trước hạn **không phạt** (theo yêu cầu).

### 2.7 Hệ Thống Phê Duyệt (Theo Quy Tắc & Theo Phân Quyền)

- **FR7.1:** Hệ thống quy tắc tự động đánh giá hồ sơ dựa trên các quy tắc nghiệp vụ sau bước chấm điểm tín dụng.
- **FR7.2:** Quy tắc không thông qua → hệ thống **tự động từ chối**.
- **FR7.3:** Quy tắc thông qua → hệ thống chuyển sang **phê duyệt theo phân quyền**.
- **FR7.4:** Hệ thống định tuyến hồ sơ đến người phê duyệt có thẩm quyền dựa trên phân quyền của họ.
- **FR7.5:** Người phê duyệt thiếu phân quyền → hệ thống **không cho phép phê duyệt**.
- **FR7.6:** Hệ thống ghi nhận kết quả phê duyệt/từ chối và kích hoạt hoặc từ chối khoản vay/hạn mức.
- **FR7.7:** Hệ thống áp dụng **kiểm soát kép** cho hạn mức cao.
- **FR7.8:** Hệ thống ghi nhận trường hợp không có người phê duyệt có phân quyền → cần leo thang.

### 2.8 Đề Xuất Nâng Hạn Mức Tự Động

- **FR8.1:** Hệ thống phân tích lịch sử thanh toán của khách hàng.
- **FR8.2:** Hệ thống tạo đề xuất nâng hạn mức chỉ khi khách hàng có lịch sử thanh toán đúng hạn ổn định.
- **FR8.3:** Hệ thống hiển thị đề xuất nâng hạn mức cho khách hàng.
- **FR8.4:** Khách hàng trễ hạn → hệ thống **không tạo đề xuất**.
- **FR8.5:** Đề xuất là một **lời mời** (không tự động nâng hạn mức); khách hàng có thể chấp nhận hoặc từ chối.
- **FR8.6:** Khi khách hàng chấp nhận, hệ thống áp dụng hạn mức mới.

---

## 3. Yêu Cầu Phi Chức Năng (Non-Functional Requirements)

### 3.1 Hiệu Suất

- **NFR1.1:** Thời gian phản hồi API < 2 giây.
- **NFR1.2:** Tích hợp điểm tín dụng từ Credit Scoring/CIC hoàn tất trong thời gian chấp nhận được trên luồng đăng ký (đồng bộ).
- **NFR1.3:** Hệ thống xử lý ≥ 1000 đơn vay/giờ.

### 3.2 Bảo Mật

- **NFR2.1:** Mã hóa dữ liệu cá nhân (AES-256).
- **NFR2.2:** Kết nối HTTPS/TLS 1.2 trở lên.
- **NFR2.3:** Kiểm soát truy cập dựa trên phân quyền (RBAC) cho người phê duyệt.
- **NFR2.4:** Audit log tất cả các giao dịch và hành động phê duyệt.
- **NFR2.5:** Ngăn chặn tấn công brute force, SQL injection.
- **NFR2.6:** Chỉ nhân viên có thẩm quyền mới được quản lý danh sách trắng & danh sách đen.

### 3.3 Tính Khả Dụng

- **NFR3.1:** Uptime ≥ 99.5%.
- **NFR3.2:** Backup dữ liệu hàng ngày.
- **NFR3.3:** Disaster recovery plan.

### 3.4 Độ Tin Cậy & Toàn Vẹn Dữ Liệu

- **NFR4.1:** Xử lý thanh toán phải đảm bảo **idempotency** (chỉ xử lý một lần).
- **NFR4.2:** Độ chính xác tính toán lãi suất và hạn mức: ≤ ±0.01 VND.
- **NFR4.3:** Hệ thống Credit Scoring/CIC ngừng hoạt động → **đóng cửa an toàn** (không thể tiếp tục hồ sơ).

### 3.5 Tuân Thủ Pháp Lý

- **NFR5.1:** Tuân thủ luật ngân hàng và tài chính Việt Nam.
- **NFR5.2:** Bảo vệ dữ liệu cá nhân theo pháp luật Việt Nam.

---

## 4. Các Tình Huống Sử Dụng (Use Cases)

### UC1: Khách hàng đăng ký khoản vay tín chấp
1. Khách hàng đăng ký khoản vay tín chấp.
2. Hệ thống xác thực khách hàng là khách hàng hiện hữu và đang đi làm hưởng lương.
3. Hệ thống kiểm tra danh sách trắng & danh sách đen (cổng chặn).
4. Hệ thống tích hợp điểm tín dụng từ Credit Scoring và CIC.
5. Hệ thống tính hạn mức (tối đa 100 triệu VND), thời hạn (tối đa 7 năm) và lãi suất cá nhân hóa.
6. Hệ thống phê duyệt theo quy tắc.
7. Hệ thống phê duyệt theo phân quyền.
8. Khoản vay được giải ngân.

### UC2: Khách hàng đăng ký hạn mức thấu chi
1. Khách hàng đăng ký hạn mức thấu chi.
2. Hệ thống xác thực khách hàng là khách hàng hiện hữu và đang đi làm hưởng lương.
3. Hệ thống kiểm tra danh sách trắng & danh sách đen (cổng chặn).
4. Hệ thống tích hợp điểm tín dụng từ Credit Scoring và CIC.
5. Hệ thống tính hạn mức (tối đa 100 triệu VND) và lãi suất cá nhân hóa.
6. Hệ thống phê duyệt theo quy tắc.
7. Hệ thống phê duyệt theo phân quyền.
8. Hạn mức được kích hoạt.
9. Khách hàng sử dụng khi số dư âm; lãi tính trên số tiền thực tế sử dụng.

### UC3: Khách hàng trả nợ
1. Khoản vay/hạn mức được kích hoạt.
2. Hệ thống tạo lịch trả nợ.
3. Hệ thống gửi nhắc nợ trước ngày đến hạn.
4. Khách hàng thực hiện thanh toán.
5. Hệ thống xử lý và hạch toán khoản thanh toán (idempotency).
6. Hệ thống cập nhật lịch và lịch sử.

### UC4: Khách hàng nhận đề xuất nâng hạn mức
1. Khách hàng thanh toán đúng hạn ổn định.
2. Hệ thống tạo đề xuất nâng hạn mức.
3. Khách hàng nhìn thấy ưu đãi.
4. Khách hàng chấp nhận hoặc từ chối.
5. Nếu chấp nhận, hạn mức mới được áp dụng.

---

## 5. Ràng Buộc & Giả Định

### 5.1 Ràng Buộc
- Khách hàng phải là **khách hàng hiện hữu** của ngân hàng.
- Khách hàng phải **đang đi làm hưởng lương**.
- Hạn mức tối đa: **100 triệu VND** (cả tín chấp và thấu chi).
- Thời hạn tối đa: **7 năm** (chỉ tín chấp).
- Lãi suất được cá nhân hóa theo điểm tín dụng.
- Phê duyệt yêu cầu **cả** quy tắc thông qua lẫn người phê duyệt có thẩm quyền.

### 5.2 Giả Định
- Khách hàng đã được xác định danh tính (không có KYC trong phạm vi).
- Việc trả nợ được xử lý qua chính tài khoản ngân hàng nội bộ (không có cổng thanh toán bên ngoài).
- Trả nợ trước hạn không bị phạt.
- Prototype chỉ hỗ trợ tiếng Việt.

---

## 6. Mô Hình Dữ Liệu

### Entities chính:
- **Customer:** ID, Name, Salary, Employment Status, Credit Score, Blacklist Flag, Whitelist Flag
- **CreditScore:** Customer ID, Score, Source (Credit Scoring/CIC), Calculated At
- **Loan (Tín chấp):** ID, Customer ID, Amount, Interest Rate, Term, Start Date, End Date, Status
- **OverdraftLimit (Thấu chi):** ID, Customer ID, Limit Amount, Interest Rate, Status
- **RepaymentSchedule:** ID, Loan/Overdraft ID, Due Date, Amount, Status
- **Payment:** ID, Schedule ID, Amount, Date, Status
- **Approval:** ID, Application ID, Rule Result, Approver, Authority Level, Decision, Timestamp
- **LimitIncreaseProposal:** ID, Customer ID, Proposed Limit, Status, Created At

---

## 7. Tiêu Chí Chấp Nhận (Acceptance Criteria)

- [ ] Tất cả FR được implement và test.
- [ ] NFR được đo lường và đạt yêu cầu.
- [ ] Không có security vulnerabilities.
- [ ] UAT pass từ product owner.
- [ ] Documentation hoàn chỉnh.
- [ ] Production deployment success.

---

## 8. Phụ Lục

### 8.1 Thuật ngữ
- **Tín chấp (Unsecured Loan):** Khoản vay không tài sản đảm bảo.
- **Thấu chi (Overdraft):** Hạn mức tín dụng xoay vòng gắn với tài khoản lương, cho phép số dư âm.
- **Credit Scoring:** Hệ thống chấm điểm tín dụng.
- **CIC:** Trung tâm Thông tin Tín dụng (Credit Information Center).
- **DTI:** Debt-to-Income Ratio - Tỷ lệ nợ trên thu nhập.
- **Idempotency:** Tính chất đảm bảo chỉ xử lý một lần.

### 8.2 Tài Liệu Tham Khảo
- Domain.md - Mô tả miền Micro Lending
- Luật ngân hàng Việt Nam
- Các chuẩn bảo mật và phát triển phần mềm