# Tìm kiếm và lọc danh sách việc Implementation Plan

**Spec:** `docs/specs/task-search-filter.md`

> Plan lập từ spec đã duyệt. Làm xong từng task thì dừng để Nam đọc diff, không tự commit (theo `AGENTS.md`). Không sửa `data/`, `scripts/`, `tools/task-board/`, `package.json`, hay các tệp test có sẵn.

**Goal:** Mở rộng `GET /tasks` hỗ trợ 5 tham số query `q`, `done`, `assignee_id`, `due_from`, `due_to` kết hợp AND, chuẩn hóa tìm kiếm tiếng Việt không dấu, loại việc `due_date: null` khi lọc theo hạn, và trả HTTP 400 `INVALID_QUERY` khi gặp tham số lạ hoặc giá trị sai.

**Architecture:** Tách xử lý chuỗi tiếng Việt vào `src/utils/text.js`, tách kiểm tra tham số và lọc vào `src/utils/task-filter.js` (tái sử dụng `parseId`, `parseFlag`, `isValidDate`), nối gọn vào `handleListTasks` trong `src/routes/tasks.js`, rồi cập nhật `docs/api.md` và thêm bộ test mới trong `test/tasks-search-filter.test.js`.

**Tech Stack:** Node 22, CommonJS, `node:http`, `node:test`, không cài thêm gói npm.

## Global Constraints

- Tham số và trường JSON viết `snake_case` (`assignee_id`, `due_from`, `due_to`, `due_date`).
- Tệp mới trong `src/` đặt tên viết thường nối gạch ngang (`text.js`, `task-filter.js`); `src/routes/*.js` chỉ xuất hàm `handle + Động từ + Danh từ`.
- Lỗi trả bằng `sendError(res, 400, 'INVALID_QUERY', message)` (dùng lại mã lỗi có sẵn trong `docs/api.md`).
- Không sửa `data/`, không sửa test có sẵn (`test/tasks.test.js`, `test/reports.test.js`), không tự commit.

---

### Task 1: Chuẩn hóa văn bản tiếng Việt và khớp tên việc

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: không phụ thuộc task trước.
- Produces:
  - `normalizeText(text) -> string`: chuẩn hóa NFD, bỏ dấu tiếng Việt, đổi `đ`/`Đ` thành `d`, đổi chữ thường, cắt khoảng trắng đầu/cuối và gộp nhiều khoảng trắng liên tiếp thành một dấu cách.
  - `matchesTitle(title, query) -> boolean`: trả `true` nếu `normalizeText(query)` rỗng; ngược lại trả `normalizeText(title).includes(normalizeText(query))`.

- [ ] **Step 1: Tạo `src/utils/text.js`**
  - Xuất hai hàm thuần `normalizeText` và `matchesTitle` theo chữ ký ở mục Interfaces.
  - Nếu đầu vào không phải chuỗi, ép chuỗi an toàn hoặc trả chuỗi rỗng.
- [ ] **Step 2: Kiểm tra trên `data/tasks.json`**

Run: `node -e "const { matchesTitle } = require('./src/utils/text'); const t = require('./data/tasks.json'); const ids = q => t.filter(x => matchesTitle(x.title, q)).map(x => x.id).join(','); console.log(ids('đăng nhập'), '|', ids('ĐĂNG NHẬP'), '|', ids('dang nhap'), '|', ids('dat phong'), '|', ids('  đăng   nhập  '), '|', ids(''), '|', ids('Linh'));"`
Expected: `1,5 | 1,5 | 1,5 | 4 | 1,5 | 1,2,3,4,5,6 | `

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không tự commit theo `AGENTS.md`)

---

### Task 2: Phân tích và kiểm tra hợp lệ tham số query cho `GET /tasks`

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` trong `src/utils/input.js`; `isValidDate` trong `src/utils/date.js`.
- Produces:
  - `ALLOWED_TASK_PARAMS`: tập 5 tên tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`.
  - `parseTaskFilters(query) -> { ok: true, filters } | { ok: false, message }`:
    - Từ chối ngay bất kỳ khóa nào không thuộc `ALLOWED_TASK_PARAMS`.
    - `q`: nếu có và sau khi `trim()` khác rỗng thì lưu chuỗi thô; nếu rỗng hoặc toàn khoảng trắng thì bỏ qua (`q: null`).
    - `done`: kiểm bằng `parseFlag`; `undefined` → `{ ok: false, message }`.
    - `assignee_id`: kiểm bằng `parseId`; `null` → `{ ok: false, message }`.
    - `due_from`, `due_to`: kiểm bằng `isValidDate`; `false` → `{ ok: false, message }`; nếu cả hai đều có và `due_from > due_to` → `{ ok: false, message }`.

- [ ] **Step 1: Tạo `src/utils/task-filter.js` với `ALLOWED_TASK_PARAMS` và `parseTaskFilters`**
  - Kiểm tra lần lượt danh sách khóa lạ và từng tham số hợp lệ, trả thông báo tiếng Việt rõ ràng khi sai.
- [ ] **Step 2: Kiểm tra các trường hợp hợp lệ và không hợp lệ**

Run: `node -e "const { parseTaskFilters } = require('./src/utils/task-filter'); const p = s => parseTaskFilters(new URLSearchParams(s)); console.log(p('q=').ok, p('q=&done=true').filters.done, p('keyword=demo').ok, p('assignee_id=abc').ok, p('due_from=2026-02-30').ok, p('due_from=2026-12-20&due_to=2026-12-10').ok, p('done=maybe').ok);"`
Expected: `true true false false false false false`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không tự commit theo `AGENTS.md`)

---

### Task 3: Lọc danh sách việc và nối vào `handleListTasks`

**Files:**
- Modify: `src/utils/task-filter.js`
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `matchesTitle` (Task 1); `parseTaskFilters` (Task 2); `sendJson`, `sendError` trong `src/utils/http.js`; `readTasks` trong `src/store.js`.
- Produces:
  - `filterTasks(tasks, filters) -> Task[]` trong `src/utils/task-filter.js`: giữ thứ tự gốc của `tasks`, kết hợp AND mọi bộ lọc đang bật; khi có `due_from` hoặc `due_to` thì loại các việc có `due_date === null`.
  - `handleListTasks(req, res, params, query)` trong `src/routes/tasks.js`: gọi `parseTaskFilters(query)`, lỗi trả `sendError(res, 400, 'INVALID_QUERY', result.message)`, hợp lệ trả `sendJson(res, 200, filterTasks(readTasks(), result.filters))`.

- [ ] **Step 1: Bổ sung `filterTasks(tasks, filters)` vào `src/utils/task-filter.js`**
  - Dùng `matchesTitle` từ Task 1 cho `filters.q`.
  - So sánh ngày `due_date >= due_from` và `due_date <= due_to` (chuỗi `YYYY-MM-DD` có thể so thứ tự từ điển trực tiếp), chỉ giữ việc có `task.due_date !== null` khi lọc theo hạn.
- [ ] **Step 2: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**
  - Thay khối kiểm `done` cũ bằng gọi `parseTaskFilters(query)` và `filterTasks(readTasks(), result.filters)`.
  - Không xuất thêm hàm không đúng quy ước `handle...` ra `module.exports` của `src/routes/tasks.js`.
- [ ] **Step 3: Kiểm tra từng tiêu chí tìm kiếm, lọc và báo lỗi bằng `try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, việc `#4`

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?q=Linh"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, việc `#2, #3`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2, #3, #5`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, việc `#3, #6`

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, việc `#1, #2`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-01&due_to=2026-12-31"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-08&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2, #3`

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"`
Expected: HTTP 200, việc `#5`

Run: `node scripts/try-request.js GET "/tasks?q=&done=true"`
Expected: HTTP 200, việc `#1`

Run: `node scripts/try-request.js GET "/tasks?keyword=demo"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 4: Dừng để Nam đọc diff** (không tự commit theo `AGENTS.md`)

---

### Task 4: Cập nhật tài liệu API và thêm bộ test tự động

**Files:**
- Modify: `docs/api.md`
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks` đã mở rộng (Task 3); `startApp` trong `test/test-helpers.js`.
- Produces: dòng `GET /tasks` trong `docs/api.md` ghi đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`; bộ test tự động `test/tasks-search-filter.test.js` không sửa các tệp test có sẵn.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md`**
  - Ghi rõ các tham số tùy chọn `q`, `done`, `assignee_id`, `due_from`, `due_to`, hành vi kết hợp AND, loại việc chưa đặt hạn khi lọc theo hạn, và lỗi `400 INVALID_QUERY` cho tham số lạ hoặc sai giá trị.
- [ ] **Step 2: Tạo `test/tasks-search-filter.test.js`**
  - Dùng `startApp` với dữ liệu riêng (không đọc hay sửa `data/`).
  - Kiểm đủ các trường hợp: tìm có dấu, hoa/thường, không dấu (gồm `đ`/`Đ`), thừa khoảng trắng, `q=` rỗng, không có kết quả (`[]`), lọc `assignee_id`, lọc `due_from`/`due_to` loại `due_date: null`, kết hợp nhiều bộ lọc, tham số lạ và các đầu vào sai trả 400 `INVALID_QUERY`.
- [ ] **Step 3: Kiểm tra hồi quy và trạng thái dữ liệu**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test cũ (6 test) và test mới đều qua (`fail 0`)

Run: `git status --short data/`
Expected: không in gì (`data/` giữ nguyên không thay đổi)

- [ ] **Step 4: Dừng để Nam đọc diff** (không tự commit theo `AGENTS.md`)
