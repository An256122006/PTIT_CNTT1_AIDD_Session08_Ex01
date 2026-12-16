# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans todo-api` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 17/21 | 21/21 |
| Số dòng của plan | 101 | 191 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Số task và độ mịn khi tách việc (tự viết: 3 task; agent: 4 task) | Plan tự viết: Task 2 và Task 3 vs. Plan của agent: Task 2, Task 3 và Task 4 | Plan của agent tốt hơn ở độ tách nhỏ: tách riêng việc kiểm tra tham số query (`Task 2`) khỏi lọc và nối route (`Task 3`) rồi tách cập nhật `docs/api.md` và viết test sang `Task 4`, giúp mỗi lần đọc diff gọn hơn so với việc gộp cả nối route, sửa tài liệu API và viết test trong `Task 3` của plan tự viết. |
| Độ phủ tiêu chí của spec (tự viết: 17/21; agent: 21/21) | Plan tự viết: Task 3 vs. Plan của agent: Task 3 | Plan của agent phủ đủ 21/21 tiêu chí truy vấn (gồm cả `due_from` riêng lẻ, `due_to` riêng lẻ, `assignee_id=99` trả `[]`, `assignee_id=1` kèm khoảng hạn loại `due_date: null`, và `due_from > due_to`), trong khi `Task 3` của plan tự viết chỉ đưa các lệnh đại diện nên bỏ sót 4 trường hợp biên khi chạy kiểm bằng `try-request.js`. |
| Độ gọn dễ đọc (tự viết: 101 dòng; agent: 191 dòng) | Plan tự viết: Task 1–Task 3 vs. Plan của agent: Task 1–Task 4 | Plan tự viết ngắn hơn gần một nửa (101 so với 191 dòng) nên nhìn nhanh được bức tranh tổng thể và chữ ký hàm, trong khi plan của agent dài hơn chủ yếu do liệt kê đầy đủ từng cặp `Run:`/`Expected:` cho cả 21 trường hợp truy vấn trong `Task 3`. |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Cả hai plan đều đạt 0 task kiểm mơ hồ và 0 tham chiếu sai thứ tự phụ thuộc, cho thấy nguyên tắc tách task theo thứ tự phụ thuộc và viết `Run:`/`Expected:` cụ thể đều được tuân thủ.
- Plan của agent chia thành 4 task và phủ 21/21 tiêu chí của spec, cao hơn mức 3 task và 17/21 tiêu chí của plan tự viết vì tách riêng phần cập nhật `docs/api.md` + test tự động và kiểm đủ cả các nhánh biên.
- Plan tự viết gọn hơn với 101 dòng so với 191 dòng của plan của agent, nhưng sự ngắn gọn đó làm sót 4/21 tiêu chí truy vấn và khiến Task 3 phải đổi cùng lúc 3 tệp khác nhóm trách nhiệm.
- Lần sau mình tự viết plan sẽ tách riêng task cập nhật `docs/api.md` và viết test ra khỏi task sửa route (thành 4 task thay vì 3 task), đồng thời rà từng tiêu chí của spec để nâng độ phủ lên 21/21 thay vì dừng ở 17/21.
