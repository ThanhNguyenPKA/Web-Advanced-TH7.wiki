# User Story 14: Phát triển Resfful API trong Laravel

## Miêu tả (What is it?)
Phát triển RESTful API trong Laravel là quá trình xây dựng các giao diện lập trình ứng dụng (API) tuân theo nguyên tắc của kiến trúc REST (Representational State Transfer) bằng cách sử dụng framework Laravel. Dưới đây là một số điểm chính:

RESTful API: Là một kiểu API cho phép các ứng dụng giao tiếp với nhau qua HTTP, sử dụng các phương thức như GET, POST, PUT, DELETE để thực hiện các thao tác trên tài nguyên.

Laravel: Là một framework PHP mạnh mẽ, cung cấp nhiều công cụ và tính năng giúp việc phát triển API trở nên dễ dàng hơn, như routing, middleware, và Eloquent ORM.

Các bước phát triển:

Tạo Routes: Định nghĩa các đường dẫn cho API trong file routes/api.php.

Controllers: Tạo các controller để xử lý logic cho các yêu cầu API.

Models: Sử dụng Eloquent để tương tác với cơ sở dữ liệu.

Middleware: Bảo mật API bằng cách sử dụng middleware để xác thực và phân quyền người dùng.

Response: Trả về dữ liệu dưới dạng JSON cho các yêu cầu từ client.

## Code

## Demo (Screenshot)

# User Story 15: API Controller

## Miêu tả (What is it?)
API Controller trong Laravel là một lớp (class) chịu trách nhiệm xử lý các yêu cầu từ client đến API. Nó giúp tổ chức mã nguồn và tách biệt logic xử lý cho từng loại yêu cầu. Dưới đây là một số điểm chính về API Controller:

Chức năng: API Controller nhận các yêu cầu HTTP (như GET, POST, PUT, DELETE) và thực hiện các thao tác tương ứng, như truy xuất dữ liệu, tạo mới, cập nhật hoặc xóa tài nguyên.

Cấu trúc: Thông thường, một API Controller sẽ chứa nhiều phương thức (method) tương ứng với các hành động khác nhau. Ví dụ:

index(): Lấy danh sách tài nguyên.

show($id): Lấy thông tin chi tiết của một tài nguyên cụ thể.

store(Request $request): Tạo mới một tài nguyên.

update(Request $request, $id): Cập nhật một tài nguyên.

destroy($id): Xóa một tài nguyên.

Tạo API Controller: Bạn có thể tạo một API Controller bằng cách sử dụng lệnh Artisan trong Laravel:

php artisan make:controller Api/YourControllerName

Routing: Các route trong file routes/api.php sẽ được liên kết với các phương thức trong API Controller để xử lý các yêu cầu.

## Code

## Demo (Screenshot)