# User Stories 5: Routing
- Routing trong Laravel là quá trình xác định các đường dẫn (URL) mà ứng dụng xử lý, ánh xạ chúng đến các hàm hoặc controller cụ thể. Nó cho phép định nghĩa cách mà các yêu cầu HTTP được xử lý và trả về phản hồi cho người dùng.
Code ví dụ:

```
Route::get('/products',[ProductController::class,'index'])->name('products.index');
```
- Ví dụ: 
<img width="1302" height="49" alt="image" src="https://github.com/user-attachments/assets/d608964b-15bf-4eb7-9abd-c203984da777" />

# User Stories 6
- Controllers trong Laravel là các lớp PHP chịu trách nhiệm xử lý các yêu cầu HTTP và trả về phản hồi. Chúng giúp tổ chức mã nguồn bằng cách nhóm các phương thức liên quan đến một chức năng cụ thể, cho phép dễ dàng quản lý và bảo trì ứng dụng. Controllers thường được sử dụng để xử lý logic nghiệp vụ và tương tác với mô hình dữ liệu.
- Code ví dụ: 


# User Stories 7
Views trong Laravel là các tệp giao diện người dùng (thường là tệp Blade) dùng để hiển thị dữ liệu cho người dùng. Chúng tách biệt phần giao diện với logic ứng dụng, cho phép dễ dàng tạo và quản lý giao diện web. Views nhận dữ liệu từ controllers và hiển thị chúng dưới dạng HTML.


