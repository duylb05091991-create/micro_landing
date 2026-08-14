# Tài Liệu Thiết Kế Chi Tiết - Hệ Thống Micro Lending

## 1. Tổng Quan

Tài liệu này mô tả thiết kế chi tiết cho hệ thống Micro Lending, cung cấp hai sản phẩm cho khách hàng cá nhân **đang đi làm hưởng lương** và **là khách hàng hiện hữu của ngân hàng**: **Tín chấp (Unsecured Loan)** và **Thấu chi (Overdraft)**. Thiết kế được chia thành 6 phần chính: **Data**, **App**, **Infrastructure**, **Storage**, **Securities Design**, và **Configuration Design**.

---

## 2. Cấu Trúc Tài Liệu

| Phần | File | Nội dung |
|------|------|----------|
| Tổng quan | `00-Overview.md` | Giới thiệu chung, cấu trúc tài liệu |
| PHẦN A: DATA | `01-Data.md` | Mô hình dữ liệu, schema, quy tắc nghiệp vụ, cache |
| PHẦN B: APP | `02-App.md` | Kiến trúc ứng dụng, services, API, sự kiện |
| PHẦN C: INFRASTRUCTURE | `03-Infrastructure.md` | Hạ tầng, container, CI/CD, monitoring, DR |
| PHẦN D: STORAGE | `04-Storage.md` | Chiến lược lưu trữ, PostgreSQL, Redis, Kafka, S3 |
| PHẦN E: SECURITIES DESIGN | `05-Securities.md` | Bảo mật, authentication, encryption, audit |
| PHẦN F: CONFIGURATION DESIGN | `06-Configuration.md` | Cấu hình service, database, business rules |
| Phụ lục | `07-Checklist.md` | Checklist thiết kế cho từng phần |
