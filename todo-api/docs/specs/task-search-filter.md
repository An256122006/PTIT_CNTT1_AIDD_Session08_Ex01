# Spec: tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 16/12/2026 · Người viết: Đinh Trọng An (cùng Antigravity sau hỏi đáp) · Người duyệt: Đinh Trọng An · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story

Là thành viên nhóm chị Linh sử dụng app di động, mình muốn tìm kiếm việc theo tên và lọc theo người phụ trách, trạng thái hoàn thành, và khoảng hạn hoàn thành trên `GET /tasks`, để nhanh chóng tìm đúng việc cần xử lý và theo dõi tiến độ từng người trong buổi họp tuần.

## Tiêu chí chấp nhận

Chạy ở thư mục repo `todo-api`, dữ liệu là `data/tasks.json` hiện có (việc `#1` đến `#6`). Phản hồi giữ nguyên dạng mảng việc JSON như `GET /tasks` hiện nay và giữ nguyên thứ tự gốc. Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).

1. Tìm theo một phần tên việc có dấu: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc `#1, #5`.
2. Tìm không phân biệt chữ hoa, chữ thường (Caps Lock): `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, việc `#1, #5`.
3. Tìm khi gõ không dấu tiếng Việt: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc `#1, #5`.
4. Tìm không dấu với chữ `đ`/`Đ`: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc `#4`.
5. Tìm khi thừa khoảng trắng ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "` → HTTP 200, việc `#1, #5`.
6. Tham số tìm rỗng (người dùng xóa hết chữ trong ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`.
7. Tìm không có kết quả (gõ tên người phụ trách — `q` chỉ tìm trong tên việc): `node scripts/try-request.js GET "/tasks?q=Linh"` → HTTP 200, mảng rỗng `[]`.
8. Lọc theo người phụ trách (`assignee_id`): `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, việc `#2, #3`.
9. Lọc theo người phụ trách không có việc nào: `node scripts/try-request.js GET "/tasks?assignee_id=99"` → HTTP 200, mảng rỗng `[]`.
10. Lọc theo khoảng hạn `due_from` và `due_to` (tính cả hai đầu mút, loại việc chưa đặt hạn `#4`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc `#2, #3, #5`.
11. Lọc chỉ có `due_from` (từ ngày đó trở đi, loại việc `due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, việc `#3, #6`.
12. Lọc chỉ có `due_to` (đến hết ngày đó, loại việc `due_date: null`): `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, việc `#1, #2`.
13. Việc chưa đặt hạn (`due_date: null`) không nằm trong kết quả lọc theo hạn: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-01&due_to=2026-12-31"` → HTTP 200, mảng rỗng `[]`.
14. Kết hợp lọc theo người phụ trách và hạn trong tuần (họp sáng thứ Hai của chị Linh): `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-08&due_to=2026-12-14"` → HTTP 200, việc `#2, #3`.
15. Kết hợp nhiều bộ lọc (tìm kiếm không dấu + trạng thái `done` + người phụ trách): `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"` → HTTP 200, việc `#5`.
16. Kết hợp tham số `q` rỗng với bộ lọc trạng thái: `node scripts/try-request.js GET "/tasks?q=&done=true"` → HTTP 200, việc `#1`.
17. Tham số lạ (không hỗ trợ, ví dụ gõ nhầm tên tham số): `node scripts/try-request.js GET "/tasks?keyword=demo"` → HTTP 400, mã lỗi `INVALID_QUERY`.
18. Đầu vào sai cho `assignee_id` (không phải số nguyên dương): `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Đầu vào sai cho ngày hạn (`due_from` không có thật): `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY`.
20. Khoảng ngày ngược (`due_from` lớn hơn `due_to`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
21. Đầu vào sai cho `done` giữ nguyên hành vi hiện có: `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.
22. Giữ phần cũ chạy đúng và không đổi dữ liệu thật: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết (`pass 6`, `fail 0`); `git status --short data/` không in gì.

## Ngoài phạm vi

- Sắp xếp danh sách việc (giữ nguyên thứ tự hiện nay theo `data/tasks.json`).
- Chia trang (pagination) hoặc đổi cấu trúc JSON phản hồi từ mảng sang object bọc.
- Tìm kiếm theo tên người phụ trách (`q` chỉ tìm trong trường `title`).
- Giao diện ô tìm kiếm và nút lọc trên app di động (việc của Hà).
- Lưu lịch sử tìm kiếm hoặc bộ lọc mặc định của từng người dùng.

## Hợp đồng tham số `GET /tasks`

| Tham số | Kiểu / Định dạng | Hành vi | Khi sai / rỗng |
|---|---|---|---|
| `q` | Chuỗi từ khóa | Tìm chuỗi con trong `title` sau khi chuẩn hóa (bỏ dấu tiếng Việt kể cả `đ`/`Đ`, đổi chữ thường, bỏ khoảng trắng đầu/cuối, gộp nhiều khoảng trắng liên tiếp) | Rỗng hoặc chỉ gồm khoảng trắng thì bỏ qua (không lọc theo `q`) |
| `done` | `true` \| `false` | Lọc theo trạng thái hoàn thành (`parseFlag`) | Giá trị khác → HTTP 400 `INVALID_QUERY` |
| `assignee_id` | Số nguyên dương | Lọc việc có `assignee_id` bằng giá trị truyền vào (`parseId`) | Không phải số nguyên dương → HTTP 400 `INVALID_QUERY` |
| `due_from` | `YYYY-MM-DD` | Giữ việc có `due_date !== null` và `due_date >= due_from` (`isValidDate`) | Ngày sai dạng hoặc không có thật → HTTP 400 `INVALID_QUERY` |
| `due_to` | `YYYY-MM-DD` | Giữ việc có `due_date !== null` và `due_date <= due_to` (`isValidDate`); nếu có cả `due_from` thì yêu cầu `due_from <= due_to` | Ngày sai dạng, không có thật, hoặc `due_from > due_to` → HTTP 400 `INVALID_QUERY` |
| Tham số khác | Không hỗ trợ | Từ chối mọi tham số ngoài 5 tham số trên | HTTP 400 `INVALID_QUERY` |

## Ràng buộc (từ `AGENTS.md`)

- Giữ nguyên Node 22, CommonJS, `node:http`, không cài thêm gói npm.
- Tên tham số viết `snake_case` (`assignee_id`, `due_from`, `due_to`); tên tệp mới trong `src/` viết thường nối gạch ngang; hàm route trong `src/routes/*.js` chỉ xuất dạng `handle + Động từ + Danh từ`.
- Tái sử dụng các hàm có sẵn trong `src/utils/` (`parseId`, `parseFlag`, `isValidDate`, `sendJson`, `sendError`).
- Lỗi dùng `sendError(res, 400, 'INVALID_QUERY', ...)` (mã lỗi có sẵn trong `docs/api.md`).
- Khi triển khai, cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/` và không sửa các tệp test có sẵn (thêm test mới vào tệp riêng trong `test/`).
