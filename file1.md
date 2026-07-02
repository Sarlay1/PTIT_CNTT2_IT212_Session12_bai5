# File_01_Prompt_CodeReview_Refactor.md

# Prompt Code Review & Refactor

Đóng vai một **Senior Java Software Architect** kiêm **Lead Backend Developer** có hơn 10 năm kinh nghiệm phát triển hệ thống Ngân hàng số bằng Spring Boot.

## Bối cảnh

Đây là phiên bản đầu tiên của API đăng ký mở tài khoản. Mã nguồn hiện tại chạy được nhưng chưa đạt tiêu chuẩn Production.

Hãy đóng vai Code Reviewer và thực hiện Review toàn bộ source code.

---

## Nhiệm vụ

### 1. Phân tích mã nguồn

Chỉ ra:

- Code Smell
- Technical Debt
- Vi phạm nguyên lý SOLID
- Những điểm khó bảo trì
- Những đoạn code nên Refactor

---

### 2. Refactor

Thực hiện các cải tiến sau:

- Tách Validation ra khỏi Service
- Tạo lớp Validation riêng
- Thêm Global Exception Handler (@RestControllerAdvice)
- Sinh ErrorResponse DTO
- Bổ sung Logging bằng SLF4J
- Bổ sung JavaDoc
- Comment tiếng Việt tại các đoạn xử lý quan trọng

---

### 3. Improvement Summary

Lập bảng so sánh:

- Trước Refactor
- Sau Refactor
- Lợi ích đạt được

---

## Định dạng đầu ra

1. Code Review
2. Source Code sau Refactor
3. Improvement Summary