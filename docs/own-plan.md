# Plan tự viết: tìm kiếm và lọc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

> Bản nháp được AI hỗ trợ soạn theo yêu cầu của người học; không thể coi đây là plan AI-0 do người học tự viết. Hãy tự đọc lại và điều chỉnh trước khi nộp.

**Goal:** Cho phép app tìm tên việc và kết hợp lọc theo người phụ trách, trạng thái, hạn trong `GET /tasks`, không đổi dữ liệu hay dạng phản hồi.

### Task 1: Thêm chuẩn hóa chuỗi tìm kiếm

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` trong `src/utils/input.js`.
- Produces: `foldText(value)` đưa chuỗi về dạng so sánh không dấu, lowercase, chuẩn hóa khoảng trắng và đổi `đ` thành `d`.

- [ ] Viết `foldText` và kiểm với `ĐĂNG Nhập`, `dang nhap`, `dat phong`, `  đăng   nhập ` và chuỗi rỗng.
- [ ] **Kiểm tra**

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(['ĐĂNG Nhập','dang nhap','dat phong','  đăng   nhập ',''].map(foldText).join('|'))"`
Expected: `dang nhap|dang nhap|dat phong|dang nhap|`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và test 6/6 qua.

### Task 2: Phân tích điều kiện và lọc task

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` của Task 1 cùng `parseId`, `parseFlag`, `isValidDate`.
- Produces: parser query và hàm lọc mảng tasks theo `q`, `done`, `assignee_id`, `due_from`, `due_to`.

- [ ] Kiểm tra tham số không hỗ trợ, id/flag/ngày không hợp lệ, khoảng ngày ngược; trả lỗi cho route xử lý bằng `INVALID_QUERY`.
- [ ] Kết hợp mọi điều kiện bằng AND; ngày bao gồm hai đầu; task thiếu hạn bị loại khỏi lọc ngày; kết quả giữ thứ tự gốc.
- [ ] **Kiểm tra fixture**

Run: `node -e "const tasks=require('./data/tasks.json'); const {parseTaskFilter,filterTasks}=require('./src/utils/task-filter'); for(const s of ['q=đăng nhập','q=ĐĂNG Nhập','q=dang nhap','q=dat phong','q=  đăng   nhập ','q=','q=thanh toán','assignee_id=3','assignee_id=3&done=false','q=bao cao&assignee_id=2&done=false','due_from=2026-12-10&due_to=2026-12-14','due_to=2026-12-31','assignee_id=9','assignee_id=abc','due_from=2026-02-30','due_from=2026-12-14&due_to=2026-12-10','assignee_id=','assignee=3']) {const r=parseTaskFilter(new URLSearchParams(s)); console.log(s, '=>', r.error ? 'INVALID_QUERY' : JSON.stringify(filterTasks(tasks,r.filter).map(t=>t.id)));}"`
Expected: `[1,5]`, `[1,5]`, `[1,5]`, `[4]`, `[1,5]`, đủ sáu task, `[]`, `[1,5]`, `[5]`, `[3]`, `[2,3,5]`, `[1,2,3,5,6]`, `[]`, và năm `INVALID_QUERY` cho các truy vấn sai định dạng/không hỗ trợ.

Run: `git status --short data/`
Expected: không in gì.

### Task 3: Nối bộ lọc vào API và tài liệu

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: parser và hàm lọc của Task 2.
- Produces: route `GET /tasks` dùng query mới, phản hồi mảng task hiện có hoặc 400 `INVALID_QUERY`.

- [ ] Thay phần xử lý `done` trong `handleListTasks` bằng parser/lọc; giữ `sendJson` và `sendError` hiện có.
- [ ] Cập nhật hàng API ghi tên tham số, chuẩn hóa chuỗi, quy tắc ngày, kết hợp bộ lọc, giữ thứ tự và mã lỗi.
- [ ] **Kiểm các hành vi HTTP**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"; node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"; node scripts/try-request.js GET "/tasks?q=dang nhap"; node scripts/try-request.js GET "/tasks?q=dat phong"; node scripts/try-request.js GET "/tasks?q=  đăng   nhập "; node scripts/try-request.js GET "/tasks?q="; node scripts/try-request.js GET "/tasks?q=thanh toán"; node scripts/try-request.js GET "/tasks?assignee_id=3"; node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"; node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"; node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"; node scripts/try-request.js GET "/tasks?due_to=2026-12-31"; node scripts/try-request.js GET "/tasks?assignee_id=9"; node scripts/try-request.js GET "/tasks?assignee_id=abc"; node scripts/try-request.js GET "/tasks?due_from=2026-02-30"; node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"; node scripts/try-request.js GET "/tasks?assignee_id="; node scripts/try-request.js GET "/tasks?assignee=3"; node scripts/try-request.js GET /tasks; node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: tiêu chí 1–13 trả đúng HTTP 200 và danh sách; tiêu chí 14–18 cùng `done=maybe` trả HTTP 400 `INVALID_QUERY`; GET cơ bản còn đủ sáu task.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và test 6/6 qua.
