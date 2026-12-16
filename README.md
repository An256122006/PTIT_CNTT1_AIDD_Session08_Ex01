# AIDD Session 08 — Bài tập 1: Từ ý tưởng đến plan với Antigravity

- **Sinh viên:** Đinh Trọng An
- **Lớp:** PTIT_CNTT1
- **Ngày làm:** 16/12/2026

## Cấu trúc bài nộp

Nhánh `main` chứa toàn bộ tệp tài liệu và mã nguồn ở dạng xem trực tiếp trên GitHub, kèm tệp nén `PTIT_CNTT1_AIDD_Session08_Lab.zip` (chứa nguyên vẹn thư mục ẩn `.git` của cả `todo-api` và `ai-critique/todo-sort` theo mục 8 của đề bài).

Ngoài ra, lịch sử Git đầy đủ của từng repo con cũng được đẩy nguyên vẹn lên hai nhánh riêng trong cùng repository này:
- Nhánh `todo-api`: repo `todo-api` (đủ 6 commit từ `Điểm xuất phát` → `Brainstorm` → `Spec` → `Plan tự viết` → `Plan` → `So sánh plan`).
- Nhánh `todo-sort`: repo `ai-critique/todo-sort` (giữ nguyên 3 commit gốc của đề + commit mới `Sửa spec và plan sau khi phản biện`).

## Các tệp chính

### 1. Phần `todo-api` (Chặng 1–4 Bắt buộc + Chặng 6 Nâng cao)
- `todo-api/LOG.md`: Nhật ký brainstorm (7 lượt, 6 câu hỏi, 9 quyết định kèm nguồn), kết quả duyệt spec/plan, số liệu.
- `todo-api/docs/specs/task-search-filter.md`: Spec tìm kiếm và lọc `GET /tasks` (22 tiêu chí chấp nhận, đủ 7/7 loại trường hợp biên, 400 `INVALID_QUERY`, `npm run check`, 5 dòng Ngoài phạm vi).
- `todo-api/docs/own-plan.md`: Plan tự viết trước plan của agent (3 task, độ phủ 17/21).
- `todo-api/docs/plans/task-search-filter.md`: Plan chi tiết (4 task, độ phủ 21/21, đúng thứ tự phụ thuộc, dừng để đọc diff).
- `todo-api/PLAN_COMPARISON.md`: Bảng so sánh khớp số liệu `node check.mjs compare-plans todo-api`, phân tích 3 điểm khác và 4 kết luận dẫn số.

### 2. Phần `ai-critique/todo-sort` (Chặng 5 Bắt buộc — Phản biện spec & plan sắp xếp)
- `ai-critique/todo-sort/docs/specs/sort-tasks.md`: Đã sửa lỗi bỏ sót việc `#4` (`due_date: null`), sửa sai thứ tự tiếng Việt chữ `Đ`, bổ sung `-title`, kết hợp `done=false`, và lỗi `400 INVALID_QUERY` (`5 → 10` tiêu chí).
- `ai-critique/todo-sort/docs/plans/sort-tasks.md`: Đã sửa Task 1 không lọc giấu `#4`, tách Task 2 và loại bỏ Task 3 mơ hồ bằng Task 3 cập nhật `docs/api.md` + thêm test tự động.
- `ai-critique/todo-sort/LOG.md`: Nhật ký phản biện 10 dòng (3 Giữ, 6 Sửa, 1 Loại bỏ), đủ các nguồn Dữ liệu, Mã, Yêu cầu, Đối chiếu kèm lệnh bằng chứng.

## Kết quả tự kiểm bằng `check.mjs`

- `node check.mjs todo-api`: **31/31 mục đạt**
- `node check.mjs advanced todo-api`: **14/14 mục đạt**
- `node check.mjs critique ai-critique/todo-sort`: **24/24 mục đạt**

## Lịch sử commit của các repo

### `todo-api` (nhánh `todo-api` và trong `PTIT_CNTT1_AIDD_Session08_Lab.zip`)
```text
4273332 Điểm xuất phát: todo-api có AGENTS.md
6d01d2e Brainstorm: hỏi đáp về tìm kiếm và lọc
1f0fa3f Spec: tìm kiếm và lọc GET /tasks
ae3ed02 Plan tự viết: tìm kiếm và lọc GET /tasks
a29fcfc Plan: tìm kiếm và lọc GET /tasks
219217a So sánh plan tự viết và plan của agent
```

### `ai-critique/todo-sort` (nhánh `todo-sort` và trong `PTIT_CNTT1_AIDD_Session08_Lab.zip`)
```text
3e94023 Chuẩn bị: todo-api có AGENTS.md
a2defd3 Spec: sắp xếp danh sách việc
f476d44 Plan: sắp xếp danh sách việc
2734cf8 Sửa spec và plan sau khi phản biện
```
