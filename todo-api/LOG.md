# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Đinh Trọng An
- Lớp: PTIT_CNTT1
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `docs/api.md`, `src/routes/tasks.js`, `src/utils/input.js`, `data/tasks.json`. Hỏi: "Hà và chị Linh cần tìm kiếm và lọc danh sách việc để làm gì trên app?" | Câu mở | "Hà: App sắp có màn hình 'Việc của nhóm' với một ô tìm việc và mấy nút lọc. Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó." | Lời Hà |
| 2 | Hỏi: "Ô tìm kiếm nên tìm theo những trường nào và xử lý chữ hoa/thường, tiếng Việt không dấu, khoảng trắng thừa ra sao? (A) Chỉ tìm trong `title`, bỏ dấu, không phân biệt hoa thường, gộp khoảng trắng thừa (khuyên dùng); (B) Tìm cả trong `title` lẫn tên người phụ trách." | Lựa chọn | "Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ('dang nhap'), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." | Lời chị Linh |
| 3 | Hỏi: "Cần những nút lọc nào và khi bật nhiều lọc cùng lúc thì kết hợp AND hay OR? Việc chưa đặt hạn (`due_date: null`) xử lý thế nào khi lọc theo hạn? Đề xuất: lọc `assignee_id`, `done`, `due_from`..`due_to` kết hợp AND, loại việc `due_date: null`." | Lựa chọn | "Hà: Nút lọc gồm theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (API đã có), và theo hạn 'từ ngày ... đến ngày ...'. Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời Hà |
| 4 | Hỏi: "Khi tham số tìm rỗng (`q=`), không tìm thấy kết quả, hoặc app gửi tham số lạ/sai giá trị thì server nên trả về gì? Đề xuất: `q=` trả toàn bộ danh sách, không thấy trả `[]`, tham số lạ hoặc sai giá trị trả 400 `INVALID_QUERY`." | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng, lúc đó hiện cả danh sách như chưa tìm. Không tìm thấy gì thì trả mảng rỗng. App rẽ nhánh theo mã lỗi như hiện nay (`done=maybe` đang trả 400 `INVALID_QUERY`); gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 5 | Đề xuất 2 cách làm: Cách 1 thêm tham số query (`q`, `assignee_id`, `due_from`, `due_to`, giữ `done`) vào `GET /tasks`, giữ nguyên mảng việc trả về, đặt hàm lọc ở `src/utils/` (khuyên dùng); Cách 2 tạo route mới `POST /tasks/search`. Hỏi: "Bạn chọn cách nào?" | Cách làm | "Cách 1. Tên tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` viết snake_case đúng `AGENTS.md`, và `due_from > due_to` cũng trả 400 `INVALID_QUERY`." | Mình quyết (giữ hợp đồng GET /tasks, đúng quy ước snake_case trong AGENTS.md) |
| 6 | Trình bày lại thiết kế gồm phạm vi tìm/lọc, danh sách tham số, các trường hợp biên, lỗi `INVALID_QUERY`, định dạng phản hồi mảng việc và ngoài phạm vi (chưa sắp xếp, chưa chia trang). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng rồi. Hà xác nhận phản hồi giữ nguyên dạng mảng việc như `GET /tasks` hiện nay; chị Linh xác nhận lần này chưa cần sắp xếp hay chia trang, thứ tự cứ như danh sách hiện nay. Bạn ghi spec vào `docs/specs/task-search-filter.md`." | Đồng ý đề xuất |
| 7 | Báo đã ghi spec vào `docs/specs/task-search-filter.md`, chưa sửa tệp mã nào khác, chưa lập plan, chờ duyệt. | Khác | (Dừng để duyệt spec theo `check.mjs` và đối chiếu `requester-notes.md` trước khi phản hồi) | Đồng ý đề xuất |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Mở rộng trực tiếp `GET /tasks` với 5 tham số query viết `snake_case`: `q`, `done`, `assignee_id`, `due_from`, `due_to`; cập nhật bảng hợp đồng trong `docs/api.md` khi triển khai (đề xuất của agent mình đồng ý, lời Hà).
- `q` chỉ tìm theo một phần tên việc (`title`), không tìm theo tên người phụ trách; so khớp không phân biệt chữ hoa/thường, bỏ dấu tiếng Việt (kể cả `đ`/`Đ`), bỏ khoảng trắng đầu/cuối và gộp nhiều khoảng trắng liên tiếp (lời chị Linh, lời Hà).
- Khi `q` rỗng (`q=` hoặc chỉ có khoảng trắng), coi như không tìm kiếm và trả danh sách theo các bộ lọc còn lại (hoặc toàn bộ 6 việc nếu không bật lọc khác) (lời Hà).
- Lọc theo `assignee_id` (số nguyên dương, kiểm bằng `parseId`), `done` (`true`/`false`, kiểm bằng `parseFlag` như hiện nay), và khoảng hạn `due_from` / `due_to` (`YYYY-MM-DD`, tính cả hai đầu mút, kiểm bằng `isValidDate`); có thể gửi riêng `due_from` hoặc riêng `due_to` (lời Hà, mình quyết).
- Khi lọc theo `due_from` hoặc `due_to`, các việc chưa đặt hạn (`due_date: null`, như việc `#4`) bị loại khỏi kết quả (lời chị Linh).
- Bật nhiều tham số lọc và tìm kiếm cùng lúc thì kết hợp theo điều kiện AND (kết quả phải thỏa tất cả điều kiện đang bật) (lời Hà).
- Không có việc nào khớp thì trả HTTP 200 kèm mảng rỗng `[]`; giữ nguyên cấu trúc mảng việc và thứ tự như `GET /tasks` hiện nay (lời Hà, lời chị Linh).
- Gửi tham số query lạ (không nằm trong 5 tham số hỗ trợ), giá trị sai (`done=maybe`, `assignee_id` không phải số nguyên dương, ngày không có thật hoặc sai dạng `YYYY-MM-DD`, hoặc `due_from > due_to`) đều trả HTTP 400 với mã lỗi có sẵn `INVALID_QUERY` qua `sendError` (lời Hà, mình quyết theo `AGENTS.md`).
- Ngoài phạm vi lần này: chưa sắp xếp, chưa chia trang, chưa tìm theo tên người phụ trách, chưa làm giao diện app di động (lời chị Linh, lời Hà).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt (22 tiêu chí, đủ 7/7 loại trường hợp biên).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự đối chiếu tay (AI-0) toàn bộ 22 tiêu chí với `starter/requester-notes.md` và đếm từng việc trên `data/tasks.json` (`#1`–`#6`), đảm bảo bao phủ rõ trường hợp chữ `đ`/`Đ` (`q=dat phong` → `#4`), `q=Linh` → `[]` (không tìm theo tên người phụ trách), `assignee_id=1` kèm khoảng hạn → `[]` (loại `due_date: null`), và `due_from > due_to` → HTTP 400 `INVALID_QUERY`.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (4 task liên tiếp 1..4, độ phủ 21/21 tiêu chí truy vấn của spec, không có câu kiểm mơ hồ, đúng thứ tự phụ thuộc).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Tách rõ 4 task nhỏ (Task 1 chuẩn hóa chuỗi, Task 2 kiểm tra tham số query, Task 3 lọc và nối vào `handleListTasks`, Task 4 cập nhật `docs/api.md` và viết test mới), không gom hết vào một task; mọi task đều có lệnh `Run:` + `Expected:` cụ thể và dừng để đọc diff (không tự commit theo `AGENTS.md`).

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 6 | 0 | Không |
| Plan | 1 | 0 | Không |
