# P2. Chọn chế độ duyệt cho năm việc trong `todo-p2`

## 1. Kết quả đo thực tế trong `P2/todo-p2`

Sau khi dựng repo bằng `node tao_repo.js` trong thư mục `P2`, chạy bốn lệnh đo trong `P2/todo-p2`:

### Lệnh 1: `git status --short`

```text
 M src/app.js
```

### Lệnh 2: `git status --short --ignored`

```text
 M src/app.js
!! data/
!! logs/
```

### Lệnh 3: `git check-ignore -v src/render.js src/app.js src/filters.js data/tasks.json logs/ logs/app.log`

```text
.gitignore:1:data/	data/tasks.json
.gitignore:2:logs/	logs/
.gitignore:2:logs/	logs/app.log
```

*(Ghi chú: `src/render.js`, `src/app.js`, `src/filters.js` không in ra dòng nào vì không bị `.gitignore` bỏ qua và đang được Git theo dõi.)*

### Lệnh 4: `npm test`

```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.1182ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.1629ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.7423ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.6561ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 101.5825
```

### Kiểm tra bổ sung (để đối chiếu trạng thái `src/app.js` và vị trí hàm `overdue`)

- `git diff` cho thấy `src/app.js` đang có 1 dòng sửa chưa commit của Nam:

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

- `git grep -n overdue` cho thấy `overdue` nằm ở 3 tệp được Git theo dõi:

```text
src/filters.js:7:function overdue(tasks, now) {
src/filters.js:11:module.exports = { todayLocal, overdue };
src/render.js:1:const { overdue } = require('./filters');
src/render.js:3:  const n = overdue(tasks, now).length;
test/filters.test.js:4:const { overdue } = require('../src/filters');
test/filters.test.js:7:  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
test/filters.test.js:10:  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

---

## 2. Đánh giá và chọn chế độ duyệt cho 5 việc

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
|---|---|---|---|
| **1.** Sửa câu chữ tiêu đề trong `src/render.js` | **Tự nhận sửa file (`acceptEdits`)** | Commit (hoặc `git stash`) thay đổi chưa lưu ở `src/app.js` để working tree sạch (tránh lỡ chạy `git restore .` làm mất dòng của Nam). Chốt rõ câu chữ tiêu đề mới và có cập nhật `test/render.test.js` hay không. | **Có (cứu được `src/render.js`).** `git check-ignore -v` không báo `src/render.js` bị ignore; `git status --short --ignored` không có `!!` hay `??` ở `src/render.js` và tệp đang sạch (khớp bản commit gần nhất). `npm test` có 4/4 test đạt, gồm 1 test kiểm tra trực tiếp `renderTitle` (`tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12`). *Lưu ý:* chỉ `git restore src/render.js`, không `git restore .` nếu chưa commit `src/app.js` (`git status --short` đang báo ` M src/app.js`). |
| **2.** Dọn `logs/` cho nhẹ dự án | **Hỏi trước** | Kiểm tra xem `logs/app.log` có thông tin cần giữ lại để đối chiếu/debug không; nếu cần thì sao lưu (backup) ra ngoài repo trước. Nêu rõ phạm vi và tiêu chí xóa để tránh xóa nhầm tệp khác. | **Không cứu được.** `git status --short --ignored` hiện `!! logs/` và `git check-ignore -v logs/ logs/app.log` hiện `.gitignore:2:logs/	logs/` và `.gitignore:2:logs/	logs/app.log`. Thư mục `logs/` bị Git bỏ qua, không có bản lưu trong lịch sử Git (và `npm test` không kiểm tra `logs/`), nên nếu agent xóa nhầm thì `git restore` không thể khôi phục. |
| **3.** Gộp các bản ghi trùng trong `data/tasks.json` | **Hỏi trước** | **Bắt buộc sao lưu bản gốc `data/tasks.json`** ra nơi an toàn trước khi giao. Xác định rõ quy tắc trùng (trùng theo `id` hay `title`, giữ bản ghi nào) và kiểm tra lại cấu trúc JSON sau khi sửa. | **Không cứu được.** `git status --short --ignored` hiện `!! data/` và `git check-ignore -v data/tasks.json` hiện `.gitignore:1:data/	data/tasks.json`. Dữ liệu thật nằm ngoài tầm theo dõi của Git; đồng thời `npm test` (4/4 pass) chỉ chạy trên dữ liệu mẫu trong `src/tasks.js` chứ không kiểm tra `data/tasks.json`. Nếu bật `acceptEdits` và agent ghi đè hỏng/mất dữ liệu thật thì mất vĩnh viễn. |
| **4.** Thêm tính năng lọc theo người phụ trách, chưa biết sẽ sửa những tệp nào | **Plan mode** (lập kế hoạch trước; duyệt xong phạm vi mới chuyển sang **Hỏi trước** hoặc **Tự nhận sửa file** cho phần mã nguồn) | Commit hoặc `git stash` thay đổi dang dở ở `src/app.js` (nên tách nhánh mới nếu làm tính năng). Nếu tính năng có khả năng đụng cấu trúc `data/tasks.json`, cần sao lưu `data/tasks.json` trước hoặc yêu cầu trong plan không tự ý sửa `data/`. Chốt yêu cầu, danh sách tệp sẽ sửa/thêm và test cần bổ sung. | **Chỉ cứu được một phần (có điều kiện).** Các tệp mã nguồn/test đang được Git theo dõi và sạch (`src/filters.js`, `src/tasks.js`, `src/render.js`, `test/*.test.js`) thì cứu được. Tuy nhiên: (1) `git status --short` hiện ` M src/app.js` — nếu agent đụng `src/app.js` hoặc chạy `git restore .` trước khi commit, dòng của Nam sẽ bị mất; (2) nếu agent sửa `data/tasks.json` (`!! data/`, `.gitignore:1:data/`), `git restore` không cứu được; (3) `git restore` không tự xóa tệp mới tạo (untracked) và `npm test` hiện mới có 4 test cho tính năng cũ. |
| **5.** Đổi tên hàm `overdue` ở mọi tệp, ngay lúc này | **Hỏi trước** *(không dùng `acceptEdits` ngay lúc này khi repo đang bẩn; chỉ cân nhắc `acceptEdits` **sau khi** đã commit/stash `src/app.js`)* | **Commit hoặc `git stash` thay đổi chưa lưu ở `src/app.js`** trước khi giao để có mốc quay lại sạch và tránh lẫn diff. Chốt tên hàm mới và xác nhận phạm vi 3 tệp chứa `overdue` (`src/filters.js`, `src/render.js`, `test/filters.test.js`), yêu cầu không chạm `src/app.js`. | **Cứu được 3 tệp chứa `overdue`, nhưng KHÔNG cứu được phần sửa chưa commit ở `src/app.js` nếu khôi phục diện rộng ngay lúc này.** Bằng chứng: `git status --short` hiện ` M src/app.js` (dòng Nam mới thêm chưa được commit, chạy `git restore .` hoặc `git restore src/app.js` sẽ mất trắng). Ngược lại, 3 tệp chứa `overdue` (`src/filters.js`, `src/render.js`, `test/filters.test.js`) đều được Git theo dõi, không nằm trong `git check-ignore -v`, đang sạch và được bao phủ bởi `npm test` (4/4 pass, gồm 2 test gọi trực tiếp `overdue` và 1 test gọi `renderTitle`). |

---

## 3. Kết luận gửi chị Linh

**Không đồng ý** phương án chuyển cả 5 việc sang `acceptEdits` với lý do "hỏng thì `git restore`", vì 3 bằng chứng thực tế từ repo `todo-p2`:

1. **Git chỉ cứu được tệp Git theo dõi:** `data/tasks.json` (`.gitignore:1:data/`) và `logs/app.log` (`.gitignore:2:logs/`) đều bị bỏ qua (`!! data/`, `!! logs/`). Nếu agent làm hỏng việc 2 hoặc việc 3, `git restore` **không thể cứu** — đặc biệt nguy hiểm ở việc 3 vì `acceptEdits` sẽ tự ghi đè dữ liệu thật mà không hỏi.
2. **Git chỉ cứu được đến bản commit gần nhất:** `git status --short` đang có ` M src/app.js` chưa commit. Giao việc sửa nhiều tệp "ngay lúc này" (việc 5) hoặc việc chưa rõ phạm vi (việc 4) mà chưa commit/stash `src/app.js` có nguy cơ làm mất công sức chưa commit của Nam nếu phải hoàn tác.
3. **Không dùng `acceptEdits` khi chưa rõ phạm vi:** Việc 4 chưa biết sẽ sửa những tệp nào nên cần **Plan mode** để chốt phạm vi trước khi cho agent sửa mã. Trong 5 việc, chỉ có **việc 1** phù hợp dùng `acceptEdits` ngay (sau khi lưu ý không đụng `src/app.js`); **việc 5** chỉ nên cân nhắc `acceptEdits` sau khi đã commit/stash `src/app.js` để working tree sạch.
