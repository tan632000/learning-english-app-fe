# 🔐 User Story: Login Page

## 1. Mục tiêu
Là người dùng, tôi muốn đăng nhập vào hệ thống học tiếng Anh bằng email/password hoặc Google để truy cập khóa học.

## 2. API Backend
`POST /api/auth/login`  
`POST /api/auth/google`

## 3. Thành phần UI
- Form:
  - Email (input)
  - Password (input, type=password)
  - Remember me (checkbox)
  - Login button
  - Login with Google (button)
- Link: “Quên mật khẩu?”, “Đăng ký tài khoản mới”

## 4. Hành vi
- Nhập form hợp lệ → gọi API login → lưu token → chuyển `/dashboard`
- Sai thông tin → hiển thị thông báo lỗi
- Click Google → mở popup OAuth

## 5. UX/UI Note
- Giao diện giữa màn hình, card bo tròn, shadow nhẹ
- Sử dụng `Naive UI` hoặc `Vuetify`
- Màu chủ đạo xanh dương (#1976d2)
- Loading spinner trong nút khi đang đăng nhập
