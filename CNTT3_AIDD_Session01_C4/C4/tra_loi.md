# C4 — Quay lui mà giữ dòng của mình

## Dựng repo và xem thay đổi

Trong `starter/`, tôi chạy `node tao_repo.js`. Kết quả: tạo `todo-c4` với một commit gốc và ba tệp đang sửa: `src/app.js`, `src/tasks.js`, `test/filters.test.js`.

Trong `todo-c4`, tôi chạy `git status --short`. Kết quả:

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Tôi chạy `git diff`. Kết quả: `src/app.js` chỉ thêm dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` của Nam; `src/tasks.js` đổi ba trường `due` thành `dueDate`; `test/filters.test.js` đổi kết quả mong đợi của test đầu tiên từ `'T1'` thành `''`. Tôi chạy `npm test`: **4 test, 2 qua, 2 lỗi**.

## Bỏ phần agent sửa, giữ dòng của Nam

Tôi chạy `git restore -- src/tasks.js test/filters.test.js`. Lệnh không in gì. Tôi không dùng `git restore .` vì lệnh đó cũng sẽ bỏ dòng chưa commit của Nam trong `src/app.js`.

Tôi chạy lại `git status --short`: chỉ còn ` M src/app.js`. `git diff` chỉ còn dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` trong tệp này. `npm test` lúc này cho **4 test, 4 qua**.

Tôi chạy `git add src/app.js` rồi `git commit -m 'In thời điểm cập nhật'`. Commit tạo ra là `e60850f`, chỉ có **1 tệp đổi, 1 dòng thêm**.

## Kiểm tra cuối

`git log --oneline` cho đúng hai dòng:

```text
e60850f In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

`git status --short` không in gì. `git show --stat HEAD` chỉ liệt kê `src/app.js` với một dòng thêm. `npm test` cho **4 test, 4 qua**. Từ thư mục bài, `node kiem_tra.js` cho **9/9 mục đạt**.
