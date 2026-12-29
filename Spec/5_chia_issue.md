# Chia issue cho phần nền

*Đồ án môn Công nghệ Web — nhóm 4 người. Viết ngày 29/12/2026, dựa trên `1_tinh_nang.md` và `4_wireframe_phan_nen.md`.*

> **Cách đọc:** mỗi feature là một **issue cha**, mỗi phần việc là một **sub-issue**. Chưa tạo issue nào trên GitHub, đợi nhóm họp đồng ý rồi mới tạo. Những chỗ ghi *(đề xuất)* là chưa bàn với nhóm.

---

## Mục đích

Chia phần nền thành các feature theo chiều dọc: làm xong feature nào thì mở trình duyệt lên thấy được feature đó chạy. Riêng Khởi tạo database và Khung giao diện là phần chuẩn bị cho các feature sau.

## Các cách đã cân nhắc

- **Chia thành nhiều feature, mỗi feature là một issue cha (đã chọn).** Thấy được tiến độ từng feature, nhiều người làm song song được. Database và layout tách thành feature riêng vì mọi feature khác đều dùng.
- **Làm từng bước mỏng xuyên suốt:** đăng và đọc một bài đơn giản trước, rồi thêm dần ảnh, danh mục. Có blog chạy được sớm nhất, nhưng 4 người phải sửa chung nhiều file.
- **Giữ Phần nền là một issue cha duy nhất.** Đơn giản nhất, nhưng trên bảng chỉ thấy một thẻ lớn cho cả phần nền.

## Thứ tự làm

| Bước | Feature | Số sub-issue | Vì sao ở bước này |
|---|---|---|---|
| Đầu tiên | **Khởi tạo database** | 2 | Mọi feature có dữ liệu đều cần bảng và dữ liệu mẫu |
| Đầu tiên | **Khung giao diện** | 3 | Mọi trang đều cần khung và component dùng chung. Không dùng dữ liệu nên làm song song với Khởi tạo database |
| Tiếp theo | **Đọc bài** | 4 | Dùng dữ liệu mẫu, không phải chờ trang viết bài |
| Tiếp theo | **Đăng nhập admin** | 3 | Mở đường vào trang quản trị |
| Sau cùng | **Danh mục** | 6 | Cần trang quản trị. Riêng menu và trang danh mục chỉ cần Đọc bài |
| Sau cùng | **Viết và đăng bài** | 9 | Cần trang quản trị. Form viết bài dùng danh mục mẫu nên không phải chờ Danh mục |

Tổng cộng 6 issue cha, 27 sub-issue. Các feature trong cùng một bước làm song song được. Gắn cả 6 issue cha vào milestone "Xong phần nền" *(đề xuất)*.

## Danh sách sub-issue

Tiêu đề trên GitHub ghi theo dạng `Tên feature: phần việc`, ví dụ `Đọc bài: trang chi tiết bài`. Trong mỗi feature, làm từ trên xuống.

### Khởi tạo database

| Sub-issue | Gồm | Xong khi |
|---|---|---|
| khởi tạo bảng | Chốt tên bảng và tên cột trong `ERD.drawio`. Chuyển project sang MySQL. Tạo bảng danh mục và bài viết, thêm cột vai trò vào bảng `users`, làm model và quan hệ | Chạy migrate trên máy cả 4 người, mở DBeaver thấy đủ bảng |
| seed data | 1 tài khoản admin, 4 danh mục, 15 bài (12 đã đăng, 3 nháp) | Chạy seeder xong, mở DBeaver thấy đủ dữ liệu |

- Bảng bài viết gồm: tiêu đề, ảnh bìa, nội dung, trạng thái, ngày đăng, danh mục.
- Cột vai trò cần có ngay từ đầu, vì sau này người đọc đăng ký cũng nằm trong bảng `users`.
- 12 bài đã đăng để thử được phân trang, 3 bài nháp để kiểm tra người đọc không thấy bài nháp.
- Chỉ tạo bảng cho phần nền. Bảng của tính năng độc lập do tính năng đó tự tạo.

### Khung giao diện

| Sub-issue | Xong khi |
|---|---|
| cài jQuery, khung trang người đọc | Mở trang thấy nav và footer |
| khung trang quản trị | Mở trang thấy thanh bên admin |
| component dùng chung | Có Nút, Ô nhập, Khung thông báo, Hộp thoại, Khối trống |

- Lúc đầu nav chỉ có tên blog, thanh bên chỉ có "Xem blog". Các mục Bài viết, Danh mục, Đăng xuất do từng feature tự thêm khi làm xong.

### Đọc bài

Bản vẽ Figma: Trang chủ, Trang chủ – chưa có bài, Chi tiết bài, Không tìm thấy trang.

| Sub-issue | Xong khi |
|---|---|
| trang chủ hiện danh sách bài | Chỉ thấy bài đã đăng, bài mới nhất ở trên |
| phân trang và trang chủ trống | Mỗi trang 10 bài. Chưa có bài thì hiện Khối trống |
| trang chi tiết bài | Bấm vào bài thì đọc được, tiêu đề phụ, danh sách, link trong nội dung hiện đúng định dạng |
| trang không tìm thấy | Mở bài nháp hoặc bài không tồn tại đều ra trang này |

- Tailwind xoá kiểu mặc định của tiêu đề và danh sách, nên trang chi tiết bài phải tự định dạng phần nội dung.

### Đăng nhập admin

Bản vẽ Figma: Đăng nhập, Đăng nhập – báo lỗi.

| Sub-issue | Xong khi |
|---|---|
| trang đăng nhập | Đúng thì vào trang quản trị, sai thì báo lỗi |
| chặn người không phải admin | Không vào được trang quản trị bằng cách gõ link |
| đăng xuất | Bấm Đăng xuất thì về trang đăng nhập |

### Danh mục

Bản vẽ Figma: cả 7 frame của section Admin – Danh mục, cùng Trang danh mục và Trang danh mục – chưa có bài.

| Sub-issue | Xong khi |
|---|---|
| data model | Tên không trùng, đếm được số bài, không cho xoá khi còn bài *(đề xuất)* |
| danh sách trong trang quản trị | Thấy tên và số bài của từng danh mục |
| thêm bằng AJAX | Danh mục mới hiện ngay. Để trống hoặc trùng tên thì báo lỗi |
| sửa bằng AJAX | Đổi tên trong hộp thoại, không tải lại trang |
| xoá bằng AJAX | Có hỏi xác nhận. Còn bài thì báo không xoá được |
| menu và trang danh mục | Người đọc bấm danh mục trên nav thì thấy bài của danh mục đó |

### Viết và đăng bài

Bản vẽ Figma: cả 7 frame của section Admin – Bài viết.

| Sub-issue | Xong khi |
|---|---|
| data model | Có quy tắc Nháp / Đã đăng, ghi ngày đăng khi bấm đăng, chỗ lưu ảnh bìa và ảnh trong bài |
| danh sách bài trong trang quản trị | Thấy mọi bài kèm trạng thái và ngày đăng |
| viết bài và lưu nháp | Bài lưu được nhưng chưa hiện ở trang chủ. Thiếu tiêu đề hoặc danh mục thì báo lỗi |
| đăng bài | Bài hiện ở trang chủ |
| soạn nội dung có định dạng | Dùng được đậm, nghiêng, tiêu đề, danh sách, link |
| ảnh bìa | Ảnh hiện ở trang chủ và trang chi tiết bài |
| chèn ảnh vào nội dung | Ảnh hiện đúng chỗ trong bài |
| sửa bài | Form điền sẵn nội dung cũ, lưu xong thấy thay đổi |
| xoá bài | Có hỏi xác nhận. Xoá xong thì bài mất khỏi trang chủ |

- Đây là feature nặng nhất, nên giao cho hai người *(đề xuất)*.

## Component làm ở đâu

Giao diện làm theo Blade component. Component nào nhiều feature dùng thì làm ở Khung giao diện. Component chỉ thuộc về một feature thì feature đó tự làm, các feature sau gọi lại.

| Feature | Component |
|---|---|
| Khung giao diện | Nav người đọc, Footer, Thanh bên admin, Nút, Ô nhập, Khung thông báo, Hộp thoại, Khối trống |
| Đọc bài | Dòng bài, Nhãn danh mục |
| Viết và đăng bài | Nhãn trạng thái, Trình soạn bài |

- Phân trang dùng mẫu có sẵn của Laravel, mẫu này đã viết bằng Tailwind.

## Tính năng độc lập

Mỗi tính năng độc lập chỉ tạo issue cha. Khi nhóm chọn làm tính năng nào thì mới chia sub-issue cho tính năng đó. Tính năng nào có lưu dữ liệu thì sub-issue đầu tiên là database.

Thứ tự *(đề xuất)*:

| Đợt | Tính năng |
|---|---|
| Đầu | Tài khoản người đọc, Like, Thẻ, Tìm kiếm, Lượt xem |
| Giữa | Bình luận, Theo dõi và nhận thông báo, Bài đề xuất, Bài nổi bật, Chia sẻ, Trang tác giả, Hẹn giờ đăng bài |
| Cuối | Donate, Quảng cáo, Báo cáo, Tìm kiếm theo ý nghĩa |

Sprint cuối trên bảng kết thúc ngày 13/01/2027, nên sau phần nền ưu tiên Tài khoản người đọc, Bình luận, Like và Tìm kiếm *(đề xuất)*. Các tính năng còn lại để `Làm nếu kịp`.
