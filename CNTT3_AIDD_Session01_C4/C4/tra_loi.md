# C4 – Quay lui mà giữ dòng của mình

## 1. Kiểm tra trạng thái ban đầu

Lệnh:

```powershell
git status --short
```

Kết quả:

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Kiểm tra thay đổi

Lệnh:

```powershell
git diff
```

Nhận xét:
- `src/app.js`: Nam thêm dòng in thời điểm cập nhật.
- `src/tasks.js`: Agent đổi trường `due` thành `dueDate`.
- `test/filters.test.js`: Agent sửa kết quả mong đợi của test.

## 3. Kiểm tra test ban đầu

Lệnh:

```powershell
npm test
```

Kết quả:
- Tổng số test: 4
- Thành công: 2
- Thất bại: 2

## 4. Khôi phục thay đổi của agent

Lệnh:

```powershell
git restore src/tasks.js
git restore test/filters.test.js
```

Không khôi phục `src/app.js` vì cần giữ dòng code của Nam.

Kiểm tra:

```powershell
git status --short
```

Kết quả:

```text
 M src/app.js
```

## 5. Kiểm tra test sau khôi phục

Lệnh:

```powershell
npm test
```

Kết quả:
- Tổng số test: 4
- Thành công: 4
- Thất bại: 0

## 6. Tạo commit mới

Lệnh:

```powershell
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

## 7. Kiểm tra kết quả cuối cùng

Lệnh:

```powershell
git log --oneline
```

Kết quả: Có đúng 2 commit, commit mới nhất là `In thời điểm cập nhật`.

Lệnh:

```powershell
git status --short
```

Kết quả: Không có thay đổi chưa commit.

Lệnh:

```powershell
npm test
```

Kết quả:
- Tổng số test: 4
- Thành công: 4
- Thất bại: 0

## 8. Kết luận

Đã giữ lại thay đổi của Nam, loại bỏ thay đổi sai của agent, tạo commit mới và đưa repository về trạng thái sạch. Tất cả 4 bài kiểm thử đều thành công.