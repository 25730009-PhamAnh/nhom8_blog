# Wireframe phần nền trên Figma

*Đồ án môn Công nghệ Web — nhóm 4 người. Viết ngày 16/12/2026, dựa trên `1_tinh_nang.md` phần Phần nền. Đã vẽ xong trên Figma cùng ngày.*

## Mục đích

Vẽ wireframe cho **phần nền** của blog cá nhân một tác giả, để **demo bố cục** cho nhóm và lấy ý kiến trước khi code. Chỉ lấy bố cục: không màu, không ảnh thật. Các frame được nối với nhau để **bấm thử như web thật** trong chế độ Present của Figma.

File Figma: https://www.figma.com/design/7dhfaLviKIwfKqBNRTcdGw/Untitled

Cách xem demo: mở trang **Phần nền**, bấm nút Present (▶) rồi chọn một trong năm luồng ở mục Bấm thử.

## Mục tiêu

- **Vẽ càng đầy đủ càng tốt** cho phần nền: luồng chính, cộng thêm các trạng thái trống, báo lỗi, thông báo thành công và trang không tìm thấy.
- Kích thước theo thang của Tailwind để lúc code đối chiếu ra class dễ dàng.
- Nhóm sửa được trực tiếp trên Figma: phần lặp lại là component, sửa một chỗ thì mọi frame đổi theo.
- Bấm thử được: các nút, link trên frame dẫn đến đúng frame tiếp theo.

## Không làm

- Không vẽ gì của tính năng độc lập. **Không chừa chỗ** cho ô tìm kiếm, khung quảng cáo, nút đăng nhập người đọc, like, bình luận, hero… Chưa làm thì không chừa.
- Không vẽ bản mobile, chỉ desktop.
- Không màu, không logo thật.
- Không viết code HTML/Blade.
- Không vẽ giao diện bên trong trình soạn bài (hộp chèn link, chọn ảnh…). Phần đó tuỳ thư viện soạn thảo nhóm chọn lúc code.

## Điều sẽ làm hỏng bản vẽ dù vẽ đủ

- Có màu hoặc trông như bản thiết kế hoàn chỉnh: người xem sẽ góp ý màu thay vì góp ý bố cục.
- Có khung trống cho tính năng chưa làm.
- Frame vẽ rời từng cái, không dùng component, khiến nhóm sửa một chỗ phải sửa hơn 20 lần.
- Chữ tiếng Việt bị lỗi dấu hoặc lẫn font.

## Ràng buộc

- Dùng Tailwind (không dùng Bootstrap). Project Laravel đã có sẵn Tailwind 4.
- Tên lớp, tên frame, chữ mẫu đều bằng tiếng Việt.
- Không chừa chỗ cho tính năng chưa làm, theo quyết định ngày 16/12. Mục Khung giao diện trong `1_tinh_nang.md` đã sửa theo cho khớp.

## Các cách đã cân nhắc

- **Vẽ thẳng trong Figma bằng component dùng chung (đã chọn).** Dễ sửa trên Figma, lớp gọn, tên tiếng Việt. Không ra code, nên lúc làm Blade nhóm tự viết theo bản vẽ.
- **Viết HTML + Tailwind rồi chuyển vào Figma.** Khớp Tailwind tuyệt đối, nhưng lớp trong Figma rối, không có component, và phải viết code trước khi bố cục được duyệt.
- **Dùng bộ UI có sẵn.** File chỉ thêm được Material 3 và Simple Design System, cả hai đều có màu, phải tẩy màu. Bỏ.

Chọn cách đầu vì bản này dùng để demo và góp ý bố cục, nên dễ sửa trên Figma quan trọng hơn có sẵn code.

## Quy ước vẽ

- **Bề rộng frame:** 1440px. Chiều cao co theo nội dung (frame người đọc), hoặc tối thiểu 900px (frame admin).
- **Khung nội dung người đọc:** rộng 1152px (`max-w-6xl`), canh giữa. Cột đọc bài ở trang chi tiết rộng 768px (`max-w-3xl`).
- **Khoảng cách:** theo thang Tailwind, bội số 4px (4, 8, 12, 16, 24, 32, 48, 64). Dùng auto-layout cho mọi khối.
- **Màu:** chỉ dải xám của Tailwind, tạo thành biến màu trong Figma, đặt tên theo Tailwind:
  - `white` #FFFFFF: nền
  - `gray-50` #F9FAFB: nền thanh bên admin, nền trang đăng nhập
  - `gray-100` #F3F4F6: khung ảnh, mục menu đang chọn
  - `gray-300` #D1D5DB: viền, đường kẻ
  - `gray-500` #6B7280: chữ phụ (ngày, đoạn trích)
  - `gray-900` #111827: chữ chính, nút chính, viền ô báo lỗi
- **Chữ:** font **Be Vietnam Pro**, có trên Google Fonts nên Figma dùng được. Font này làm riêng cho tiếng Việt, dấu đặt chuẩn. Instrument Sans (font mặc định của project Laravel) không có dấu tiếng Việt nên không dùng. Đề xuất web thật cũng đổi sang Be Vietnam Pro, nhóm chốt lúc code. Tạo text style trong Figma để đổi font chỉ cần sửa một chỗ. Cỡ chữ theo Tailwind: 14 (`text-sm`), 16 (`text-base`), 20 (`text-xl`), 24 (`text-2xl`), 30 (`text-3xl`), 36 (`text-4xl`).
- **Ảnh:** khung `gray-100`, viền `gray-300`, có hai đường chéo chữ X và nhãn nhỏ ("Ảnh bìa", "Ảnh").
- **Phân biệt trạng thái không dùng màu:** dùng đậm/nhạt, viền liền hoặc đứt, nền đặc hoặc rỗng, ký hiệu "!" cho lỗi và "✓" cho thành công.
- **Chữ mẫu:** tiếng Việt, trông như bài thật. Danh mục mẫu: Lập trình (12 bài), Du lịch (5 bài), Đọc sách (3 bài), Đời sống (0 bài). Ngày mẫu trong tháng 12/2026. Tên blog ghi tạm là "Tên blog".

## Tổ chức file Figma

- Trang **Component**: chứa toàn bộ component.
- Trang **Phần nền**: bốn section, mỗi section một hàng frame:
  - **Người đọc**: Trang chủ, Trang chủ – chưa có bài, Trang danh mục, Trang danh mục – chưa có bài, Chi tiết bài, Không tìm thấy trang.
  - **Admin – Đăng nhập**: Đăng nhập, Đăng nhập – báo lỗi.
  - **Admin – Bài viết**: Danh sách bài, Danh sách bài – chưa có bài, Danh sách bài – đã lưu, Xác nhận xoá bài, Viết bài mới, Viết bài – báo lỗi, Sửa bài.
  - **Admin – Danh mục**: Quản lý danh mục, Quản lý danh mục – chưa có danh mục, Quản lý danh mục – báo lỗi, Quản lý danh mục – đã thêm, Sửa danh mục, Xác nhận xoá danh mục, Không xoá được danh mục.
- Tổng cộng 22 frame. Dưới mỗi frame có một dòng ghi chú ngắn khi cần (ví dụ "Mỗi trang 10 bài"). Ghi chú đặt bên dưới vì phía trên là chỗ Figma hiện tên frame.

## Component dùng chung

| Component | Nội dung | Biến thể |
|---|---|---|
| Nav người đọc | "Tên blog" bên trái, danh sách danh mục bên phải, cao 64px, viền dưới | Không chọn / chọn một danh mục (chữ đậm, gạch chân) |
| Footer | "© 2026 Tên blog" canh giữa, chữ phụ, viền trên | — |
| Thanh bên admin | Rộng 240px, cao hết màn. Trên: "Tên blog" + "Quản trị". Giữa: Bài viết, Danh mục. Dưới: "Xem blog", "Đăng xuất" | Đang ở Bài viết / đang ở Danh mục (nền `gray-100`) |
| Dòng bài | Ảnh bìa 240×160 bên trái. Bên phải: tiêu đề `text-xl` đậm, dòng "[Nhãn danh mục] · ngày đăng", đoạn trích 3 dòng chữ phụ | — |
| Nhãn danh mục | Chữ nhỏ có viền bo tròn | — |
| Phân trang | « 1 2 3 », trang hiện tại nền `gray-900` chữ trắng | — |
| Nút | Cao 40px, bo góc | Chính (nền `gray-900`, chữ trắng) / Phụ (viền, nền trắng) |
| Ô nhập | Nhãn ở trên, ô viền bên dưới | Ô chữ / ô chọn (có mũi tên ▾) / ô chọn ảnh. Mỗi loại có thêm bản **báo lỗi**: viền 2px `gray-900`, dưới ô có dòng "! <lỗi>" |
| Nhãn trạng thái | Chữ nhỏ bo tròn | Nháp (viền đứt, nền rỗng) / Đã đăng (nền `gray-900`, chữ trắng) |
| Khung thông báo | Khung viền rộng hết vùng chính, ký hiệu bên trái, chữ, nút × bên phải | Lỗi ("!", viền đậm) / Thành công ("✓", viền thường) |
| Khối trống | Canh giữa: khung ảnh tròn nhỏ, dòng chính, dòng phụ, nút (tuỳ chọn) | Có nút / không nút |
| Khung ảnh | Như mục Ảnh ở trên, kích thước tuỳ chỉnh | Có ảnh / Trống (nền trắng, viền đứt, không có chữ X, ghi "Chưa chọn ảnh") |
| Hộp thoại | Rộng 400px, tiêu đề, phần nội dung (chữ hoặc ô nhập), nút bên phải. Đặt trên lớp phủ đen mờ 40% | Hai nút / một nút |

## Các màn hình

### Phía người đọc

**Trang chủ.** Nav, tiêu đề "Bài viết mới" (`text-3xl`), danh sách kiểu dọc gồm 5 Dòng bài cách nhau bằng đường kẻ, phân trang, footer. Ghi chú: "Mỗi trang 10 bài, bài mới nhất ở trên".

**Trang chủ – chưa có bài.** Nav, tiêu đề "Bài viết mới", Khối trống không nút: "Chưa có bài viết nào" / "Bài viết mới sẽ hiện ở đây." Không có phân trang. Footer.

**Trang danh mục.** Giống Trang chủ. Nav ở biến thể chọn "Lập trình". Tiêu đề "Danh mục: Lập trình", dưới có dòng phụ "12 bài viết".

**Trang danh mục – chưa có bài.** Nav ở biến thể chọn "Đời sống". Tiêu đề "Danh mục: Đời sống", dòng phụ "0 bài viết", Khối trống: "Danh mục này chưa có bài viết nào". Footer.

**Chi tiết bài.** Nav, rồi cột đọc 768px canh giữa gồm: Nhãn danh mục, tiêu đề `text-4xl`, ngày đăng (chữ phụ), ảnh bìa 768×432. Nội dung mẫu có đủ những gì trình soạn bài làm ra: đoạn văn, tiêu đề phụ, một câu có chữ **đậm**, *nghiêng* và một link (gạch chân), danh sách gạch đầu dòng, một ảnh chèn giữa bài, đoạn kết. Cuối là footer. Không có nút like, chia sẻ, bình luận hay bài đề xuất.

**Không tìm thấy trang.** Nav, giữa trang: "Không tìm thấy trang" (`text-3xl`), dòng phụ "Bài viết không tồn tại hoặc chưa được đăng.", nút chính "Về trang chủ". Footer. Ghi chú: "Hiện khi mở bài không tồn tại hoặc bài còn nháp".

### Phía admin

Mọi màn admin (trừ đăng nhập) có Thanh bên admin bên trái. Vùng chính có lề 32px, hàng đầu gồm tiêu đề trang (`text-2xl`) bên trái và nút chính bên phải (nếu có). Khung thông báo (nếu có) nằm ngay dưới hàng tiêu đề.

**Đăng nhập.** Nền `gray-50`, giữa màn là khung trắng rộng 400px gồm: "Tên blog", "Đăng nhập quản trị", ô Email, ô Mật khẩu, nút chính "Đăng nhập" rộng hết khung. Không có link đăng ký hay quên mật khẩu.

**Đăng nhập – báo lỗi.** Giống trên, thêm Khung thông báo lỗi ở trên các ô nhập: "Sai email hoặc mật khẩu." Ghi chú: "Để trống ô nào thì ô đó hiện bản báo lỗi".

**Danh sách bài.** Tiêu đề "Bài viết", nút chính "+ Viết bài". Bảng có các cột Tiêu đề (rộng nhất), Danh mục, Trạng thái (Nhãn trạng thái), Ngày đăng, Thao tác (link "Sửa", "Xoá"). Khoảng 8 dòng, trộn bài nháp và bài đã đăng. Bài nháp để ngày đăng là "—". Phân trang ở dưới. Thanh bên ở biến thể Bài viết.

**Danh sách bài – chưa có bài.** Tiêu đề "Bài viết", nút "+ Viết bài". Thay bảng bằng Khối trống có nút: "Chưa có bài viết nào" / "Bắt đầu viết bài đầu tiên." / nút chính "+ Viết bài".

**Danh sách bài – đã lưu.** Giống Danh sách bài, thêm Khung thông báo thành công "✓ Đã lưu bài viết." Ghi chú: "Sau khi xoá thì hiện 'Đã xoá bài viết.'".

**Xác nhận xoá bài.** Màn Danh sách bài, phủ lớp mờ, giữa là Hộp thoại hai nút: tiêu đề "Xoá bài viết?", nội dung "Bài “<tên bài>” sẽ bị xoá và không khôi phục được.", nút phụ "Huỷ" và nút chính "Xoá".

**Viết bài mới.** Tiêu đề trang "Viết bài mới". Các ô **để trống**, chỉ có chữ gợi ý. Vùng chính chia hai cột:
- Cột trái (rộng): ô tiêu đề lớn (gợi ý "Tiêu đề bài viết"). Dưới là trình soạn nội dung gồm thanh công cụ (B, I, H2, H3, danh sách chấm, danh sách số, link, ảnh) và vùng soạn trống (gợi ý "Viết nội dung…").
- Cột phải rộng 320px: nhóm "Trạng thái" gồm hai nút chọn Nháp / Đã đăng (mặc định Nháp), ô chọn "Danh mục" (gợi ý "Chọn danh mục"), ô "Ảnh bìa" (Khung ảnh ở biến thể Trống + nút phụ "Chọn ảnh"), nút chính "Lưu" rộng hết cột.

**Viết bài – báo lỗi.** Giống Viết bài mới, có Khung thông báo lỗi "Vui lòng kiểm tra lại các ô bên dưới." Ô tiêu đề ở bản báo lỗi "! Tiêu đề không được để trống", ô Danh mục ở bản báo lỗi "! Hãy chọn danh mục".

**Sửa bài.** Bố cục như Viết bài mới, tiêu đề trang "Sửa bài". Các ô **đã điền**: tiêu đề mẫu, nội dung mẫu có định dạng (tiêu đề phụ, chữ đậm, danh sách, một ảnh), trạng thái Đã đăng, danh mục Lập trình, ảnh bìa đã chọn (khung ảnh có nhãn "Ảnh bìa" + nút phụ "Đổi ảnh").

**Quản lý danh mục.** Tiêu đề "Danh mục". Phía trên có khung "Thêm danh mục" gồm ô "Tên danh mục" và nút chính "Thêm" nằm cùng hàng. Dưới là bảng các cột Tên, Số bài, Thao tác ("Sửa", "Xoá"), 4 dòng là 4 danh mục mẫu. Thanh bên ở biến thể Danh mục.

**Quản lý danh mục – chưa có danh mục.** Khung "Thêm danh mục" vẫn ở trên. Thay bảng bằng Khối trống không nút: "Chưa có danh mục nào" / "Thêm danh mục đầu tiên ở ô phía trên."

**Quản lý danh mục – báo lỗi.** Ô "Tên danh mục" ở bản báo lỗi "! Tên danh mục đã tồn tại". Ghi chú: "Để trống thì báo 'Tên danh mục không được để trống'. Hộp Sửa danh mục báo lỗi giống vậy".

**Quản lý danh mục – đã thêm.** Có Khung thông báo thành công "✓ Đã thêm danh mục." Bảng có thêm dòng vừa thêm.

**Sửa danh mục.** Màn Quản lý danh mục, phủ lớp mờ, giữa là Hộp thoại hai nút: tiêu đề "Sửa danh mục", ô tên ghi sẵn "Du lịch", nút phụ "Huỷ" và nút chính "Lưu".

**Xác nhận xoá danh mục.** Màn Quản lý danh mục, phủ lớp mờ, Hộp thoại hai nút: "Xoá danh mục?" / "Danh mục “Đời sống” sẽ bị xoá." / "Huỷ", "Xoá".

**Không xoá được danh mục.** Màn Quản lý danh mục, phủ lớp mờ, Hộp thoại một nút: "Không xoá được danh mục" / "Danh mục “Lập trình” còn 12 bài viết. Hãy chuyển các bài này sang danh mục khác trước khi xoá." / nút chính "Đã hiểu". *(Đề xuất: không cho xoá danh mục còn bài, vì mỗi bài bắt buộc thuộc một danh mục.)*

## Bấm thử (prototype)

Các frame nối với nhau để chạy thử trong chế độ Present. Có năm điểm bắt đầu:

- **Người đọc**, bắt đầu ở Trang chủ. Bấm tiêu đề hoặc ảnh bài thì mở Chi tiết bài. Bấm danh mục trên nav hoặc Nhãn danh mục thì mở Trang danh mục (mọi danh mục đều dẫn đến cùng frame này). Bấm "Tên blog" thì về Trang chủ. Figma không cho một frame tự dẫn về chính nó, nên ví dụ bấm "Tên blog" khi đang ở Trang chủ thì đứng yên.
- **Admin**, bắt đầu ở Đăng nhập. Kịch bản demo:
  - Bấm Đăng nhập lần đầu thì ra Đăng nhập – báo lỗi, bấm lần nữa thì vào Danh sách bài.
  - "+ Viết bài" mở Viết bài mới. Bấm Lưu thì ra Viết bài – báo lỗi, bấm Lưu lần nữa thì ra Danh sách bài – đã lưu.
  - "Sửa" mở Sửa bài. Bấm Lưu thì ra Danh sách bài – đã lưu.
  - "Xoá" mở Xác nhận xoá bài. Bấm Huỷ hoặc Xoá thì về Danh sách bài.
  - Thêm danh mục: bấm Thêm lần đầu thì ra Quản lý danh mục – báo lỗi, bấm lần nữa thì ra Quản lý danh mục – đã thêm.
  - "Sửa" ở dòng Du lịch mở Sửa danh mục. "Xoá" ở dòng Đời sống mở Xác nhận xoá danh mục. "Xoá" ở dòng Lập trình mở Không xoá được danh mục. Các nút trong hộp thoại đều về Quản lý danh mục.
  - Thanh bên: Bài viết thì vào Danh sách bài, Danh mục thì vào Quản lý danh mục, "Xem blog" thì vào Trang chủ, "Đăng xuất" thì về Đăng nhập.
- **Blog chưa có bài**, bắt đầu ở Trang chủ – chưa có bài. Bấm danh mục trên nav thì mở Trang danh mục – chưa có bài.
- **Admin chưa có dữ liệu**, bắt đầu ở Danh sách bài – chưa có bài. "+ Viết bài" mở Viết bài mới. Thanh bên Danh mục mở Quản lý danh mục – chưa có danh mục.
- **Không tìm thấy trang**, bắt đầu ở frame cùng tên. "Về trang chủ" thì về Trang chủ.

Phân trang không cần bấm được.

## Để lại cho người vẽ

- Số dòng mẫu chính xác, câu chữ mẫu, độ bo góc, độ dày viền.
- Khoảng cách cụ thể giữa các khối, miễn là theo thang Tailwind.
- Vị trí đặt các frame trên trang, miễn đúng section.
- Kiểu chuyển cảnh khi bấm (tức thì hoặc mờ dần), và gắn link ở component hay ở từng bản sao (lưu ý Figma chỉ cho link đến frame cùng trang).
- Có biến khoảng cách hay không. Màu thì bắt buộc dùng biến.
