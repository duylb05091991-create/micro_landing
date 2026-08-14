# Sơ Đồ Ngữ Cảnh Hệ Thống (C4 Level 1 - Context)

## 1. Tổng Quan

Sơ đồ ngữ cảnh mô tả hệ thống Micro Lending ở mức cao nhất, thể hiện hệ thống và các tác nhân bên ngoài tương tác với nó. Đây là mức độ phù hợp cho tất cả các bên liên quan (stakeholders).

## 2. Sơ Đồ Ngữ Cảnh

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                    HỆ THỐNG MICRO LENDING                        │  │
│  │                                                                   │  │
│  │  Cung cấp hai sản phẩm:                                          │  │
│  │  • Tín chấp (Unsecured Loan) - tối đa 100M VND, 7 năm            │  │
│  │  • Thấu chi (Overdraft) - tối đa 100M VND, xoay vòng             │  │
│  │                                                                   │  │
│  │  Vòng đời: Đăng ký → Chấm điểm → Phê duyệt → Giải ngân →         │  │
│  │            Trả nợ → Nâng hạn mức                                  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└──────┬──────────────┬──────────────┬──────────────┬──────────────┬──────┘
       │              │              │              │              │
       │              │              │              │              │
┌──────▼──────┐ ┌─────▼──────┐ ┌─────▼──────┐ ┌─────▼──────┐ ┌─────▼──────┐
│  Khách hàng │ │ Ngân hàng  │ │  Credit    │ │    CIC     │ │ Nhân viên  │
│  (Customer) │ │ lõi (Core │ │  Scoring   │ │ (Credit    │ │ ngân hàng  │
│             │ │  Banking)  │ │  System    │ │  Info Ctr) │ │ (Bank      │
│             │ │            │ │            │ │            │ │  Staff)    │
└─────────────┘ └────────────┘ └────────────┘ └────────────┘ └────────────┘
```

## 3. Mô Tả Các Tác Nhân

### 3.1 Khách Hàng (Customer)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Vai trò** | Người sử dụng chính của hệ thống |
| **Đặc điểm** | Đang đi làm hưởng lương, là khách hàng hiện hữu của ngân hàng |
| **Tương tác** | Đăng ký khoản vay, xem hạn mức, trả nợ, nhận đề xuất nâng hạn mức |
| **Quyền hạn** | Xem hồ sơ của mình, đăng ký vay, trả nợ, chấp nhận/từ chối đề xuất |

### 3.2 Ngân Hàng Lõi (Core Banking)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Vai trò** | Hệ thống bên ngoài cung cấp dữ liệu tài chính |
| **Chức năng** | Sổ cái tài khoản, dữ liệu lương, hạch toán giao dịch |
| **Tương tác** | Xác thực khách hàng, lấy dữ liệu lương, hạch toán thanh toán |

### 3.3 Hệ Thống Credit Scoring

| Thuộc tính | Mô tả |
|-----------|-------|
| **Vai trò** | Hệ thống bên ngoài cung cấp điểm tín dụng |
| **Chức năng** | Tính điểm tín dụng dựa trên lịch sử tín dụng |
| **Tương tác** | Nhận yêu cầu chấm điểm, trả về điểm tín dụng |

### 3.4 CIC (Credit Information Center)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Vai trò** | Trung tâm Thông tin Tín dụng |
| **Chức năng** | Cung cấp lịch sử tín dụng của khách hàng |
| **Tương tác** | Nhận yêu cầu tra cứu, trả về lịch sử tín dụng |

### 3.5 Nhân Viên Ngân Hàng (Bank Staff)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Vai trò** | Người vận hành hệ thống |
| **Phân loại** | CS (Customer Service), Ops (Operations), Risk, Admin |
| **Tương tác** | Phê duyệt hồ sơ, quản lý danh sách trắng/đen, xem báo cáo |

## 4. Các Luồng Tương Tác Chính

### 4.1 Luồng Đăng Ký Khoản Vay

```
Khách hàng → Hệ thống Micro Lending → Ngân hàng lõi (xác thực)
                                    → Credit Scoring (chấm điểm)
                                    → CIC (lịch sử tín dụng)
                                    → Nhân viên ngân hàng (phê duyệt)
```

### 4.2 Luồng Trả Nợ

```
Khách hàng → Hệ thống Micro Lending → Ngân hàng lõi (hạch toán)
                                    → Khách hàng (nhận thông báo)
```

### 4.3 Luồng Nâng Hạn Mức

```
Hệ thống Micro Lending → Phân tích lịch sử thanh toán
                       → Tạo đề xuất
                       → Khách hàng (chấp nhận/từ chối)
```

## 5. Ranh Giới Hệ Thống (System Boundary)

### 5.1 Trong Phạm Vi (In Scope)

- Đăng ký khoản vay tín chấp & thấu chi
- Tích hợp điểm tín dụng từ Credit Scoring và CIC
- Tính hạn mức và lãi suất cá nhân hóa
- Quản lý danh sách trắng & danh sách đen
- Hệ thống phê duyệt (theo quy tắc + theo phân quyền)
- Quản lý khoản vay (lịch trả nợ, nhắc nợ, xử lý trả nợ)
- Đề xuất nâng hạn mức tự động

### 5.2 Ngoài Phạm Vi (Out of Scope)

- Các sản phẩm vay khác (thế chấp, vay mua xe, thẻ tín dụng)
- Khách hàng không hưởng lương
- Khách hàng không phải là khách hàng hiện hữu của ngân hàng
- Quản lý tài khoản người dùng, đăng ký, đăng nhập, KYC
- Hợp đồng điện tử
- Cổng thanh toán bên ngoài (ví điện tử, thanh toán bên thứ ba)
- Hỗ trợ đa ngôn ngữ

## 6. Các Quyết Định Kiến Trúc Liên Quan

| Quyết định | Mô tả |
|-----------|-------|
| **Bounded Context duy nhất** | Một bối cảnh có giới hạn duy nhất với hai sản phẩm dùng chung dịch vụ nội bộ |
| **Tích hợp đồng bộ** | Credit Scoring/CIC tích hợp đồng bộ trên luồng đăng ký |
| **Fail-Closed** | Credit Scoring/CIC down → không thể tiếp tục hồ sơ |
| **Nội bộ hóa thanh toán** | Trả nợ qua tài khoản ngân hàng nội bộ, không có cổng thanh toán bên ngoài |
| **Không KYC** | Khách hàng đã được xác định danh tính, không có KYC trong phạm vi |

## 7. Rủi Ro & Giả Định

### 7.1 Rủi Ro

| Rủi ro | Ảnh hưởng | Giảm thiểu |
|--------|----------|------------|
| Credit Scoring/CIC down | Không thể xử lý hồ sơ mới | Fail-closed, alerting, monitoring |
| Core Banking down | Không thể xác thực/hạch toán | Retry, circuit breaker |
| Bảo mật dữ liệu | Rò rỉ PII | AES-256, RBAC, audit log |

### 7.2 Giả Định

- Khách hàng đã được xác định danh tính (không có KYC)
- Việc trả nợ được xử lý qua chính tài khoản ngân hàng nội bộ
- Trả nợ trước hạn không bị phạt
- Prototype chỉ hỗ trợ tiếng Việt