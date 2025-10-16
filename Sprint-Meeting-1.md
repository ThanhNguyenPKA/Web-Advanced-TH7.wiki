# User Story 1
# PHP
## Khái niệm PHP
**PHP** (*PHP: Hypertext Preprocessor*) là **ngôn ngữ lập trình kịch bản phía máy chủ (server-side scripting language)**, được dùng chủ yếu để **phát triển các trang web động**.

- PHP có thể **nhúng trực tiếp vào HTML**.  
- Khi người dùng truy cập, **máy chủ xử lý mã PHP trước**, sau đó gửi **HTML kết quả** về trình duyệt.
```php
<?php
    // code
?>
```
- Cú pháp kết hợp giữa PHP và HTML
```php
<!DOCTYPE html>
<html>
<body>

<?php
echo "Hello World!";
?>

</body>
</html>
```
Kết quả hiển thị trên trình duyệt:  
```
Hello World!
```



## Cú pháp PHP cơ bản

### Cấu trúc mã PHP
```php
<?php
// Mã PHP được viết ở đây
?>
```

### Xuất dữ liệu ra màn hình
```php
<?php
echo "Xin chào thế giới!";
print "Học PHP thật thú vị!";
?>
```

### Biến trong PHP
- Bắt đầu bằng ký hiệu `$`
- Không cần khai báo kiểu
- Phân biệt chữ hoa – thường

```php
<?php
$name = "Alex";
$age = 20;
echo "Tôi là $name, năm nay $age tuổi.";
?>
```

---

## Các kiểu dữ liệu trong PHP

| Kiểu dữ liệu | Ví dụ | Mô tả |
|---------------|--------|-------|
| **String (chuỗi)** | `"Xin chào"` | Dãy ký tự |
| **Integer (số nguyên)** | `10`, `-5` | Số nguyên |
| **Float (số thực)** | `10.5`, `-3.14` | Số thập phân |
| **Boolean** | `true`, `false` | Đúng hoặc sai |
| **Array (mảng)** | `array(1, 2, 3)` | Tập hợp nhiều giá trị |
| **Object** | `new ClassName()` | Đối tượng hướng đối tượng |
| **NULL** | `NULL` | Không có giá trị |

**Ví dụ:**
```php
<?php
$name = "PHP";
$version = 8.2;
$isEasy = true;
$languages = array("HTML", "CSS", "PHP");

echo $languages[2]; // Kết quả: PHP
?>
```

---

## Vòng lặp trong PHP

### **for**
```php
for ($i = 1; $i <= 5; $i++) {
    echo "Lần thứ $i <br>";
}
```

### **while**
```php
$i = 1;
while ($i <= 5) {
    echo "Lần thứ $i <br>";
    $i++;
}
```

### **do...while**
```php
$i = 1;
do {
    echo "Lần thứ $i <br>";
    $i++;
} while ($i <= 5);
```

### **foreach** (duyệt mảng)
```php
$fruits = array("Táo", "Cam", "Chuối");
foreach ($fruits as $fruit) {
    echo "$fruit <br>";
}
```

---

## PHP trong phát triển web

PHP là nền tảng phổ biến để xây dựng **trang web động và ứng dụng web**.

| Ứng dụng | Mô tả |
|-----------|--------|
| **Xử lý form** | Gửi và nhận dữ liệu từ người dùng (đăng ký, đăng nhập, bình luận, v.v.) |
| **Kết nối cơ sở dữ liệu** | Giao tiếp với MySQL, hiển thị dữ liệu động |
| **Quản lý session/cookie** | Duy trì trạng thái người dùng |
| **Tạo API** | Cung cấp dữ liệu cho ứng dụng khác |
| **Xây dựng CMS** | WordPress, Drupal, Joomla... đều viết bằng PHP |

### Ví dụ: Form xử lý bằng PHP
**File: `index.html`**
```html
<form method="POST" action="welcome.php">
  Tên: <input type="text" name="name">
  <input type="submit" value="Gửi">
</form>
```

**File: `welcome.php`**
```php
<?php
echo "Xin chào, " . $_POST["name"];
?>
```

# User Story 2
# Lavarel
## Laravel là gì?
**Laravel** là một **framework PHP mã nguồn mở**, sử dụng mô hình **MVC (Model - View - Controller)**, giúp phát triển **ứng dụng web nhanh, gọn và dễ bảo trì**.  
Được Taylor Otwell phát triển, Laravel hướng tới việc **đơn giản hóa lập trình web** với cú pháp **thanh thoát và dễ đọc**.

---

## Các tính năng nổi bật của Laravel
- **Routing linh hoạt:** Dễ dàng định nghĩa và quản lý đường dẫn.  
- **Blade Template Engine:** Cho phép viết giao diện HTML pha trộn PHP dễ dàng.  
- **Eloquent ORM:** Làm việc với cơ sở dữ liệu thông qua mô hình hướng đối tượng.  
- **Migration:** Quản lý phiên bản cơ sở dữ liệu dễ dàng.  
- **Authentication & Authorization:** Hỗ trợ sẵn hệ thống đăng nhập, phân quyền.  
- **Artisan CLI:** Công cụ dòng lệnh mạnh mẽ để tạo model, controller, migrate,...  
- **Middleware:** Kiểm soát truy cập và xử lý yêu cầu HTTP linh hoạt.  
- **API & RESTful Support:** Hỗ trợ tốt cho phát triển API.

---

## Lợi ích của Laravel
- **Tăng tốc phát triển:** Có sẵn nhiều công cụ và module tái sử dụng.  
- **Dễ bảo trì, mở rộng:** Cấu trúc chuẩn MVC.  
- **An toàn:** Bảo vệ khỏi SQL Injection, CSRF, XSS.  
- **Hiệu năng tốt, dễ tích hợp:** Làm việc dễ dàng với MySQL, Redis, Mail, Queue...  
- **Cộng đồng lớn:** Nhiều tài liệu, gói mở rộng, hỗ trợ phong phú.

---
