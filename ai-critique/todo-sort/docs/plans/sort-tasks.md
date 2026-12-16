# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt và đã sửa lại sau phản biện. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, không tự commit.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), kết hợp được với `done`, xếp đúng việc `due_date: null` xuống cuối và đúng bảng chữ cái tiếng Việt, báo HTTP 400 `INVALID_QUERY` khi `sort` rỗng hoặc sai giá trị.

**Architecture:** Thêm `src/utils/sort.js` chứa `parseSort`, `compareByDue` và `compareByTitle`; `handleListTasks` trong `src/routes/tasks.js` kiểm tra và xếp bản sao danh sách trước khi trả; cập nhật `docs/api.md` và thêm bộ test mới `test/tasks-sort.test.js`.

**Tech Stack:** Node 22, CommonJS, `node:http`, `node:test`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi trả qua `sendError(res, 400, 'INVALID_QUERY', ...)` (mã có sẵn trong `docs/api.md`).
- Tệp mới trong `src/` viết thường nối gạch ngang (`src/utils/sort.js`); `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, không sửa test có sẵn; không cài gói npm; không tự commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm kiểm tra `sort` và các hàm so sánh theo hạn, theo tên

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: không phụ thuộc task trước.
- Produces:
  - `parseSort(value) -> { field: 'due_date' | 'title', desc: boolean } | null`: chấp nhận đúng 4 giá trị `due_date`, `-due_date`, `title`, `-title`; giá trị rỗng hoặc khác trả `null`.
  - `compareByDue(a, b, desc) -> number`: việc có `due_date: null` luôn xếp sau việc có hạn (cả khi `desc` là `false` lẫn `true`); hai việc cùng có hạn so chuỗi `YYYY-MM-DD` (đảo dấu khi `desc === true`); đồng hạng theo `a.id - b.id`.
  - `compareByTitle(a, b, desc) -> number`: so `a.title.localeCompare(b.title, 'vi')` (đảo dấu khi `desc === true`); đồng hạng theo `a.id - b.id`.

- [ ] **Step 1: Viết `parseSort`, `compareByDue`, `compareByTitle` trong `src/utils/sort.js`**
  - Kiểm tra `a.due_date == null` và `b.due_date == null` trước khi gọi `localeCompare` để không gặp `TypeError` với việc `#4`.
  - Xếp tên bằng `localeCompare(..., 'vi')` để chữ `Đ` đứng sau `D`, trước `G`.

- [ ] **Step 2: Kiểm trên đủ 6 việc của `data/tasks.json` (không lọc bỏ việc `#4`)**

Run: `node -e "const { parseSort, compareByDue, compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort((a,b)=>compareByDue(a,b,false)).map(x=>x.id).join(','), '|', [...t].sort((a,b)=>compareByDue(a,b,true)).map(x=>x.id).join(','), '|', [...t].sort((a,b)=>compareByTitle(a,b,false)).map(x=>x.id).join(','), '|', [...t].sort((a,b)=>compareByTitle(a,b,true)).map(x=>x.id).join(','), '|', parseSort('priority'), parseSort(''));"`
Expected: `1,2,5,3,6,4 | 6,3,5,2,1,4 | 2,1,4,3,5,6 | 6,5,3,4,1,2 | null null`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 2: Nối sắp xếp và báo lỗi `INVALID_QUERY` vào `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseSort`, `compareByDue`, `compareByTitle` (Task 1); `sendJson`, `sendError` trong `src/utils/http.js`.
- Produces: `GET /tasks?sort=...` hỗ trợ `due_date`, `-due_date`, `title`, `-title`, kết hợp được với `done`, trả HTTP 400 `INVALID_QUERY` khi `sort` rỗng hoặc sai giá trị.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**
  - Giữ nguyên bước lọc `done` hiện có.
  - Nếu `query.has('sort')`: gọi `parseSort(query.get('sort'))`; nếu `null` thì trả `sendError(res, 400, 'INVALID_QUERY', 'Tham số sort chỉ nhận due_date, -due_date, title hoặc -title.')`.
  - Nếu hợp lệ: sao chép mảng `[...tasks]` rồi gọi `.sort(...)` bằng `compareByDue` hoặc `compareByTitle`.

- [ ] **Step 2: Kiểm từng tiêu chí của spec bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, đủ 6 việc `#1, #2, #5, #3, #6, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, đủ 6 việc `#6, #3, #5, #2, #1, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, đủ 6 việc `#2, #1, #4, #3, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, đủ 6 việc `#6, #5, #3, #4, #1, #2`

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, 5 việc `#2, #5, #3, #6, #4`

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=title"`
Expected: HTTP 200, 5 việc `#2, #4, #3, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 3: Cập nhật `docs/api.md` và thêm test tự động cho sắp xếp

**Files:**
- Modify: `docs/api.md`
- Create: `test/tasks-sort.test.js`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 2); `startApp` trong `test/test-helpers.js`.
- Produces: dòng `GET /tasks` cập nhật trong `docs/api.md`; bộ test mới `test/tasks-sort.test.js` không sửa các tệp test có sẵn.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md`**
  - Bổ sung tham số `?sort=due_date|-due_date|title|-title` (có thể kết hợp với `done`), ghi chú việc chưa đặt hạn xếp cuối, và lỗi `400 INVALID_QUERY`.

- [ ] **Step 2: Tạo `test/tasks-sort.test.js`**
  - Dùng `startApp` với dữ liệu riêng (có việc `due_date: null`, việc trùng hạn, và tên có chữ `Đ`).
  - Kiểm các trường hợp `sort=due_date`, `sort=-due_date`, `sort=title`, `sort=-title`, kết hợp `done=false`, và lỗi `400 INVALID_QUERY` cho `sort=priority`, `sort=`.

- [ ] **Step 3: Kiểm hồi quy và trạng thái dữ liệu**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi test cũ (6 test) và test mới đều qua (`fail 0`)

Run: `git status --short data/`
Expected: không in gì (`data/` giữ nguyên không thay đổi)

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)
