# Xây dựng ứng dụng web với Laravel

## Mục lục (phần 2)

* **2.5 Middleware**
* **2.6 Authentication**
* **2.7 Blade template**

---

# 2.5 Middleware

**Định nghĩa:** Middleware là lớp đứng giữa HTTP request và application — nó xử lý yêu cầu trước (và/hoặc sau) khi request đi vào controller hoặc trả response về client. Middleware thường dùng để kiểm tra xác thực, phân quyền, log, xử lý CORS, throttle, v.v.

**Các loại middleware:**

* **Global middleware:** áp dụng cho mọi request (đăng ký trong `app/Http/Kernel.php` trong `$middleware`).
* **Route middleware (tùy chọn):** gắn cho route hoặc nhóm route (đăng ký trong `$routeMiddleware`).
* **Middleware nhóm:** nhóm middleware sẵn có như `web`, `api`.

**Tạo middleware:**

```bash
php artisan make:middleware CheckRole
```

Ví dụ `app/Http/Middleware/CheckRole.php`:

```php
namespace App\Http\Middleware;
use Closure;
use Illuminate\Http\Request;

class CheckRole
{
    public function handle(Request $request, Closure $next, $role)
    {
        $user = $request->user();
        if (! $user || $user->role !== $role) {
            abort(403, 'Không có quyền truy cập.');
        }
        return $next($request);
    }
}
```

**Đăng ký middleware route:**
Trong `app/Http/Kernel.php`:

```php
protected $routeMiddleware = [
    // ...
    'role' => \App\Http\Middleware\CheckRole::class,
];
```

**Sử dụng middleware cho route:**

```php
Route::get('/admin', function () {
    // ...
})->middleware('role:admin');
```

**Middleware có thể trả response trước khi vào controller:**

* Kiểm tra token, IP block, maintenance mode, validate header.
* Có thể modificy request (ví dụ thêm thuộc tính) rồi gọi `$next($request)`.

**Middleware sau controller (post-processing):**

```php
$response = $next($request);
// thao tác với $response trước khi trả về
return $response;
```

**Middleware hữu ích sẵn có của Laravel:**

* `auth`, `guest`, `throttle`, `verified` (email), `auth.basic`, `bindings`, `can`.

**Best practices:**

* Viết middleware nhỏ, chuyên trách (single responsibility).
* Dùng middleware nhóm cho các route có đặc điểm chung (ví dụ `admin`, `api`).
* Tránh logic nghiệp vụ nặng nề trong middleware — chuyển vào service hoặc policy khi cần quyết định phức tạp.

---

# 2.6 Authentication

**Tổng quan:** Laravel cung cấp nhiều cách để triển khai authentication: từ hệ thống thủ công (Auth::attempt, guards) đến các giải pháp sẵn như Laravel Breeze, Jetstream, Fortify, hoặc `laravel/ui` cho scaffold truyền thống.

**Thành phần chính:**

* **Users table / model:** `App\Models\User` (mặc định có `Authenticatable`).
* **Guards:** xác định cách xác thực (session, token). Mặc định: `web` (session), `api` (token / sanctum).
* **Providers:** xác định nguồn user (Eloquent, database).
* **Passwords / Resets:** quản lý reset mật khẩu.

**Cấu hình:**
Tập trung trong `config/auth.php` (guards, providers).

**Xác thực thủ công (ví dụ login controller):**

```php
use Illuminate\Support\Facades\Auth;
use Illuminate\Http\Request;

public function login(Request $request)
{
    $credentials = $request->only('email', 'password');

    if (Auth::attempt($credentials, $request->filled('remember'))) {
        $request->session()->regenerate();
        return redirect()->intended('/dashboard');
    }

    return back()->withErrors([
        'email' => 'Thông tin không đúng.',
    ]);
}
```

**Đăng xuất:**

```php
Auth::logout();
$request->session()->invalidate();
$request->session()->regenerateToken();
```

**Auth scaffolding nhanh:**

* **Laravel Breeze:** lightweight, dùng Blade hoặc Inertia (React/Vue). Cài đặt: `composer require laravel/breeze --dev` rồi `php artisan breeze:install blade`.
* **Laravel Jetstream:** feature-rich (teams, API tokens) – phức tạp hơn.
* **Laravel Fortify:** backend authentication implementation (không render UI).
* **Laravel Sanctum / Passport:** cho API authentication (token / SPA).

**Middleware liên quan:** `auth` (bảo vệ route), `guest` (chỉ hiển thị cho khách), `verified` (bảo vệ route khi email đã verify).

**Remember me & session:**

* `Auth::attempt($credentials, true)` để bật "remember me".
* Quản lý session: timeout, driver (file, cookie, redis) trong `config/session.php`.

**Authorization (phân quyền) — nhanh khái quát:**

* **Gates:** logic phân quyền đơn giản (thường dùng closure hoặc class trong `AuthServiceProvider`).
* **Policies:** gắn với model, dùng để kiểm soát CRUD cho một model cụ thể (`php artisan make:policy PostPolicy --model=Post`).
* Dùng directive Blade: `@can('update', $post)` ... `@endcan` hoặc `@cannot`.

**Security tips:**

* Luôn hash mật khẩu bằng `bcrypt` hoặc `Hash::make()` (Laravel xử lý mặc định khi dùng scaffold).
* Kích hoạt CSRF protection (mặc định middleware `web` đã bật `VerifyCsrfToken`).
* Sử dụng rate-limiting (`throttle`) cho login endpoints.
* Giới hạn thử password bằng Laravel Fortify/Throttle.

---

# 2.7 Blade template

**Định nghĩa:** Blade là engine template của Laravel, cho phép viết view với cú pháp nhẹ, hỗ trợ inheritance, components, directive, control structures, và escape output.

**Tập tin:** `.blade.php` (thường lưu trong `resources/views`).

**Layout & kế thừa (Inheritance):**
`resources/views/layouts/app.blade.php`:

```blade
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <title>@yield('title', 'My App')</title>
</head>
<body>
    <header>@include('partials.header')</header>

    <div class="container">
        @yield('content')
    </div>

    <footer>@include('partials.footer')</footer>
</body>
</html>
```

Trong view con:

```blade
@extends('layouts.app')

@section('title', 'Trang chủ')

@section('content')
    <h1>Chào mừng</h1>
@endsection
```

**Directives cơ bản:**

* `@if`, `@elseif`, `@else`, `@endif`
* `@foreach`, `@for`, `@while`, `@endforeach`, `@endfor`, `@endwhile`
* `@isset`, `@empty`
* `@include('view.name')` — chèn partial
* `@yield`, `@section`, `@show`
* `@csrf`, `@method('PUT')` — hỗ trợ form
* `@auth`, `@guest` — kiểm tra authentication

**Echo & escaping:**

* `{{ $var }}` — escape HTML (an toàn)
* `{!! $html !!}` — không escape (cẩn trọng với XSS)

**Component & Slot (Blade component):**
Tạo component: `php artisan make:component Alert` -> class `App\View\Components\Alert` và view `resources/views/components/alert.blade.php`.
Sử dụng:

```blade
<x-alert type="danger">
    Nội dung cảnh báo
</x-alert>
```

Trong `alert.blade.php`:

```blade
<div class="alert alert-{{ $type }}">{{ $slot }}</div>
```

**Include và View Composers:**

* `@include` để tái sử dụng partial.
* View composers (`View::composer`) để truyền data cho nhiều view cùng lúc.

**Stacks (push / stack):**
Dùng để thêm script hoặc style từ view con vào layout:
Trong layout:

```blade
@stack('scripts')
```

Trong view con:

```blade
@push('scripts')
<script src="..."></script>
@endpush
```

**Localization trong Blade:**

* `{{ __('messages.welcome') }}` hoặc `@lang('messages.welcome')`.

**Caching view:**

* Laravel tự động cache các view đã biên dịch vào `storage/framework/views`.

**Best practices với Blade:**

* Tránh nhiều logic phức tạp trong view — đặt logic vào controller hoặc view model.
* Tận dụng components và partials để tái sử dụng.
* Luôn escape output trừ khi chắc chắn an toàn.
* Dùng View Composers để truyền dữ liệu chung (ví dụ menu, user info).

---

## Tài liệu tham khảo / bước tiếp theo

* Đọc thêm trong tài liệu chính thức: *Laravel Docs* (Middleware, Authentication, Blade).
* Thực hành: tạo project nhỏ triển khai auth + middleware cho phân quyền, và thiết kế layout Blade dùng components.

*End of 2.5 — 2.7*
