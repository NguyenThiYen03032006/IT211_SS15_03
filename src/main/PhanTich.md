Phần 1 - Phân tích logic

Khi truy cập vào đường dẫn /products, người dùng vẫn có thể xem được danh sách sản phẩm mà không cần đăng nhập vì ứng dụng hiện tại chưa được tích hợp Spring Security.

Trong Spring Boot, nếu project không bổ sung dependency:

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

thì framework sẽ không tạo bất kỳ cơ chế xác thực (Authentication) hay phân quyền (Authorization) nào. Mọi request gửi đến ứng dụng sẽ được chuyển trực tiếp đến Controller tương ứng để xử lý.

Quy trình xử lý hiện tại diễn ra như sau:

Người dùng gửi request đến /products.
Spring Boot tìm thấy endpoint:
@GetMapping("/products")
public List<String> getAllProducts() {
return Arrays.asList(
"Laptop Thinkpad",
"Mouse Logitech",
"Keyboard Akko"
);
}
Request được chuyển trực tiếp vào phương thức getAllProducts().
Controller trả về danh sách sản phẩm.
Kết quả được gửi lại cho người dùng mà không có bất kỳ bước kiểm tra đăng nhập nào.

Nguyên nhân gốc rễ là ứng dụng chưa có Spring Security nên không tồn tại Security Filter Chain để chặn và kiểm tra quyền truy cập trước khi request đến Controller. Vì vậy tất cả endpoint đều đang ở trạng thái công khai (public), bao gồm cả /products.

Điều này tạo ra lỗ hổng bảo mật vì bất kỳ ai biết URL đều có thể truy cập và xem dữ liệu sản phẩm mà không cần xác thực danh tính.