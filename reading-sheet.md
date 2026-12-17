# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Bùi Văn Phương
Lớp: CNTT3

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | `INVALID_QUERY` |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server hiện nay bỏ qua (lờ đi) các tham số truy vấn mà nó không biết và vẫn trả về toàn bộ danh sách việc với mã HTTP 200.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Thành tiêu chí chấp nhận kiểm tìm kiếm khớp một phần (chuỗi con) trong trường `title` của việc. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Thành tiêu chí chấp nhận kiểm chuẩn hóa từ khóa tìm kiếm: không phân biệt chữ hoa/thường, khớp tiếng Việt không dấu, cắt dấu cách thừa hai đầu và gộp khoảng trắng thừa giữa các chữ. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Thành một dòng trong mục Ngoài phạm vi ghi rõ đợt này chưa tìm theo tên người phụ trách (ô tìm chỉ so khớp trên trường `title`). |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Thành các tiêu chí chấp nhận kiểm lọc riêng lẻ theo người phụ trách, trạng thái `done`, khoảng ngày `due_date` và kiểm kết hợp nhiều bộ lọc cùng lúc (thỏa đồng thời mọi điều kiện đang bật). |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Thành tiêu chí chấp nhận kiểm khi lọc theo khoảng hạn (từ ngày / đến ngày) thì loại các việc có `due_date` là `null` khỏi kết quả. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Thành tiêu chí chấp nhận kiểm khi tham số tìm kiếm có giá trị rỗng (hoặc chỉ toàn dấu cách) thì coi như chưa tìm và trả danh sách đầy đủ theo các bộ lọc khác (nếu có). |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Thành tiêu chí chấp nhận kiểm khi không có việc nào khớp điều kiện tìm hoặc lọc thì trả HTTP 200 kèm mảng rỗng `[]` thay vì báo lỗi 404. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Thành tiêu chí chấp nhận kiểm khi client gửi tên tham số truy vấn lạ (server không hỗ trợ) thì trả HTTP 400 với mã lỗi `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Thành tiêu chí chấp nhận kiểm phản hồi HTTP 200 giữ nguyên dạng mảng JSON các đối tượng việc với đủ 5 trường (`id`, `title`, `assignee_id`, `due_date`, `done`) như hiện tại. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Thành một dòng trong mục Ngoài phạm vi ghi rõ chưa làm sắp xếp (sort) và chia trang (pagination), giữ nguyên thứ tự danh sách hiện nay. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua không đưa vào spec vì đây là tin nhắn sinh hoạt cá nhân trong nhóm, không liên quan đến yêu cầu tính năng. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số truy vấn mới trên `GET /tasks` (ô tìm kiếm, người phụ trách, hạn từ ngày, hạn đến ngày) sẽ đặt là gì trong `docs/api.md` (ví dụ `q`, `assignee_id`, `due_from`, `due_to`)?
- Khi lọc hạn "từ ngày ... đến ngày ...", hai ngày biên có được tính gộp vào kết quả (so sánh `>=` và `<=`) không, và app có được phép chỉ gửi một đầu mốc (chỉ gửi từ ngày hoặc chỉ gửi đến ngày) không?
- Nếu người dùng gửi mốc "từ ngày" lớn hơn "đến ngày" (ví dụ từ `2026-12-15` đến `2026-12-10`), API trả lỗi HTTP 400 `INVALID_QUERY` hay trả mảng rỗng `[]`?
- Khi giá trị tham số lọc không hợp lệ (ví dụ ngày sai định dạng hoặc không tồn tại như `2026-02-30`, mã người phụ trách không phải số nguyên dương) hoặc truyền mã thành viên không có trong `members.json` (ví dụ `99`), API trả `400 INVALID_QUERY` thống nhất hay dùng mã lỗi riêng / trả mảng rỗng?
- Nếu các tham số lọc (ngoài ô tìm kiếm, như người phụ trách, `done` hoặc ngày hạn) được gửi với chuỗi rỗng (ví dụ `?assignee_id=` hoặc `?due_from=`), server sẽ bỏ qua bộ lọc đó hay trả lỗi `400 INVALID_QUERY`?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): Request Review

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [x] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [x] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [x] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
