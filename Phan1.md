# Phần 1 - Phân tích logic

## Tại sao tài khoản `user` vẫn có thể truy cập `/admin/orders`?

Mặc dù ứng dụng đã được tích hợp Spring Security, cấu hình hiện tại chỉ kiểm tra xem người dùng đã đăng nhập hay chưa mà chưa kiểm tra vai trò (Role) của người dùng.

Cấu hình hiện tại:

```java
.authorizeHttpRequests(authorize -> authorize
    .requestMatchers("/").permitAll()
    .anyRequest().authenticated()
)
```

### Phân tích hoạt động

* `requestMatchers("/")` cho phép tất cả người dùng truy cập vào trang chủ mà không cần đăng nhập.
* `anyRequest().authenticated()` yêu cầu mọi request còn lại phải được xác thực (đăng nhập thành công).

Điều này có nghĩa là sau khi người dùng đăng nhập thành công, Spring Security chỉ kiểm tra trạng thái xác thực (`authenticated`) mà không kiểm tra người dùng đó có quyền gì.

Ví dụ:

| Username | Role  |
| -------- | ----- |
| user     | USER  |
| admin    | ADMIN |

Khi tài khoản `user` đăng nhập thành công, hệ thống xác định người dùng đã được xác thực hợp lệ nên cho phép truy cập tất cả các URL thuộc phạm vi của `anyRequest().authenticated()`, bao gồm:

* `/user/profile`
* `/admin/orders`

Do cấu hình hiện tại không có quy tắc:

```java
.requestMatchers("/admin/**").hasRole("ADMIN")
```

nên Spring Security không thực hiện kiểm tra vai trò ADMIN đối với các đường dẫn quản trị.

### Nguyên nhân gốc rễ

Nguyên nhân của lỗ hổng bảo mật là:

1. Chưa cấu hình phân quyền theo vai trò (Role-Based Authorization).
2. Chỉ sử dụng `authenticated()` để kiểm tra đăng nhập.
3. Không có quy tắc bảo vệ riêng cho các URL `/admin/**`.
4. Mọi người dùng đã đăng nhập đều được phép truy cập các tài nguyên quản trị.

### Hậu quả

Điều này dẫn đến nguy cơ người dùng thông thường có thể:

* Truy cập các chức năng quản trị hệ thống.
* Xem dữ liệu nhạy cảm của doanh nghiệp.
* Thực hiện các thao tác quản lý ngoài phạm vi được cấp quyền.

### Kết luận

Để đảm bảo đúng yêu cầu nghiệp vụ, cần bổ sung quy tắc phân quyền cho các URL `/admin/**` bằng `hasRole("ADMIN")`, đồng thời giữ nguyên quyền truy cập công khai cho `/` và `/public/**`, còn các đường dẫn khác chỉ yêu cầu người dùng đã xác thực.
