docs/specs/task-search-filter.md

# Tìm kiếm và lọc danh sách việc Implementation Plan

**Goal:** `GET /tasks` nhận thêm tham số `q`, `assignee_id`, `due_from`, `due_to` (cùng `done` đã có) để app di động tìm và lọc danh sách việc theo spec đã duyệt.

**Architecture:** Thêm `src/utils/text.js` (`foldText` để chuẩn hóa chữ không dấu, bỏ khoảng trắng thừa, đổi `đ`/`Đ` thành `d`) và `src/utils/task-filter.js` (`parseTaskFilter` đọc/kiểm tham số, `filterTasks` lọc mảng việc). `handleListTasks` trong `src/routes/tasks.js` gọi hai hàm này và trả lỗi bằng `sendError(..., 400, 'INVALID_QUERY', ...)`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

---

### Task 1: Chuẩn hóa chữ để tìm (`foldText`)

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` (`src/utils/input.js`, đang có).
- Produces: `foldText(text) -> string`: bỏ khoảng trắng thừa, chữ thường, bỏ dấu, `đ`/`Đ` thành `d`; rỗng hoặc không phải chuỗi trả `""`.

- [ ] **Step 1: Viết `foldText(text)` trong `src/utils/text.js`**

Gọi `cleanTitle(text)` trước; nếu `null` trả `""`. Bỏ dấu bằng `normalize('NFD').replace(/[\u0300-\u036f]/g, '')`, đổi riêng `đ`/`Đ` thành `d`, rồi `toLowerCase()`.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng họp'), foldText('   '), foldText(null)]))"`
Expected: `["dang nhap","dat phong hop","",""]`

- [ ] **Step 3: Dừng để Nam đọc diff (không commit).**

### Task 2: Đọc và kiểm tham số tìm, lọc (`parseTaskFilter`)

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`, đang có), `isValidDate` (`src/utils/date.js`, đang có).
- Produces: `parseTaskFilter(query: URLSearchParams) -> { filter } | { error: string }`, với `filter` gồm `{ q, done, assigneeId, dueFrom, dueTo }`.

- [ ] **Step 1: Viết `parseTaskFilter(query)` trong `src/utils/task-filter.js`**

Chỉ cho phép 5 khóa `q`, `done`, `assignee_id`, `due_from`, `due_to`; khóa khác trả `{ error }`.
`q`: cho phép rỗng (coi là không tìm). `done`: dùng `parseFlag`, rỗng hoặc khác `true`/`false` trả lỗi. `assignee_id`: dùng `parseId`, rỗng hoặc không nguyên dương trả lỗi. `due_from`, `due_to`: dùng `isValidDate`, rỗng hoặc sai ngày trả lỗi. Nếu có cả `due_from` và `due_to` và `due_from > due_to` trả lỗi.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); for (const s of ['q=', 'assignee_id=3', 'assignee_id=abc', 'assignee_id=', 'due_from=2026-02-30', 'due_from=2026-12-14&due_to=2026-12-10', 'q=x&assignee=3', 'done=maybe']) console.log(s, '->', parseTaskFilter(new URLSearchParams(s)).error ? 'lỗi' : 'ok')"`
Expected:
```
q= -> ok
assignee_id=3 -> ok
assignee_id=abc -> lỗi
assignee_id= -> lỗi
due_from=2026-02-30 -> lỗi
due_from=2026-12-14&due_to=2026-12-10 -> lỗi
q=x&assignee=3 -> lỗi
done=maybe -> lỗi
```

- [ ] **Step 3: Dừng để Nam đọc diff (không commit).**

### Task 3: Lọc danh sách việc (`filterTasks`)

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` (Task 1), `filter` từ `parseTaskFilter` (Task 2).
- Produces: `filterTasks(tasks, filter) -> Task[]` giữ nguyên thứ tự gốc.

- [ ] **Step 1: Viết `filterTasks(tasks, filter)` trong `src/utils/task-filter.js`**

Áp dụng đồng thời (AND) mọi bộ lọc đang bật:
- `q`: nếu `foldText(filter.q)` khác `""` thì giữ việc có `foldText(t.title).includes(foldText(filter.q))`.
- `done`: nếu khác `undefined` thì giữ `t.done === filter.done`.
- `assigneeId`: nếu khác `null` thì giữ `t.assignee_id === filter.assigneeId`.
- `dueFrom` / `dueTo`: nếu có ít nhất một đầu thì bỏ việc có `t.due_date === null`; kiểm `t.due_date >= dueFrom` và `t.due_date <= dueTo`.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { parseTaskFilter, filterTasks } = require('./src/utils/task-filter'); const tasks = require('./data/tasks.json'); const ids = s => filterTasks(tasks, parseTaskFilter(new URLSearchParams(s)).filter).map(t => t.id).join(','); console.log([ids('q=dang nhap'), ids('q=dat phong'), ids('q=  đăng   nhập '), ids('q='), ids('q=thanh toán'), ids('assignee_id=3'), ids('assignee_id=3&done=false'), ids('q=bao cao&assignee_id=2&done=false'), ids('due_from=2026-12-10&due_to=2026-12-14'), ids('due_to=2026-12-31'), ids('assignee_id=9')].join(' | '))"`
Expected: `1,5 | 4 | 1,5 | 1,2,3,4,5,6 |  | 1,5 | 5 | 3 | 2,3,5 | 1,2,3,5,6 | `

- [ ] **Step 3: Dừng để Nam đọc diff (không commit).**

### Task 4: Nối bộ lọc vào `GET /tasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskFilter`, `filterTasks` (Task 2, Task 3), `sendJson`, `sendError` (`src/utils/http.js`, đang có), `readTasks` (`src/store.js`, đang có).
- Produces: `GET /tasks` nhận `q`, `done`, `assignee_id`, `due_from`, `due_to` như spec; dòng `GET /tasks` trong `docs/api.md` liệt kê đủ 5 tham số.

- [ ] **Step 1: Sửa `handleListTasks` trong `src/routes/tasks.js` và dòng `GET /tasks` trong `docs/api.md`**

Trong `handleListTasks`: gọi `parseTaskFilter(query)`; có `error` thì `return sendError(res, 400, 'INVALID_QUERY', error)`; không thì `sendJson(res, 200, filterTasks(readTasks(), filter))`.

- [ ] **Step 2: Kiểm tiêu chí 1–7 (tìm theo tên `q`)**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, danh sách việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"`
Expected: HTTP 200, danh sách việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, danh sách việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, danh sách việc `#4`.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "`
Expected: HTTP 200, danh sách việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ sáu việc `#1, #2, #3, #4, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: HTTP 200, mảng rỗng `[]`.

- [ ] **Step 3: Kiểm tiêu chí 8–13 (lọc, kết hợp và khoảng hạn)**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: HTTP 200, danh sách việc `#1, #5`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`
Expected: HTTP 200, danh sách việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
Expected: HTTP 200, danh sách việc `#3`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, danh sách việc `#2, #3, #5`.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`
Expected: HTTP 200, danh sách việc `#1, #2, #3, #5, #6` (bỏ việc `#4` chưa có hạn).

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: HTTP 200, mảng rỗng `[]`.

- [ ] **Step 4: Kiểm tiêu chí 14–19 (lỗi tham số, phần cũ và `npm run check`)**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, đủ sáu việc `#1, #2, #3, #4, #5, #6`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và tất cả test qua hết (`# fail 0`), mã thoát 0.

Run: `git status --short data/`
Expected: không in gì.

- [ ] **Step 5: Dừng để Nam đọc diff (không commit).**
