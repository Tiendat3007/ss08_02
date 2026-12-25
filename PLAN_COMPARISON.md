# So sánh plan tự viết và plan của agent

Mức AI: Bản so sánh có AI hỗ trợ; không thể xem là phần AI-0 tự làm. Plan đối chiếu của agent dùng bản dự phòng `starter/fallback/agent-plan.md` vì không có Antigravity trong môi trường này. Hãy đọc và cá nhân hóa nhận xét trước khi nộp.

Đo bằng `node check.mjs compare-plans todo-api` (chạy từ thư mục `ex8`); số liệu dưới đây được chép nguyên văn từ lệnh.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 19/19 | 16/19 |
| Số dòng của plan | 64 | 160 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Số task: 3 so với 4 | Plan tự viết Task 2; plan agent Tasks 2 và 3 | Bản tự viết gộp phân tích tham số và lọc danh sách vào một task; plan agent tách rõ hai đầu việc nên dễ review từng phần hơn. |
| Độ phủ: 19/19 so với 16/19 | Plan tự viết Task 2–3; plan agent Task 3 | Plan tự viết có lệnh kiểm cụ thể cho các truy vấn `q=đăng nhập`, `q=ĐĂNG Nhập` và `assignee_id=9`; các lệnh trong plan dự phòng không bao phủ chính xác ba tiêu chí này. |
| Độ dài: 64 so với 160 dòng | Toàn plan; nhất là plan agent Task 1–4 | Plan agent dài hơn và chia nhỏ hơn; plan tự viết gọn hơn nhưng Task 2 chứa nhiều trách nhiệm, nên cần cân nhắc độ rõ ràng thay vì chỉ tối thiểu hóa dòng. |

## 3. Kết luận

- Plan tự viết có 3 task, plan agent có 4 task; việc tách parsing và filtering thành hai task trong plan agent giúp phạm vi từng thay đổi nhỏ hơn.
- Cả hai plan đều có 0 task thiếu lệnh kiểm hoặc có kiểm tra mơ hồ, và đều có 0 tham chiếu sai thứ tự.
- Plan tự viết bao phủ 19/19 tiêu chí so với 16/19 của plan dự phòng, trong khi ngắn hơn 96 dòng (64 so với 160).
- Lần sau mình sẽ tự viết phác thảo task và các truy vấn kiểm từ spec trước, rồi mới xem gợi ý của agent để tránh ảnh hưởng plan ban đầu.
