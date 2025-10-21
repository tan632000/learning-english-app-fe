# 📝 User Story: Register Page

## 1. Mục tiêu
Người dùng muốn tạo tài khoản học tiếng Anh mới.

## 2. API
`POST /api/auth/register`

## 3. UI
- Form:
  - Tên
  - Email
  - Mật khẩu
  - Xác nhận mật khẩu
  - Nút “Đăng ký”
- Link: “Đã có tài khoản? Đăng nhập ngay”

## 4. Hành vi
- Validate form → gọi API → hiển thị success → chuyển login
- Lỗi → alert

## 5. UX/UI Note
- Form gọn gàng, có stepper nhẹ
- Hiệu ứng hover tinh tế
