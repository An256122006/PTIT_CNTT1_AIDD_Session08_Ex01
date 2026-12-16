# Plan tự viết: tìm kiếm và lọc `GET /tasks`

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Hàm chuẩn hóa chuỗi tìm kiếm tiếng Việt

**Files:**
- Create: `src/utils/search.js`

**Interfaces:**
- Consumes: không phụ thuộc task trước.
- Produces: `normalizeSearchText(text) -> string`, `matchesSearch(title, query) -> boolean`.

- [ ] **Step 1: Tạo `src/utils/search.js`**
  - `normalizeSearchText(text)`: chuẩn hóa NFD, bỏ dấu thanh/mũ, đổi `đ`/`Đ` thành `d`, đổi chữ thường, bỏ khoảng trắng đầu/cuối và gộp nhiều khoảng trắng liên tiếp thành một dấu cách.
  - `matchesSearch(title, query)`: trả `true` nếu `normalizeSearchText(query)` rỗng; ngược lại kiểm `normalizeSearchText(title).includes(normalizeSearchText(query))`.
- [ ] **Step 2: Kiểm tra**

Run: `node -e "const { matchesSearch } = require('./src/utils/search'); const t = require('./data/tasks.json'); console.log(t.filter(x => matchesSearch(x.title, 'dang nhap')).map(x => x.id).join(','), t.filter(x => matchesSearch(x.title, 'dat phong')).map(x => x.id).join(','), t.filter(x => matchesSearch(x.title, '  ĐĂNG   NHẬP  ')).map(x => x.id).join(','));"`
Expected: `1,5 4 1,5`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để đọc diff (không commit)**

### Task 2: Đọc, kiểm tra tham số query và lọc danh sách việc

**Files:**
- Create: `src/utils/task-query.js`

**Interfaces:**
- Consumes: `matchesSearch` (Task 1), `parseId` và `parseFlag` trong `src/utils/input.js`, `isValidDate` trong `src/utils/date.js`.
- Produces: `parseTaskQuery(query) -> { ok: true, filters } | { ok: false, message }`, `applyTaskFilters(tasks, filters) -> Task[]`.

- [ ] **Step 1: Tạo `src/utils/task-query.js`**
  - `parseTaskQuery(query)`: từ chối mọi tham số ngoài `q`, `done`, `assignee_id`, `due_from`, `due_to`; kiểm `done` bằng `parseFlag`, `assignee_id` bằng `parseId`, `due_from` và `due_to` bằng `isValidDate`, và từ chối nếu `due_from > due_to`. Riêng `q` rỗng thì bỏ qua.
  - `applyTaskFilters(tasks, filters)`: lọc kết hợp AND theo `q`, `done`, `assignee_id`, `due_from`, `due_to`; khi có `due_from` hoặc `due_to` thì loại các việc có `due_date === null`.
- [ ] **Step 2: Kiểm tra**

Run: `node -e "const { parseTaskQuery, applyTaskFilters } = require('./src/utils/task-query'); const t = require('./data/tasks.json'); const ok = parseTaskQuery(new URLSearchParams('assignee_id=2&due_from=2026-12-08&due_to=2026-12-14')); const bad = parseTaskQuery(new URLSearchParams('keyword=demo')); console.log(applyTaskFilters(t, ok.filters).map(x => x.id).join(','), bad.ok);"`
Expected: `2,3 false`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để đọc diff (không commit)**

### Task 3: Nối vào `handleListTasks`, cập nhật `docs/api.md` và viết test

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`
- Create: `test/tasks-filter.test.js`

**Interfaces:**
- Consumes: `parseTaskQuery`, `applyTaskFilters` (Task 2), `sendJson`, `sendError` trong `src/utils/http.js`.
- Produces: `GET /tasks` hỗ trợ `q`, `done`, `assignee_id`, `due_from`, `due_to` theo spec; dòng `GET /tasks` mới trong `docs/api.md`.

- [ ] **Step 1: Sửa `handleListTasks` trong `src/routes/tasks.js`** để gọi `parseTaskQuery(query)` (lỗi trả `sendError(res, 400, 'INVALID_QUERY', ...)`) và trả `applyTaskFilters(readTasks(), filters)`.
- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md`** liệt kê 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`.
- [ ] **Step 3: Tạo `test/tasks-filter.test.js`** kiểm tìm kiếm, lọc kết hợp và các mã lỗi `INVALID_QUERY` (không sửa test cũ, không sửa `data/`).
- [ ] **Step 4: Kiểm tra**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2, #3, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"`
Expected: HTTP 200, việc `#5`

Run: `node scripts/try-request.js GET "/tasks?keyword=demo"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, test qua hết (`fail 0`)

- [ ] **Step 5: Dừng để đọc diff (không commit)**
