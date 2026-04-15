# PHẦN 1 – PHÂN TÍCH & ĐỀ XUẤT GIẢI PHÁP

## 1. Input / Output

Input:

- username (String)
- password (String)
- confirmPassword (String)

Các trường hợp có thể xảy ra:

- password = null
- confirmPassword = null
- password rỗng
- password ≠ confirmPassword
- password = confirmPassword

Output:

- Valid: hai password khớp nhau
- Invalid: trả về lỗi validation

## 2. Bản chất bài toán

Đây là bài toán cross-field validation:

- Không thể dùng annotation đơn field (@NotBlank, @Size)
- Vì cần so sánh 2 field trong cùng một object DTO

## 3. Giải pháp 1 – Xử lý thủ công (Controller/Service)

if (password == null || confirmPassword == null || !password.equals(confirmPassword)) {
throw new RuntimeException("Password không khớp");
}

Nhược điểm:

- Logic nằm trong Controller/Service (vi phạm Clean Code)
- Không tái sử dụng
- Dễ quên validate ở endpoint khác
- Khó maintain khi hệ thống lớn

## 4. Giải pháp 2 – Custom Class-Level Validation

Tạo annotation gắn trên class DTO:

@PasswordMatches
public class RegisterDto {
private String username;
private String password;
private String confirmPassword;
}

Ưu điểm:

- Tách biệt logic validation khỏi business logic
- Tái sử dụng cho nhiều form (register, reset password, change password)
- Chuẩn Bean Validation
- Dễ mở rộng hệ thống

## 5. Bẫy NullPointerException

Nếu viết:
password.equals(confirmPassword)

→ dễ gây NullPointerException khi password = null

Cách đúng:
Objects.equals(password, confirmPassword)

---

# PHẦN 2 – SO SÁNH & LỰA CHỌN

| Tiêu chí               | Controller/Service (if-else) | Custom Class-Level Validation |
|------------------------|------------------------------|-------------------------------|
| Boilerplate code       | Nhiều                        | Ít                            |
| Tái sử dụng            | Không                        | Có                            |
| Separation of Concerns | Kém                          | Tốt                           |
| Khả năng mở rộng       | Thấp                         | Cao                           |
| An toàn NPE            | Thủ công                     | Chuẩn framework               |
| Clean Code             | Không đạt                    | Đạt                           |

## KẾT LUẬN

Giải pháp tối ưu: Custom Class-Level Validation

Lý do:

- Đúng chuẩn Bean Validation
- Tách biệt logic validation khỏi Controller
- Tái sử dụng cho nhiều form
- Tránh lỗi NPE
- Dễ maintain và mở rộng hệ thống