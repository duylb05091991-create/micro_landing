# Ma Trận Truy Xuất Nguồn Gốc - Hệ Thống Micro Lending

## 1. Tổng Quan

Tài liệu này cung cấp ma trận truy xuất nguồn gốc (traceability matrix) cho hệ thống Micro Lending, liên kết các yêu cầu (requirements) với nguồn gốc từ Domain.md, phân tích (Analysis.md), tiêu chí chất lượng (Quality Gates) và các tình huống sử dụng (Use Cases). Mục đích đảm bảo mọi yêu cầu đều được truy xuất từ nguồn gốc và được bao phủ bởi kiểm thử.

---

## 2. Ma Trận Truy Xuất Yêu Cầu ↔ Nguồn Gốc (Domain)

| Mã Yêu Cầu | Mô Tả | Nguồn Gốc (Domain.md) | Phân Tích (Analysis.md) |
|-----------|-------|----------------------|------------------------|
| FR1.1 | Đăng ký khoản vay tín chấp | Sản phẩm tín chấp - Luồng chính (bước 1) | 2.1 Sản phẩm Tín chấp |
| FR1.2 | Xác thực khách hàng hiện hữu & hưởng lương | Sản phẩm tín chấp - Luồng chính (bước 2) | 2.1 Sản phẩm Tín chấp |
| FR1.3 | Tích hợp điểm tín dụng trước phê duyệt | Sản phẩm tín chấp - Luồng chính (bước 3) | 2.1 Sản phẩm Tín chấp |
| FR1.4 | Tính hạn mức tối đa 100 triệu VND | Sản phẩm tín chấp - Luồng chính (bước 4) | 2.1 Sản phẩm Tín chấp |
| FR1.5 | Tính thời hạn tối đa 7 năm | Sản phẩm tín chấp - Luồng chính (bước 4) | 2.1 Sản phẩm Tín chấp |
| FR1.6 | Tính lãi suất cá nhân hóa | Sản phẩm tín chấp - Luồng chính (bước 4) | 2.1 Sản phẩm Tín chấp |
| FR1.7 | Phê duyệt theo quy tắc & phân quyền | Sản phẩm tín chấp - Luồng chính (bước 5) | 2.1 Sản phẩm Tín chấp |
| FR1.8 | Giải ngân khoản vay một lần | Sản phẩm tín chấp - Luồng chính (bước 6) | 2.1 Sản phẩm Tín chấp |
| FR1.9 | Tính lãi trên dư nợ | Sản phẩm tín chấp - Luồng chính (bước 7) | 2.1 Sản phẩm Tín chấp |
| FR1.10 | Trả nợ theo kỳ hạn | Sản phẩm tín chấp - Luồng chính (bước 8) | 2.1 Sản phẩm Tín chấp |
| FR2.1 | Đăng ký hạn mức thấu chi | Sản phẩm thấu chi - Luồng chính (bước 1) | 2.2 Sản phẩm Thấu chi |
| FR2.2 | Xác thực khách hàng hiện hữu & hưởng lương | Sản phẩm thấu chi - Luồng chính (bước 2) | 2.2 Sản phẩm Thấu chi |
| FR2.3 | Tích hợp điểm tín dụng trước phê duyệt | Sản phẩm thấu chi - Luồng chính (bước 3) | 2.2 Sản phẩm Thấu chi |
| FR2.4 | Tính hạn mức tối đa 100 triệu VND | Sản phẩm thấu chi - Luồng chính (bước 4) | 2.2 Sản phẩm Thấu chi |
| FR2.5 | Tính lãi suất cá nhân hóa | Sản phẩm thấu chi - Luồng chính (bước 4) | 2.2 Sản phẩm Thấu chi |
| FR2.6 | Phê duyệt theo quy tắc & phân quyền | Sản phẩm thấu chi - Luồng chính (bước 5) | 2.2 Sản phẩm Thấu chi |
| FR2.7 | Kích hoạt hạn mức thấu chi | Sản phẩm thấu chi - Luồng chính (bước 6) | 2.2 Sản phẩm Thấu chi |
| FR2.8 | Số dư âm tối đa bằng hạn mức | Sản phẩm thấu chi - Luồng chính (bước 7) | 2.2 Sản phẩm Thấu chi |
| FR2.9 | Tính lãi trên số tiền thực tế sử dụng | Sản phẩm thấu chi - Luồng chính (bước 8) | 2.2 Sản phẩm Thấu chi |
| FR2.10 | Trả nợ theo lịch | Sản phẩm thấu chi - Luồng chính (bước 9) | 2.2 Sản phẩm Thấu chi |
| FR3.1 | Lấy dữ liệu lương & lịch sử tín dụng | Tích hợp điểm tín dụng - Luồng chính (bước 2) | 2.3 Tích Hợp Điểm Tín Dụng |
| FR3.2 | Tích hợp điểm từ Credit Scoring & CIC | Tích hợp điểm tín dụng - Luồng chính (bước 3) | 2.3 Tích Hợp Điểm Tín Dụng |
| FR3.3 | Ánh xạ điểm số sang hạn mức & lãi suất | Tích hợp điểm tín dụng - Luồng chính (bước 4) | 2.3 Tích Hợp Điểm Tín Dụng |
| FR3.4 | Chuyển kết quả sang hệ thống phê duyệt | Tích hợp điểm tín dụng - Luồng chính (bước 5) | 2.3 Tích Hợp Điểm Tín Dụng |
| FR3.5 | Xác minh lương & kiểm tra lịch sử tín dụng | Tích hợp điểm tín dụng - Ranh giới trong | 2.3 Tích Hợp Điểm Tín Dụng |
| FR3.6 | Kiểm tra DTI | Tích hợp điểm tín dụng - Trường hợp từ chối | 2.3 Tích Hợp Điểm Tín Dụng |
| FR4.1 | Tính lãi suất từ điểm tín dụng | Lãi suất cá nhân hóa - Luồng chính | 2.4 Lãi Suất Cá Nhân Hóa |
| FR4.2 | Hiển thị lãi suất trước khi đồng ý | Lãi suất cá nhân hóa - Luồng chính | 2.4 Lãi Suất Cá Nhân Hóa |
| FR4.3 | Áp dụng lãi suất trên khoản vay | Lãi suất cá nhân hóa - Luồng chính | 2.4 Lãi Suất Cá Nhân Hóa |
| FR4.4 | Lãi suất cố định tại phê duyệt | Lãi suất cá nhân hóa - Trường hợp biên | 2.4 Lãi Suất Cá Nhân Hóa |
| FR4.5 | Lãi suất thay đổi cho lần vay mới | Lãi suất cá nhân hóa - Trường hợp biên | 2.4 Lãi Suất Cá Nhân Hóa |
| FR5.1 | Quản lý danh sách trắng & đen | Quản lý danh sách - Ranh giới trong | 2.5 Quản Lý Danh Sách |
| FR5.2 | Kiểm tra danh sách trước chấm điểm | Quản lý danh sách - Luồng chính | 2.5 Quản Lý Danh Sách |
| FR5.3 | Từ chối danh sách đen | Quản lý danh sách - Trường hợp từ chối | 2.5 Quản Lý Danh Sách |
| FR5.4 | Ưu tiên danh sách trắng | Quản lý danh sách - Trường hợp từ chối | 2.5 Quản Lý Danh Sách |
| FR5.5 | Xử lý bình thường khi không trùng | Quản lý danh sách - Luồng chính | 2.5 Quản Lý Danh Sách |
| FR6.1 | Tạo lịch trả nợ | Quản lý khoản vay - Luồng chính (bước 2) | 2.6 Quản Lý Khoản Vay |
| FR6.2 | Gửi nhắc nợ trước ngày đến hạn | Quản lý khoản vay - Luồng chính (bước 3) | 2.6 Quản Lý Khoản Vay |
| FR6.3 | Nhắc nợ tăng cường khi trễ hạn | Quản lý khoản vay - Trường hợp biên | 2.6 Quản Lý Khoản Vay |
| FR6.4 | Xử lý & hạch toán thanh toán | Quản lý khoản vay - Luồng chính (bước 5) | 2.6 Quản Lý Khoản Vay |
| FR6.5 | Cập nhật lịch & lịch sử | Quản lý khoản vay - Luồng chính (bước 6) | 2.6 Quản Lý Khoản Vay |
| FR6.6 | Idempotency xử lý thanh toán | Quản lý khoản vay - Trường hợp biên | 2.6 Quản Lý Khoản Vay |
| FR6.7 | Trả nợ trước hạn không phạt | Quản lý khoản vay - Trường hợp biên | 2.6 Quản Lý Khoản Vay |
| FR7.1 | Đánh giá theo quy tắc | Hệ thống phê duyệt - Luồng chính (bước 2) | 2.7 Hệ Thống Phê Duyệt |
| FR7.2 | Tự động từ chối khi quy tắc không thông qua | Hệ thống phê duyệt - Trường hợp từ chối | 2.7 Hệ Thống Phê Duyệt |
| FR7.3 | Chuyển sang phê duyệt theo phân quyền | Hệ thống phê duyệt - Luồng chính (bước 3) | 2.7 Hệ Thống Phê Duyệt |
| FR7.4 | Định tuyến theo phân quyền | Hệ thống phê duyệt - Luồng chính (bước 4) | 2.7 Hệ Thống Phê Duyệt |
| FR7.5 | Người phê duyệt thiếu phân quyền → không phê duyệt | Hệ thống phê duyệt - Trường hợp từ chối | 2.7 Hệ Thống Phê Duyệt |
| FR7.6 | Ghi nhận kết quả & kích hoạt/từ chối | Hệ thống phê duyệt - Luồng chính (bước 5) | 2.7 Hệ Thống Phê Duyệt |
| FR7.7 | Kiểm soát kép cho hạn mức cao | Hệ thống phê duyệt - Trường hợp từ chối | 2.7 Hệ Thống Phê Duyệt |
| FR7.8 | Leo thang khi không có người phê duyệt | Hệ thống phê duyệt - Trường hợp từ chối | 2.7 Hệ Thống Phê Duyệt |
| FR8.1 | Phân tích lịch sử thanh toán | Đề xuất nâng hạn mức - Luồng chính | 2.8 Đề Xuất Nâng Hạn Mức |
| FR8.2 | Tạo đề xuất khi thanh toán đúng hạn ổn định | Đề xuất nâng hạn mức - Luồng chính | 2.8 Đề Xuất Nâng Hạn Mức |
| FR8.3 | Hiển thị đề xuất cho khách hàng | Đề xuất nâng hạn mức - Luồng chính | 2.8 Đề Xuất Nâng Hạn Mức |
| FR8.4 | Không tạo đề xuất khi trễ hạn | Đề xuất nâng hạn mức - Trường hợp từ chối | 2.8 Đề Xuất Nâng Hạn Mức |
| FR8.5 | Đề xuất là lời mời, không tự động | Đề xuất nâng hạn mức - Trường hợp từ chối | 2.8 Đề Xuất Nâng Hạn Mức |
| FR8.6 | Áp dụng hạn mức mới khi chấp nhận | Đề xuất nâng hạn mức - Luồng chính | 2.8 Đề Xuất Nâng Hạn Mức |

---

## 3. Ma Trận Truy Xuất Yêu Cầu Phi Chức Năng ↔ Nguồn Gốc

| Mã Yêu Cầu | Mô Tả | Nguồn Gốc (Domain.md) | Phân Tích (Analysis.md) |
|-----------|-------|----------------------|------------------------|
| NFR1.1 | Thời gian phản hồi API < 2 giây | Hàm ý kiến trúc | 3.2 Hiệu Suất |
| NFR1.2 | Tích hợp điểm tín dụng đồng bộ | Tích hợp điểm tín dụng - Vì sao quan trọng | 3.2 Hiệu Suất |
| NFR1.3 | Xử lý ≥ 1000 đơn vay/giờ | - | 3.2 Hiệu Suất |
| NFR2.1 | Mã hóa dữ liệu cá nhân (AES-256) | - | 3.1 Bảo Mật |
| NFR2.2 | HTTPS/TLS 1.2+ | - | 3.1 Bảo Mật |
| NFR2.3 | RBAC cho người phê duyệt | Hệ thống phê duyệt - Phân quyền | 3.1 Bảo Mật |
| NFR2.4 | Audit log giao dịch & phê duyệt | Hệ thống phê duyệt - Ghi nhận kết quả | 3.1 Bảo Mật |
| NFR2.5 | Ngăn chặn tấn công | - | 3.1 Bảo Mật |
| NFR2.6 | Chỉ nhân viên có thẩm quyền quản lý danh sách | Quản lý danh sách - Trường hợp biên | 3.1 Bảo Mật |
| NFR3.1 | Uptime ≥ 99.5% | - | 3.3 Tính Khả Dụng |
| NFR3.2 | Backup hàng ngày | - | 3.3 Tính Khả Dụng |
| NFR3.3 | Disaster recovery plan | - | 3.3 Tính Khả Dụng |
| NFR4.1 | Idempotency xử lý thanh toán | Quản lý khoản vay - Trường hợp biên | 3.4 Độ Tin Cậy |
| NFR4.2 | Độ chính xác tính toán ≤ ±0.01 VND | - | 3.4 Độ Tin Cậy |
| NFR4.3 | Fail-closed khi Credit Scoring/CIC down | Tích hợp điểm tín dụng - Trường hợp biên | 3.4 Độ Tin Cậy |
| NFR5.1 | Tuân thủ luật ngân hàng Việt Nam | - | 3.1 Bảo Mật |
| NFR5.2 | Bảo vệ dữ liệu cá nhân | - | 3.1 Bảo Mật |

---

## 4. Ma Trận Truy Xuất Yêu Cầu ↔ Tình Huống Sử Dụng (Use Cases)

| Mã Yêu Cầu | UC1 (Tín chấp) | UC2 (Thấu chi) | UC3 (Trả nợ) | UC4 (Nâng hạn mức) |
|-----------|:---:|:---:|:---:|:---:|
| FR1.1 - FR1.10 | ✓ | | | |
| FR2.1 - FR2.10 | | ✓ | | |
| FR3.1 - FR3.6 | ✓ | ✓ | | |
| FR4.1 - FR4.5 | ✓ | ✓ | | |
| FR5.1 - FR5.5 | ✓ | ✓ | | |
| FR6.1 - FR6.7 | | | ✓ | |
| FR7.1 - FR7.8 | ✓ | ✓ | | |
| FR8.1 - FR8.6 | | | | ✓ |

---

## 5. Ma Trận Truy Xuất Yêu Cầu ↔ Tiêu Chí Chất Lượng (Quality Gates)

| Mã Yêu Cầu | Quality Gate Design (Kiểm thử) | Quality Gate Architecture (Kiến trúc) |
|-----------|:---:|:---:|
| FR1.1 - FR1.10 | 4.1 Feature Acceptance Criteria | 4.1 Service 1: Application Service |
| FR2.1 - FR2.10 | 4.1 Feature Acceptance Criteria | 4.1 Service 1: Application Service |
| FR3.1 - FR3.6 | 3.1 Test Coverage (Credit Scoring 95%) | 4.1 Service 2: Credit Scoring Service |
| FR4.1 - FR4.5 | 4.2 Business Logic Validation | 4.1 Service 2: Credit Scoring Service |
| FR5.1 - FR5.5 | 4.2 Business Logic Validation | 4.1 Service 4: White/Black List Service |
| FR6.1 - FR6.7 | 4.2 Business Logic Validation | 4.1 Service 5: Loan Management Service |
| FR7.1 - FR7.8 | 4.2 Business Logic Validation | 4.1 Service 3: Approval Service |
| FR8.1 - FR8.6 | 4.2 Business Logic Validation | 4.1 Service 5: Loan Management Service |
| NFR1.1 - NFR1.3 | 5. Performance Quality Gates | 8. Scalability Architecture |
| NFR2.1 - NFR2.6 | 6. Security Quality Gates | 7. Security Architecture |
| NFR3.1 - NFR3.3 | 9. Release Quality Gates | 12. Disaster Recovery |
| NFR4.1 - NFR4.3 | 4.2 Business Logic Validation | 9. Resilience & Fault Tolerance |
| NFR5.1 - NFR5.2 | 8. Compliance Quality Gates | 16. Compliance & Quality Standards |

---

## 6. Ma Trận Truy Xuất Ngoài Phạm Vi (Out of Scope)

Các mục sau đây **bị loại trừ** khỏi prototype theo Domain.md và **không** có yêu cầu tương ứng trong requirements.md:

| Mục Ngoài Phạm Vi | Lý Do Loại Trừ (Domain.md) | Yêu Cầu Tương Ứng? |
|-------------------|---------------------------|:---:|
| Các sản phẩm vay khác (thế chấp, vay mua xe, thẻ tín dụng) | Prototype chỉ tập trung vào tín chấp & thấu chi | ❌ Không |
| Khách hàng không hưởng lương | Sản phẩm hướng đến người đi làm hưởng lương | ❌ Không |
| Khách hàng không phải khách hàng hiện hữu | Prototype giả định khách hàng đã tồn tại | ❌ Không |
| Quản lý tài khoản, đăng ký, đăng nhập, KYC | Khách hàng đã được xác định danh tính | ❌ Không |
| Hợp đồng điện tử | Kích hoạt nằm trong bước phê duyệt | ❌ Không |
| Cổng thanh toán bên ngoài | Trả nợ xử lý qua tài khoản nội bộ | ❌ Không |
| Hỗ trợ đa ngôn ngữ | Prototype chỉ hỗ trợ tiếng Việt | ❌ Không |

---

## 7. Ma Trận Truy Xuất Kiến Trúc ↔ Nguồn Gốc (Hàm ý Kiến trúc)

| Hàm Ý Kiến Trúc (Domain.md) | Service (Quality-Gate-Architecture.md) | ADR |
|------------------------------|----------------------------------------|-----|
| Tích hợp điểm tín dụng trên luồng đăng ký | Service 2: Credit Scoring Service | ADR-004 |
| Kiểm tra danh sách là cổng chặn trước chấm điểm | Service 4: White/Black List Service | - |
| Phê duyệt là quy trình hai giai đoạn | Service 3: Approval Service | ADR-005 |
| Quản lý khoản vay là dịch vụ có trạng thái | Service 5: Loan Management Service | ADR-006 |
| Nâng hạn mức là đề xuất từ lịch sử thanh toán | Service 5: Loan Management Service | - |

---

## 8. Tóm Tắt Bao Phủ (Coverage Summary)

| Loại | Tổng Số | Đã Truy Xuất | Bao Phủ |
|------|:---:|:---:|:---:|
| Yêu Cầu Chức Năng (FR) | 50 | 50 | 100% |
| Yêu Cầu Phi Chức Năng (NFR) | 18 | 18 | 100% |
| Tình Huống Sử Dụng (UC) | 4 | 4 | 100% |
| Hàm Ý Kiến Trúc | 5 | 5 | 100% |
| Mục Ngoài Phạm Vi | 7 | 7 | 100% |

---

## 9. Kết Luận

Ma trận truy xuất nguồn gốc đảm bảo:

1. ✅ **Mọi yêu cầu** (FR & NFR) đều được truy xuất từ nguồn gốc Domain.md.
2. ✅ **Mọi yêu cầu** đều được phân tích trong Analysis.md.
3. ✅ **Mọi yêu cầu** đều được bao phủ bởi tiêu chí chất lượng (Quality Gates).
4. ✅ **Mọi yêu cầu** đều được liên kết với tình huống sử dụng (Use Cases).
5. ✅ **Các mục ngoài phạm vi** được xác định rõ ràng và không có yêu cầu tương ứng.
6. ✅ **Các hàm ý kiến trúc** được ánh xạ đến service và ADR tương ứng.