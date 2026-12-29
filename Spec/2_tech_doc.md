# Công nghệ

*Đồ án môn Công nghệ Web — nhóm 4 người. Viết ngày 10/12/2026, chốt ngày 15/12/2026, cập nhật ngày 29/12/2026.*

| Phần | Chọn |
|---|---|
| Ngôn ngữ phía server | PHP 8.5 (theo yêu cầu của thầy), cài cùng Composer |
| Framework | Laravel 13 |
| Giao diện (CSS) | Tailwind 4 |
| Thư viện JavaScript | jQuery 4 (theo yêu cầu của thầy) |
| Gửi và nhận dữ liệu không tải lại trang | AJAX (theo yêu cầu của thầy) |
| CSDL | MySQL |
| Quản lý CSDL | DBeaver |

## Hướng dẫn cài đặt

- PHP, Composer, Laravel: https://laravel.com/php/docs/installation
- MySQL: https://dev.mysql.com/downloads/mysql/
- DBeaver: https://dbeaver.io/download/
- Node.js (để build giao diện): https://nodejs.org

## Tạo database trên máy mình

1. Cài MySQL và bật lên.
2. Chép file `.env.example` thành `.env`, điền mật khẩu MySQL của máy mình vào `DB_PASSWORD`. Mật khẩu có ký tự đặc biệt như `#` hoặc dấu cách thì đặt trong dấu nháy đơn, ví dụ `DB_PASSWORD='Ab#12'`. Ai đã có `.env` từ trước thì sửa các dòng `DB_*` cho giống `.env.example`.
3. Mới kéo project về lần đầu thì chạy `composer run setup`. Lệnh này tự tạo database `nhom8_blog` và các bảng.
4. Đã cài project từ trước thì chỉ cần chạy `php artisan migrate`. Khi được hỏi có tạo database không thì chọn Yes.
5. Mở DBeaver, kết nối tới `localhost:3306`, database `nhom8_blog`, kiểm tra có bảng `users`, `categories`, `posts`. Nếu DBeaver báo "Public Key Retrieval is not allowed" thì vào Driver properties, đặt `allowPublicKeyRetrieval` thành `true`.

Mỗi lần kéo code mới có thêm file trong `database/migrations` thì chạy lại `php artisan migrate`.
