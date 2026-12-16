# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Đinh Trọng An
- Lớp: PTIT_CNTT1
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: là ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu; cho chọn xếp theo tên nữa" | `git show a2defd3:docs/specs/sort-tasks.md` dòng 7 khớp `cat ../linh-request.txt` dòng 2 |
| `docs/specs/sort-tasks.md` dòng 14–15 (Tiêu chí 4 và 5) | Dữ liệu | Giữ | Khớp hành vi hiện tại (`GET /tasks` trả đủ `#1..#6`) và lệnh `npm run check` theo `AGENTS.md` | `node scripts/try-request.js GET /tasks` trả HTTP 200 với đủ 6 việc `#1, #2, #3, #4, #5, #6`; `npm run check` in `Kiểm tên: 0 lỗi.` và `pass 6` |
| `docs/plans/sort-tasks.md` dòng 11, 13–17 (đường dẫn Spec và Global Constraints) | Mã | Giữ | Trỏ đúng `docs/specs/sort-tasks.md`, giữ quy ước đặt tên kebab-case, không sửa `data/` và không tự commit đúng `AGENTS.md` | `cat AGENTS.md` đối chiếu `git show f476d44:docs/plans/sort-tasks.md` dòng 11–17 |
| `docs/specs/sort-tasks.md` dòng 11–12 (Tiêu chí 1 và 2: `sort=due_date`, `sort=-due_date`) | Dữ liệu | Sửa | Bỏ sót việc `#4` có `due_date: null`, chỉ ghi 5 việc `#1,#2,#5,#3,#6`. Sửa để trả đủ 6 việc với `#4` xếp cuối (ghi rõ đề xuất chờ chị Linh duyệt) | `node scripts/try-request.js GET /tasks` cho thấy `data/tasks.json` có 6 việc, trong đó việc `#4` (`"Đặt phòng họp tầng 3"`) có `"due_date": null` |
| `docs/specs/sort-tasks.md` dòng 13 (Tiêu chí 3: `sort=title`) | Dữ liệu | Sửa | Agent xếp `#4` ("Đặt phòng họp tầng 3") ở cuối sau `#6` ("Viết...") theo mã Unicode thô thay vì thứ tự tiếng Việt (chữ `Đ` đứng sau `D`, trước `G`). Sửa thành `#2, #1, #4, #3, #5, #6` và bổ sung `-title` | `node -e "const t = require('./data/tasks.json'); console.log([...t].sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id).join(','));"` in `2,1,4,3,5,6` (còn so `<` thô in `2,1,3,5,6,4`) |
| `docs/specs/sort-tasks.md` dòng 9–15 (thiếu tiêu chí kết hợp `done=false` và `sort`) | Yêu cầu | Sửa | Hà nói rõ trong phiên brainstorm "App hay gọi kèm done=false" nhưng spec không có tiêu chí kết hợp `done=false` với `sort`. Đã bổ sung tiêu chí 5 (`#2,#5,#3,#6,#4`) và tiêu chí 6 (`#2,#4,#3,#5,#6`) | `cat ../agent-session.txt` dòng 9 ghi `"App hay gọi kèm done=false."` và `node scripts/try-request.js GET "/tasks?done=false"` trả 5 việc `#2, #3, #4, #5, #6` |
| `docs/specs/sort-tasks.md` dòng 9–15 (thiếu tiêu chí báo lỗi `sort` sai và `sort=` rỗng) | Mã | Sửa | Hà yêu cầu "Gửi sort sai thì báo lỗi như done=maybe", trong mã `done=maybe` trả HTTP 400 `INVALID_QUERY`, nhưng spec bỏ sót hoàn toàn. Đã thêm tiêu chí 7 (`sort=priority`) và tiêu chí 8 (`sort=`) trả HTTP 400 `INVALID_QUERY` | `git grep -n "INVALID_QUERY" src` in `src/routes/tasks.js:11: if (done === undefined) return sendError(res, 400, 'INVALID_QUERY', ...)` |
| `docs/plans/sort-tasks.md` dòng 31, 35–36 (Task 1 `compareByDue` và lệnh kiểm) | Dữ liệu | Sửa | Bước 1 gọi `localeCompare` thẳng lên `due_date` sẽ lỗi `TypeError` khi gặp `null`, còn lệnh `Run:` lọc `.filter(x => x.due_date)` để giấu việc `#4`. Sửa Task 1 xử lý `due_date: null`, thêm `parseSort` và `compareByTitle` dùng `'vi'`, kiểm đủ cả 6 việc | `git grep -n "Run:\|Expected:" docs/plans/sort-tasks.md` (trước khi sửa) dòng 35 có `.filter(x => x.due_date)` chỉ in `1,2,5,3,6` |
| `docs/plans/sort-tasks.md` dòng 43–59 (Task 2 gộp quá nhiều việc, dùng so chuỗi thô, `Expected` mơ hồ) | Đối chiếu | Sửa | Bước 1 nhồi đọc `sort`, xếp hạn, xếp tên (bằng so chuỗi thô sai chữ `Đ`), báo lỗi và sửa `docs/api.md`; dòng 59 ghi `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong.` không so được. Tách cập nhật `docs/api.md` + test sang Task 3 và ghi đủ 9 lệnh `try-request.js` kèm `#id` / `INVALID_QUERY` cụ thể ở Task 2 | `git grep -n "Run:\|Expected:" docs/plans/sort-tasks.md` (trước khi sửa) dòng 59 in `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong.` |
| `docs/plans/sort-tasks.md` dòng 63–68 (Task 3 "Kiểm tra lại toàn bộ") | Đối chiếu | Loại bỏ | Task giả không đổi tệp, không có `Run:`/`Expected:`, dùng câu mơ hồ "đảm bảo mọi thứ hoạt động đúng, không có lỗi gì" và cụm "Kiểm tra lại toàn bộ". Loại bỏ hoàn toàn và thay bằng Task 3 thật: cập nhật `docs/api.md`, viết `test/tasks-sort.test.js`, kiểm bằng `npm run check` và `git status --short data/` | `git show f476d44:docs/plans/sort-tasks.md` dòng 63–68 không có bất kỳ dòng `Run:` hay `Expected:` nào |
