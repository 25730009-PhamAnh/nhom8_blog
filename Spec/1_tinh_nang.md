# Tính năng blog cá nhân

*Đồ án môn Công nghệ Web — nhóm 4 người. Viết ngày 10/12/2026, tổng hợp từ `0_brainstorming.md`.*

> **Cách đọc:** blog chỉ có **một tác giả**. Tính năng chia làm hai phần:
>
> - **Phần nền**: mức tối thiểu để dựng được một blog cá nhân đơn giản nhất. Phần này phải làm trước.
> - **Tính năng độc lập**: gắn thêm vào phần nền, mỗi tính năng làm riêng được, nhiều người làm song song được. Nếu một tính năng phải chờ tính năng khác thì có ghi **Cần có trước**.
>
> Những chỗ ghi *(đề xuất)* là chưa bàn với nhóm.

---

## Người dùng

- **Khách**: chưa đăng nhập. Xem bài, tìm kiếm, like, đăng ký tài khoản.
- **Thành viên**: đã đăng nhập. Làm được mọi việc của khách, cộng thêm bình luận, trả lời bình luận, theo dõi để nhận thông báo, quản lý hồ sơ.
- **Admin**: chính là tác giả, người duy nhất viết bài. Làm được mọi việc của thành viên, cộng thêm toàn bộ phần quản trị.
  - Có thể có nhiều admin. Mỗi bài ghi lại admin đã tạo, không hiện cho người đọc.

---

## Phần nền

Khi xong phần nền: admin đăng nhập, viết và đăng được bài; người đọc vào trang chủ thấy danh sách bài mới và mở ra đọc được.

### Đăng nhập admin

- Có sẵn một tài khoản admin. Không có trang đăng ký admin.
- Đăng nhập, đăng xuất.
- Chỉ admin mới vào được trang quản trị.

### Viết bài

- Tạo, sửa, xoá bài. Khi xoá có hỏi xác nhận.
- Mỗi bài có tiêu đề, ảnh bìa và nội dung. Nội dung có định dạng (đậm, nghiêng, tiêu đề, danh sách, link) và chèn được ảnh.
- Bài có hai trạng thái: **Nháp** và **Đã đăng**. Người đọc chỉ thấy bài đã đăng.
- Trang quản trị có danh sách tất cả bài, kèm trạng thái và ngày đăng.

### Trang chủ

- Danh sách bài đã đăng, bài mới nhất ở trên, có phân trang.
- Mỗi bài trong danh sách hiện ảnh bìa, tiêu đề, ngày đăng và vài dòng đầu của nội dung.
- Các khối khác trên trang chủ (hero, bài nổi bật, bài xem nhiều) do tính năng độc lập gắn thêm.

### Trang chi tiết bài

- Hiện tiêu đề, ảnh bìa, ngày đăng và nội dung.
- Like, chia sẻ, bình luận và bài đề xuất do tính năng độc lập gắn thêm vào trang này.

### Khung giao diện

- Nav bar có tên hoặc logo của blog và link về trang chủ.
- Vùng nội dung ở giữa, footer ở dưới.
- Không chừa chỗ trống cho tính năng chưa làm (ô tìm kiếm, khung quảng cáo…). Tính năng nào làm xong thì thêm vào khung giao diện lúc đó.

### Khung trang quản trị

- Trang quản trị có menu riêng. Mỗi tính năng độc lập có phần quản lý thì thêm một mục vào menu này.
- quản lý bài viết
- quản lý danh mục

### Danh mục

- Admin thêm, sửa, xoá danh mục.
- Không xoá được danh mục còn bài. Muốn xoá thì chuyển các bài đó sang danh mục khác trước *(đề xuất)*.
- Mỗi bài thuộc một danh mục, chọn trong form viết bài.
- Nav bar có menu danh mục. Bấm vào một danh mục thì ra trang liệt kê bài của danh mục đó.

---

## Tính năng độc lập

Mọi tính năng ở đây đều cần có phần nền trước.

### Tài khoản người đọc

- Đăng ký gồm: họ tên, giới tính, số điện thoại, username, mật khẩu, email.
- Đăng nhập, đăng xuất. Nav bar hiện nút đăng nhập/đăng ký, hoặc avatar khi đã đăng nhập.
- Trang hồ sơ: sửa thông tin, bio, đổi avatar, đổi mật khẩu.
- Admin xem danh sách thành viên, khoá tài khoản (tài khoản bị khoá không đăng nhập được) và xoá tài khoản.
- **Nên làm đầu tiên** trong các tính năng độc lập, vì Bình luận và Theo dõi phải chờ tính năng này.

### Thẻ

- Admin thêm, sửa, xoá thẻ.
- Một bài gắn được nhiều thẻ, chọn trong form viết bài.
- Thẻ hiện ở trang chi tiết bài. Bấm vào một thẻ thì ra trang liệt kê bài có thẻ đó.

### Tìm kiếm

- Ô tìm kiếm trên nav bar. Tìm theo tiêu đề bài.
- Trang kết quả có phân trang, sắp xếp được theo ngày đăng.
- Lịch sử tìm kiếm lưu trên trình duyệt, không cần đăng nhập, xoá được *(đề xuất)*.
- Khi đã có Danh mục và Thẻ: tìm được theo tên danh mục, tên thẻ, và có bộ lọc theo danh mục, theo thẻ.
- Khi đã có Lượt xem: sắp xếp được theo lượt xem trong ngày, tháng, năm hoặc từ trước đến nay.

### Tìm kiếm theo ý nghĩa (vector search)

- Người đọc gõ một câu mô tả, kết quả là những bài có nội dung liên quan dù không trùng chữ.
- **Cần có trước:** Tìm kiếm.

### Lượt xem

- Mỗi lần mở một bài được tính là một lượt xem, ghi lại theo từng ngày.
- Trang chi tiết bài hiện số lượt xem.
- Trang chủ có khối **Xem nhiều**.
- Danh sách **Hot**: những bài có nhiều lượt xem nhất trong 7 ngày gần nhất *(đề xuất)*.

### Bài nổi bật

- Admin chọn bài nổi bật, bỏ chọn và sắp thứ tự các bài nổi bật.
- Đầu trang chủ có hero section hiện bài nổi bật đầu tiên *(đề xuất)*.
- Trang chủ có khối **Bài nổi bật**.

### Like

- Trang chi tiết bài có nút like và hiện tổng số like.
- Cả khách lẫn thành viên đều like được. Mỗi trình duyệt chỉ được tính một lần.

### Chia sẻ

- Trang chi tiết bài có nút chia sẻ lên mạng xã hội (Facebook, …) và nút sao chép link bài.

### Bài đề xuất

- Cuối trang chi tiết bài hiện vài bài khác để đọc tiếp.
- Nếu đã có Danh mục và Thẻ thì ưu tiên bài cùng danh mục hoặc cùng thẻ. Nếu chưa có thì hiện bài mới nhất.

### Hẹn giờ đăng bài

- Trong form viết bài, admin chọn ngày giờ đăng. Bài chuyển sang trạng thái **Đã lên lịch**.
- Đến giờ đã chọn, bài tự hiện cho người đọc.

### Trang tác giả

- Trang giới thiệu tác giả gồm ảnh và phần giới thiệu. Admin sửa được nội dung này.
- Link mạng xã hội (Facebook, Instagram, Threads, …): admin thêm, sửa, xoá.
- Các link hiện ở trang tác giả và ở footer *(đề xuất)*.

### Bình luận

- Thành viên viết bình luận dưới bài và trả lời bình luận của người khác. Phần trả lời chỉ có một cấp *(đề xuất)*.
- Khách xem được bình luận, nhưng phải đăng nhập mới viết được.
- Admin xem toàn bộ bình luận và xoá được bình luận.
- **Cần có trước:** Tài khoản người đọc.

### Theo dõi và nhận thông báo

- Thành viên bấm **Theo dõi** để nhận thông báo mỗi khi có bài mới, và bỏ theo dõi được. Mục "Follow" trong bản brainstorm đã gộp vào đây, vì blog chỉ có một tác giả.
- Thông báo trong web hay qua email: người làm chọn khi bắt tay vào làm.
- **Cần có trước:** Tài khoản người đọc.

### Donate

- Khung Donate hiện mã QR, số tài khoản nhận tiền và các mức tiền gợi ý.
- Admin quản lý tài khoản nhận tiền và cấu hình các mức tiền.
- Admin tự nhập các khoản donate đã nhận để đưa vào báo cáo *(đề xuất)*. Chưa làm cổng thanh toán thật.

### Quảng cáo

- Khung quảng cáo trên giao diện.
- Admin thêm, sửa, xoá, bật hoặc tắt quảng cáo. Mỗi quảng cáo gồm ảnh và link.
- Ghi lại số lượt hiển thị và số lượt bấm của từng quảng cáo để đưa vào báo cáo.

### Báo cáo

- Trang báo cáo trong phần quản trị, gồm: lượt xem, số đăng ký mới, số tiền donate và số liệu quảng cáo.
- Phần nào có số liệu khi tính năng nguồn của phần đó đã làm xong: Lượt xem, Tài khoản người đọc, Donate, Quảng cáo.

---

## Tính năng nào phải chờ tính năng nào


| Tính năng                  | Phải chờ            | Thêm được khi đã có (không bắt buộc chờ)         |
| -------------------------- | ------------------- | ------------------------------------------------ |
| Bình luận                  | Tài khoản người đọc |                                                  |
| Theo dõi và nhận thông báo | Tài khoản người đọc |                                                  |
| Tìm kiếm theo ý nghĩa      | Tìm kiếm            |                                                  |
| Tìm kiếm                   |                     | Danh mục, Thẻ (bộ lọc); Lượt xem (sắp xếp)       |
| Bài đề xuất                |                     | Danh mục, Thẻ                                    |
| Báo cáo                    |                     | Lượt xem, Tài khoản người đọc, Donate, Quảng cáo |


Các tính năng còn lại chỉ cần có phần nền.

## Không làm

- Nhiều tác giả. Người đọc không viết bài được.
- Đổi giao diện, sửa menu hoặc widget từ trang quản trị. Bố cục trang là cố định.
- Cổng thanh toán thật cho donate (ở thời điểm này).