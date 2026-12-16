# Spec: sắp xếp danh sách việc (`GET /tasks`)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt và sửa sau phản biện: Đinh Trọng An · Trạng thái: đã sửa sau phản biện, chờ chị Linh duyệt các đề xuất biên
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo `todo-sort`, dữ liệu là `data/tasks.json` hiện có (đủ 6 việc `#1` đến `#6`, trong đó việc `#4` có `due_date: null` và tên bắt đầu bằng chữ `Đ`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự (hoặc mã lỗi).

1. Xếp theo hạn tăng dần, hạn sớm trước (đề xuất việc chưa đặt hạn `due_date: null` xếp cuối, đồng hạng giữ thứ tự `id` tăng dần — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, đủ 6 việc `#1, #2, #5, #3, #6, #4`.
2. Xếp theo hạn giảm dần, hạn muộn trước (đề xuất việc chưa đặt hạn `due_date: null` vẫn xếp cuối — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, đủ 6 việc `#6, #3, #5, #2, #1, #4`.
3. Xếp theo tên tiếng Việt từ A đến Z (`localeCompare(..., 'vi')`, chữ `Đ` đứng sau `D`, trước `G`): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, đủ 6 việc `#2, #1, #4, #3, #5, #6`.
4. Xếp theo tên tiếng Việt ngược từ Z đến A (đề xuất hỗ trợ `-title` nhất quán với quy ước dấu trừ là xếp ngược của Hà — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, đủ 6 việc `#6, #5, #3, #4, #1, #2`.
5. Kết hợp lọc `done=false` và xếp theo hạn tăng dần (lời Hà: app hay gọi kèm `done=false`): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, 5 việc `#2, #5, #3, #6, #4` (không có `#1` vì đã xong).
6. Kết hợp lọc `done=false` và xếp theo tên tăng dần: `node scripts/try-request.js GET "/tasks?done=false&sort=title"` → HTTP 200, 5 việc `#2, #4, #3, #5, #6`.
7. Giá trị `sort` không hỗ trợ (lời Hà: báo lỗi như `done=maybe`): `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
8. Tham số `sort` rỗng (đề xuất báo lỗi nhất quán với `done=` — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY`.
9. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, đủ 6 việc `#1, #2, #3, #4, #5, #6` theo số việc.
10. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết (`pass 6`, `fail 0`); `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận bốn giá trị: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà; `-title` là đề xuất cho nhất quán, chờ chị Linh duyệt).
- Việc chưa có hạn (`due_date: null`, như việc `#4`) không bị loại khỏi danh sách mà luôn xếp cuối khi xếp theo `due_date` hay `-due_date` (đề xuất, chờ chị Linh duyệt).
- Hai việc trùng hạn (hoặc cùng chưa đặt hạn, hoặc trùng tên) giữ thứ tự theo `id` tăng dần để kết quả ổn định (đề xuất, chờ chị Linh duyệt).
- Xếp theo tên dùng thứ tự bảng chữ cái tiếng Việt (`localeCompare(..., 'vi')`) để chữ `Đ` (`#4 "Đặt phòng họp tầng 3"`) đứng sau `D`, trước `G`.
- Khi gọi kèm `done=true` hoặc `done=false`, lọc theo `done` trước rồi xếp kết quả còn lại (lời Hà).
- Gửi `sort` rỗng hoặc giá trị ngoài danh sách cho phép trả HTTP 400, mã lỗi `INVALID_QUERY` qua `sendError` (lời Hà; trường hợp `sort=` rỗng chờ chị Linh duyệt).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn (`INVALID_QUERY`); dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn (thêm test mới vào tệp riêng trong `test/`); không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
