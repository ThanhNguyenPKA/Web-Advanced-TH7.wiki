# User story 11: CRUD

## 1. Requirements

Hiểu về giao thức **Hyper Text Transfer Protocol (HTTPs)** bao gồm:

- **Request (Yêu cầu)**
- **Response (Phản hồi)**

---

## 2. Introduction
<img width="927" height="597" alt="image" src="https://github.com/user-attachments/assets/9f124b19-f749-4076-8c91-83ef90c0592b" />

### 2.1. Client-Server Architecture

Trong kiến trúc Client-Server, **Client** gửi yêu cầu (Request) đến **Server** để yêu cầu dữ liệu hoặc hành động.  
**Server** tiếp nhận, xử lý, sau đó trả lại **Response** chứa thông tin hoặc kết quả.

---

## 3. HTTP REQUEST

### 3.1. GET Request

Client gửi yêu cầu đến Server để **nhận dữ liệu** (READ).  

#### 🔹 Ví dụ: Phương thức READ (GET)

**Controller**

```php
class CupController extends Controller
{
    public function displayCup()
    {
        $cups = Cup::All();
        return view('Cup', compact('cups'));
    }
}
```

**Route**

```php
Route::get('/cup', 'App\Http\Controllers\CupController@displayCup');
```

---

### 3.2. GET Request (Edit Data)

Client gửi yêu cầu để **lấy thông tin một bản ghi cụ thể** nhằm chỉnh sửa.

**Controller**

```php
class CupController extends Controller
{
    public function editCup(Request $request)
    {
        $id = $request->id;
        echo $id;
        $cup = Cup::findOrFail($id);
        return View('EditCup', compact('cup'));
    }
}
```

**Route**

```php
Route::get('/editCup/{id}', 'App\Http\Controllers\CupController@editCup');
```

---

### 3.3. POST Request

Client gửi dữ liệu lên Server để **tạo mới hoặc cập nhật** (CREATE hoặc UPDATE).

#### 🔹 Ví dụ: POST Request để SAVE dữ liệu

**Controller**

```php
class CupController extends Controller
{
    public function saveCup(Request $request)
    {
        $id = $request->input('id');
        $name = $request->input('name');
        $describe = $request->input('describe');

        $cup = Cup::findOrFail($id);

        $cup = Cup::where('id', $id)->get();

        $cup->toQuery()->update([
            'name' => $name,
            'describe' => $describe,
        ]);

        $cups = Cup::All();
        return view('Cup', compact('cups'));
    }
}
```

**Route**

```php
Route::post('/saveCup', 'App\Http\Controllers\CupController@saveCup');
```

---

## 4. HTTP RESPONSE

Khi Server xử lý xong yêu cầu, nó gửi lại một **Response** cho Client, bao gồm:

- **HTTP Status Code** (ví dụ: 200 OK, 404 Not Found, 500 Internal Server Error)
- **Data** hoặc thông báo phản hồi

Ví dụ:  
Sau khi thực hiện thành công một yêu cầu `GET`, Server có thể trả về **200 OK** cùng dữ liệu danh sách Cup.

---

## 5. Tổng kết CRUD

| Phương thức | Mục đích | Loại Request | Mô tả ngắn |
|--------------|-----------|----------------|-------------|
| **CREATE** | Thêm dữ liệu mới | POST | Gửi dữ liệu từ Client lên Server |
| **READ** | Lấy dữ liệu | GET | Truy vấn dữ liệu từ Server |
| **UPDATE** | Cập nhật dữ liệu | POST / PUT | Gửi dữ liệu mới thay thế dữ liệu cũ |
| **DELETE** | Xóa dữ liệu | DELETE | Gửi yêu cầu xóa bản ghi |

---

## 6. Ghi chú

- Laravel giúp định nghĩa **Route** và **Controller** rõ ràng cho từng hành động CRUD.  
- Khi thử nghiệm, có thể sử dụng **Postman** hoặc **cURL** để gửi các request GET, POST, PUT, DELETE.  
- Tất cả các hàm trong Controller cần xử lý dữ liệu cẩn thận, bao gồm:
  - Kiểm tra `id` tồn tại (`findOrFail`)
  - Xác thực dữ liệu đầu vào (`Request Validation`)
  - Phản hồi đúng chuẩn (`return view()`, `return response()->json()`, v.v.)

# User Stories 12: Authencation
- Sử dụng Authentication Breeze
## Requirement (Yêu cầu)

- Node  
- Brew  
- NPM  
- Breeze  

*(Để cài Node sử dụng Brew. Để cài NPM thì cần Node. Để cài Authentication Breeze thì cần NPM.)*

---
## STEP 1: Brew Installation  
(Cài đặt brew để cài đặt NODE)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Chạy các lệnh sau:

```bash
echo >> /home/vscode/.bashrc
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> /home/vscode/.bashrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
sudo apt-get install build-essential
```

---

## STEP 2: Node  

(Cài đặt Node trước khi cài NPM)

```bash
brew install node
```

---

## STEP 3: NPM Installation  
(Cài đặt NPM để cài các thư viện phần mềm khác)

### install npm

```bash
curl -k -O -L https://npmjs.org/install.sh | sh
```

## STEP 4: Install Package (Cài đặt các gói phần mềm khác), ví dụ BREEZE

### BREEZE Installation

#### Use (sử dụng) Composer Install

```bash
composer require laravel/breeze --dev
```

Cài Breeze (tùy phiên bản, dùng `php artisan list` để xem lệnh khả dụng):

```bash
php artisan breeze:install
```
## Remove Package (Gỡ gói)

Để gỡ ứng dụng (nếu không muốn cài nữa):

### Use (sử dụng) Composer Remove

```bash
composer remove vendor/package
```

**Ví dụ:**

```bash
composer remove laravel/breeze --dev
```

---

## Build assets  

```bash
npm run build
```
## Result (Kết quả)
- Đăng ký: 
<img width="1473" height="564" alt="image" src="https://github.com/user-attachments/assets/467f4098-d3bf-414e-9477-08f1aefcefec" />

- Đăng nhập:
<img width="1504" height="407" alt="image" src="https://github.com/user-attachments/assets/c998be0f-ffe2-485a-b8f3-f2f820b63507" />


