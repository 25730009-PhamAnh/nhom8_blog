# Cách làm việc nhóm — Quản lý đồ án trên GitHub

*Đồ án môn Công nghệ Web — nhóm 4 người. Viết ngày 28/11/2026, cập nhật ngày 10/12/2026 theo bản tính năng blog cá nhân (`1_tinh_nang.md`), ngày 15/12/2026 theo bản công nghệ (`2_tech_doc.md`).*

> **Cách đọc:** toàn bộ tài liệu này là **đề xuất**, nhóm chưa thảo luận. Phần cuối tài liệu (Cần thống nhất trong buổi họp) gom lại các điểm cần chốt. Sau khi chốt, đổi dòng này thành "Bản chốt ngày …". Những phần có ghi **(đã cài)** là đã thiết lập sẵn trên GitHub. Nếu nhóm không đồng ý thì vẫn sửa lại được.
>
> Phần nền và các tính năng được gọi thẳng bằng tên như trong bản tính năng, không dùng mã số.

---

## Mục đích

- Có **một nơi duy nhất** để biết: còn việc gì, ai đang làm việc gì, và mỗi tính năng đã xong bao nhiêu.
- Code của mọi người được ghép vào `main` theo cùng một quy trình, có người xem lại trước khi ghép, nên `main` lúc nào cũng chạy được.

**Không thuộc tài liệu này:** ai phụ trách tính năng nào, hạn từng tính năng. Các việc này chốt trong buổi họp (xem phần Cần thống nhất trong buổi họp). Công nghệ đã chốt, xem `2_tech_doc.md`.

## Công cụ và đường dẫn

| Công cụ | Dùng để | Đường dẫn |
|---|---|---|
| **GitHub Project "Nhom8 Blog"** | Giao việc, theo dõi trạng thái và tiến độ. **Đây là nơi duy nhất theo dõi công việc.** | https://github.com/users/25730009-PhamAnh/projects/1 |
| **GitHub Repo `nhom8_blog`** | Chứa code, issue và pull request (PR) | https://github.com/25730009-PhamAnh/nhom8_blog |
| **File `QuanLyNhom.xlsx`** | Danh sách thành viên, các đường dẫn (sheet "Liên kết") và bảng tổng kết phân công để nộp | Thư mục `Đồ Án/` trên OneDrive |
| **Nhóm chat** | Hỏi nhanh, nhắc nhau | — |

- Sheet "Phân công công việc" trong file Excel **không cập nhật hằng ngày**. Chỉ chép tổng kết từ Project sang vào các mốc nộp bài, để hai nơi không bị lệch nhau.
- Một vướng mắc đã bàn trong nhóm chat mà có kết luận thì ghi lại kết luận đó vào issue liên quan.

## Vai trò

| Vai trò | Ai | Việc |
|---|---|---|
| **Chủ repo** | Phạm Anh | Cài đặt repo và Project. Tạo các issue tính năng. Dọn Backlog. Chủ trì họp sprint. Là người duy nhất được merge PR của mình mà chưa cần ai approve (xem phần Bảo vệ nhánh `main`). |
| **Người phụ trách tính năng** | Chốt trong buổi họp | Chia tính năng thành các sub-issue. Theo dõi tiến độ của tính năng. Kiểm tra đủ checklist rồi đóng issue tính năng. |
| **Thành viên** | Cả 4 người | Nhận việc, cập nhật Status, mở PR, review PR của người khác. |

Một người có thể phụ trách nhiều tính năng, và có thể làm sub-issue thuộc tính năng của người khác.

## Các hướng quản lý tính năng đã cân nhắc

| Hướng | Mô tả | Đánh đổi |
|---|---|---|
| **Issue cha và sub-issue** ✅ | Mỗi tính năng là một issue cha, mỗi phần việc là một sub-issue | Có thanh tiến độ tự động (ví dụ 3/6). Issue cha là chỗ ghi checklist và thảo luận chung của tính năng. Project gom được việc theo tính năng. |
| Label theo tính năng | Gắn nhãn như `feat:auth` vào từng issue | Dễ làm nhất. Nhưng không có thanh tiến độ, và view của Project không gom (Group by) được theo label, chỉ lọc được. |
| Field "Feature" trong Project | Thêm một cột chọn giá trị trong Project | Gom được việc và chia cột trên Board được. Nhưng không có tiến độ, không có chỗ ghi mô tả tính năng, và không lọc được ở trang Issues của repo. |

**Chọn hướng issue cha và sub-issue.** Label vẫn dùng, nhưng chỉ để chỉ **loại việc** (xem phần Field và label trên Project), không dùng để chỉ tính năng.

## Cấu trúc công việc trên GitHub

### Tính năng là issue cha, phần việc là sub-issue

| Bản tính năng | Trên GitHub | Cách đặt tiêu đề |
|---|---|---|
| Phần nền | **Issue cha** tên `Phần nền`. Mỗi mục trong phần nền là một sub-issue | `Phần nền` |
| Mỗi tính năng độc lập | **Issue cha**, gọi tắt là issue tính năng. Tiêu đề là đúng tên tính năng trong bản tính năng | `Bình luận` |
| Phần việc trong một tính năng | **Sub-issue** của issue tính năng. Tiêu đề là tên tính năng, dấu hai chấm, rồi tên phần việc | `Phần nền: Viết bài`, `Bình luận: trả lời bình luận` |
| Việc ngoài tính năng (dữ liệu mẫu, báo cáo đồ án, …) | Sub-issue của issue cha `Việc ngoài tính năng` | `Dữ liệu mẫu cho demo` |
| Lỗi phát hiện sau khi đã đóng sub-issue | Issue mới gắn label `bug`, làm sub-issue của tính năng liên quan | `Lỗi: đăng nhập không quay về trang cũ` |

Ví dụ với Phần nền:

```
Phần nền                                ← issue tính năng, tiến độ 3/6
 ├─ Phần nền: Khung giao diện           Done
 ├─ Phần nền: Khung trang quản trị      Done
 ├─ Phần nền: Đăng nhập admin           Done
 ├─ Phần nền: Viết bài                  In Progress
 ├─ Phần nền: Trang chủ                 Todo
 └─ Phần nền: Trang chi tiết bài        Backlog
```

### Quy tắc cho issue tính năng

- Phần mô tả chép các gạch đầu dòng của tính năng đó trong `1_tinh_nang.md`, mỗi dòng là một ô checklist. Riêng Phần nền thì chép thêm câu "Khi xong phần nền: …".
- Nếu tính năng phải chờ tính năng khác (xem bảng "Tính năng nào phải chờ tính năng nào" trong bản tính năng) thì ghi một dòng `Cần có trước: #<số issue>` trong mô tả.
- **Assignee** là người phụ trách tính năng.
- **Không đặt Iteration**, vì một tính năng thường kéo dài hơn một tuần. Thay vào đó, đặt **Start date** và **Target date** là ngày dự kiến bắt đầu và xong cả tính năng, để tính năng hiện thành một thanh trên Roadmap (xem phần Roadmap và Milestone).
- Gắn **Milestone** của mốc mà tính năng phải xong trước đó, ví dụ Phần nền gắn mốc "Xong phần nền".
- **Không tự đóng** khi các sub-issue đã xong hết. Người phụ trách tính năng chạy thử, tick đủ checklist rồi mới đóng.

### Quy tắc cho sub-issue

- **Mỗi sub-issue làm xong trong tối đa 1–2 ngày.** Tính năng nhỏ (ví dụ Chia sẻ) chỉ cần một sub-issue. Phần việc lớn thì chia tiếp, vẫn đặt tên theo dạng `Tên tính năng: phần việc`, ví dụ `Phần nền: Viết bài – lưu nháp và đăng`.
- Mỗi sub-issue có **đúng một assignee**, tức người chịu trách nhiệm chính.
- Phần mô tả ghi rõ việc cần làm và cách kiểm tra là xong. Có thể chép các dòng liên quan trong bản tính năng.

### Field và label trên Project (đã cài)

**Status:** trạng thái của một việc.

| Status | Nghĩa | Ai chuyển sang |
|---|---|---|
| `Backlog` | Chưa lên lịch, chờ chọn vào sprint | Tự động khi issue được thêm vào Project |
| `Todo` | Đã chọn vào sprint này, chưa bắt đầu | Cả nhóm, trong buổi họp sprint |
| `In Progress` | Đang làm | Người làm, ngay khi bắt đầu |
| `In Review` | Đã mở PR, chờ review | Tự động khi PR được liên kết với issue, hoặc người làm tự kéo |
| `Done` | PR đã merge, issue đã đóng | Tự động |

**Priority:** mức ưu tiên.

| Priority | Nghĩa | Gán cho *(đề xuất)* |
|---|---|---|
| `Bắt buộc` | Phải có thì mới nộp được | Phần nền, Việc ngoài tính năng, và các tính năng độc lập nhóm chọn là bắt buộc |
| `Nên có` | Làm sau phần bắt buộc | Các tính năng độc lập nhóm muốn làm |
| `Làm nếu kịp` | Thiếu thời gian thì bỏ | Các tính năng độc lập nhóm sẵn sàng bỏ |

**Iteration:** mỗi tuần là một sprint, chạy từ thứ Năm đến hết thứ Tư tuần sau.

| Sprint | Từ (thứ Năm) | Đến (thứ Tư) |
|---|---|---|
| Tuần 1 | 03/12/2026 | 09/12/2026 |
| Tuần 2 | 10/12/2026 | 16/12/2026 |
| Tuần 3 | 17/12/2026 | 23/12/2026 |
| Tuần 4 | 24/12/2026 | 30/12/2026 |
| Tuần 5 | 31/12/2026 | 06/01/2027 |
| Tuần 6 | 07/01/2027 | 13/01/2027 |

Nếu hạn nộp muộn hơn thì thêm tuần trong phần cài đặt của Project.

**Start date / Target date:** ngày dự kiến bắt đầu và xong. **Chỉ đặt cho issue tính năng**, còn sub-issue dùng Iteration.

**Label:** loại việc. Một issue có thể gắn nhiều label.

| Label | Dùng cho |
|---|---|
| `frontend` | Giao diện, HTML/CSS/JS phía trình duyệt |
| `backend` | Xử lý phía server, API, xác thực |
| `database` | Thiết kế cơ sở dữ liệu, migration, truy vấn |
| `bug` | Lỗi cần sửa |
| `documentation` | Tài liệu, báo cáo |

### Các view trên Project (cài trên web)

| View | Kiểu | Thiết lập | Dùng khi |
|---|---|---|---|
| **Sprint** | Board | Lọc `iteration:@current` | Hằng ngày: tuần này còn gì, ai đang làm gì |
| **Backlog** | Table | Lọc `status:Backlog`, sắp theo Priority | Họp sprint: chọn việc cho tuần tới |
| **Tính năng** | Table | Group by `Parent issue`, hiện cột `Sub-issues progress` | Xem tiến độ từng tính năng |
| **Thành viên** | Table | Group by `Assignees`, lọc `iteration:@current` | Xem khối lượng việc của từng người |
| **Roadmap** | Roadmap | Xem phần Roadmap và Milestone | Họp lập kế hoạch, báo cáo tiến độ |

Các workflow tự động cần bật: *Item added → Backlog*, *Item reopened → In Progress*, *Pull request linked to issue → In Review*, *Item closed → Done*, *Pull request merged → Done*, *Auto-add to project* (repo `nhom8_blog`), *Auto-add sub-issues to project*, *Auto-archive items* (đã đóng quá 14 ngày).

### Roadmap và Milestone

Roadmap là view dạng timeline: mỗi tính năng hiện thành một thanh ngang nằm từ **Start date** đến **Target date**. Milestone hiện thành **vạch dọc** đánh dấu hạn chót. Nhìn vào là biết tính năng nào đang trễ so với mốc.

```
                        Tuần 1   Tuần 2   Tuần 3   Tuần 4   Tuần 5   Tuần 6
Phần nền                █████████████████
Tài khoản người đọc                       ████████
Danh mục                                  ████████
Bình luận                                          ████████
Tìm kiếm                                           █████████████████
                                         ┆ Xong phần nền
```
*(Hình minh họa, chưa phải lịch thật.)*

| Thành phần | Thuộc về | Dùng để | Trạng thái |
|---|---|---|---|
| Start date / Target date | Project | Vẽ thanh của từng tính năng | Đã cài |
| Milestone | Repo | Vạch hạn chót. Trang Milestones của repo còn hiện % issue đã đóng | Tạo sau khi chốt các mốc trong buổi họp |

**Cài view Roadmap (trên web):**
1. **+ New view** → **Roadmap**, đặt tên `Roadmap`.
2. Bấm **Date fields** → chọn Start: `Start date`, Target: `Target date`.
3. Ô lọc: `no:parent-issue`. Lọc này chỉ hiện các issue tính năng (kể cả `Phần nền` và `Việc ngoài tính năng`), ẩn các sub-issue vì sub-issue không có ngày.
4. Bấm **Markers** → bật `Milestones` và `Iteration` để thấy vạch hạn chót và vạch chia tuần.
5. **Sort by** → `Start date`. **Zoom** → `Month`.
6. **Save**.

**Đặt ngày cho tính năng:** Start date và Target date là field của Project, không ghi trong nội dung issue. Chỉ đặt cho issue tính năng. Sub-issue không có ngày, chỉ đặt Iteration. Có ba chỗ để đặt, chỗ nào cũng ghi vào cùng một field:

| Đặt ở đâu | Cách làm | Tiện khi |
|---|---|---|
| Trang issue | Ở thanh bên phải, mục **Projects** → mở **Nhom8 Blog** → bấm **Start date** / **Target date** rồi chọn ngày | Đang mở một issue tính năng |
| View Table của Project | Nếu chưa thấy cột Start date / Target date thì bấm **+** ở cuối hàng tiêu đề để thêm. Sau đó bấm vào ô và chọn ngày | Đặt lịch cho nhiều tính năng một lượt, ví dụ ngay sau buổi họp |
| View Roadmap | Kéo hai đầu thanh để đổi ngày, kéo cả thanh để dời | Tính năng đã có thanh, cần chỉnh lịch |

Milestone thuộc về repo, nên gắn ở mục **Milestone** trên thanh bên phải của issue, không đặt trong Project.

**Roadmap là kế hoạch, không tự chạy theo issue:**
- Vị trí thanh do người đặt và đứng yên. Tính năng bị trễ thì thanh không tự kéo dài, GitHub cũng không báo trễ.
- Phần lấy tự động từ issue gồm tiêu đề, người phụ trách và Status. Issue đóng thì Status thành `Done`.
- Cách đọc: Roadmap có vạch dọc đánh dấu hôm nay. Nếu vạch hôm nay đã qua cuối thanh mà issue tính năng chưa `Done` thì tính năng đó đang trễ. Muốn biết tính năng đã xong bao nhiêu thì xem view **Tính năng** hoặc trang Milestones của repo.
- *(đề xuất)* Tính năng trễ thì **giữ nguyên thanh** tới buổi họp đầu tuần, rồi cả nhóm cùng quyết định có dời lịch hay không. Như vậy Roadmap vẫn cho thấy chỗ nào đang chậm.

**Tạo milestone (sau buổi họp):** Repo → **Issues** → **Milestones** → **New milestone**. Nhập tên, hạn (Due date) và mô tả, rồi gắn các issue tính năng vào milestone đó ở thanh bên phải của issue.

## Luồng làm một việc

```
Nhận sub-issue (Todo) ─► In Progress ─► tạo branch ─► code + commit
   ─► mở PR "Closes #12" ─► In Review ─► 1 người khác review
   ─► sửa theo góp ý (nếu có) ─► Approve ─► Merge ─► Done
```

| Bước | Làm gì | Ghi chú |
|---|---|---|
| 1. Nhận việc | Mở sub-issue, kiểm tra mình là assignee, kéo sang `In Progress` | Mỗi người tối đa 2 việc `In Progress` cùng lúc |
| 2. Tạo branch | Trong issue bấm **Create a branch** | Sửa tên branch thành `<số issue>-<mô-tả-không-dấu>`, ví dụ `12-dang-ky` *(đề xuất)* |
| 3. Code và commit | Commit nhỏ, mỗi commit một ý | Lời commit ngắn gọn, ví dụ `Đăng ký: chặn email trùng` *(đề xuất)* |
| 4. Mở PR | PR vào `main`. Phần mô tả **phải có dòng `Closes #<số issue>`** | Thay đổi giao diện thì đính kèm ảnh chụp màn hình |
| 5. Review | Một thành viên khác xem code, chạy thử, rồi **Approve** hoặc **Request changes** | Trả lời PR trong vòng 24 giờ *(đề xuất)* |
| 6. Merge | Người mở PR bấm merge sau khi có approve, rồi xoá branch | Dùng **Squash and merge** để mỗi PR là một commit trên `main` *(đề xuất)* |
| 7. Tự động | Issue tự đóng, thẻ tự chuyển sang `Done` | Nhờ dòng `Closes #…` ở bước 4 |

**Khi review, người review kiểm tra:**
- Code chạy được trên máy mình.
- Làm đúng phần mô tả của sub-issue.
- Không phá tính năng đã có.
- Không làm những thứ nằm trong phần "Không làm" của bản tính năng.
- Đúng quyền của từng loại người dùng (khách, thành viên, admin). Phân quyền là chỗ dễ sai nhất.

## Bảo vệ nhánh `main` (đã cài)

| Quy tắc | Tác dụng |
|---|---|
| Bắt buộc qua PR, có 1 người approve | Không ai push thẳng lên `main` được |
| Chặn force-push | Không ai ghi đè được lịch sử commit của `main` |
| Chặn xoá nhánh | Không ai xoá được `main` |

- Người mở PR **không tự approve được** PR của mình, đây là quy định của GitHub. Vì vậy mỗi PR cần một người khác review.
- **Chủ repo** được bỏ qua yêu cầu approve, nhưng **chỉ qua PR**: được merge PR của mình mà chưa có ai approve, nhưng vẫn không push thẳng lên `main` được. Chỉ nên dùng khi cần gấp.
- Lỡ push thẳng lên `main` thì GitHub sẽ từ chối, nhưng commit vẫn còn ở máy mình. Cách sửa:

```bash
git branch <ten-branch-moi>      # lưu commit sang branch mới
git reset --hard origin/main     # đưa main ở máy về giống GitHub
git checkout <ten-branch-moi>
git push -u origin <ten-branch-moi>   # rồi mở PR như bình thường
```

## Nhịp làm việc hằng tuần

| Khi nào | Việc | Ai |
|---|---|---|
| **Đầu tuần** (thứ Năm), họp khoảng 20 phút | Xem việc tuần trước đã xong chưa. Mở Roadmap xem tính năng nào trễ, quyết định có dời lịch không. Chọn việc từ view Backlog, ưu tiên việc `Bắt buộc`: làm Phần nền trước, sau đó đi theo bảng "Tính năng nào phải chờ tính năng nào" của bản tính năng. Đặt Iteration là tuần này, gán người làm, chuyển Status sang `Todo`. Mỗi người khoảng 2–3 việc. | Cả nhóm, chủ repo chủ trì |
| **Trong tuần** | Làm theo phần Luồng làm một việc. Cập nhật Status ngay khi bắt đầu hoặc khi bị vướng. Ghi vướng mắc vào comment của issue. | Mỗi người |
| **Hằng ngày**, khoảng 5 phút | Mở view Sprint, nhắc những việc bị kẹt lâu ở `In Progress` hoặc `In Review` | Chủ repo |
| **Cuối tuần** (thứ Tư) | Việc chưa xong thì dời Iteration sang tuần sau, vì GitHub không tự dời. Xem mục Insights để biết tuần này nhóm làm được bao nhiêu. | Chủ repo |
| **Trước mốc nộp** | Chụp view Roadmap và Insights. Xem Repo → Insights → Contributors. Chép tổng kết phân công sang file Excel. | Chủ repo |

## Quy tắc nhóm

- **Chưa có issue thì không code.** Ý tưởng mới thì tạo issue và để ở Backlog.
- **Mỗi sub-issue làm xong trong tối đa 1–2 ngày.** Lớn hơn thì chia nhỏ.
- **Không push thẳng lên `main`.** Mọi thay đổi qua PR, có ít nhất 1 người review. GitHub đã chặn việc push thẳng (xem phần Bảo vệ nhánh `main`).
- **Mỗi người tối đa 2 việc `In Progress` cùng lúc.**
- **Thảo luận vướng mắc ngay trong issue**, để sau này còn tra lại được.
- **Bắt đầu làm là cập nhật Status ngay.** Bảng phải phản ánh đúng thực tế thì mới có ích.
- *(đề xuất)* **Trả lời PR được nhờ review trong vòng 24 giờ.** Bận thì báo để người khác review thay.

## Cần thống nhất trong buổi họp

- [ ] Có áp dụng quy trình trong tài liệu này không. Nếu có thì sửa những phần nào.
- [ ] **Người phụ trách Phần nền và từng tính năng độc lập**, kể cả Việc ngoài tính năng.
- [ ] **Priority của từng tính năng độc lập**: tính năng nào `Bắt buộc`, tính năng nào `Nên có`, tính năng nào `Làm nếu kịp`.
- [ ] **Hạn nộp và các mốc demo**, để chỉnh lại số tuần của Iteration.
- [ ] **Danh sách milestone**: tên và hạn của từng mốc, ví dụ "Xong phần nền", "Demo giữa kỳ", "Nộp đồ án", và tính năng nào thuộc mốc nào.
- [ ] **Lịch dự kiến** (Start date / Target date) của Phần nền và từng tính năng: Phần nền trước, các tính năng độc lập xếp theo bảng phụ thuộc trong bản tính năng.
- [ ] **Giờ họp sprint** đầu tuần: ngày nào, giờ nào, họp trực tiếp hay online.
- [ ] Ai tạo các sub-issue: chủ repo tạo sẵn theo bản tính năng rồi người phụ trách sửa, hay người phụ trách tự tạo.
- [ ] Các mục có ghi *(đề xuất)*: cách đặt tên branch, lời commit, Squash and merge, trả lời PR trong 24 giờ, giữ nguyên thanh Roadmap khi tính năng trễ.
- [ ] **Username GitHub** của từng thành viên, để mời vào repo và Project.

## Để người làm tự quyết

- Cách chia tính năng mình phụ trách thành các sub-issue, miễn là làm đủ checklist của tính năng đó.
- Những chỗ bản tính năng ghi là người làm tự chọn, ví dụ thông báo bài mới gửi trong web hay qua email.
- Chi tiết lời commit, số lượng commit trong một PR.
- Công cụ trên máy: trình soạn code, dùng git bằng dòng lệnh hay bằng giao diện.
