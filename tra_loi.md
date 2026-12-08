# C4 – Khôi phục thay đổi Git và tạo commit

## 1. Dựng repository
```powershell
cd starter
node tao_repo.js
cd ..\todo-c4
```
Kết quả: Repo `todo-c4` được tạo với commit ban đầu `96ea9bb`.

## 2. Kiểm tra thay đổi
```powershell
git status --short
git diff
```
Git phát hiện ba tệp bị thay đổi:

- `src/app.js`
- `src/tasks.js`
- `test/filters.test.js`

Trong `src/app.js`, dòng Nam thêm là:

```js
console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

Đây là dòng cần giữ lại.

## 3. Hoàn tác phần agent sửa

```powershell
git restore -- src/tasks.js test/filters.test.js
```
Lệnh này chỉ khôi phục hai tệp do agent sửa, không ảnh hưởng `src/app.js`.

Kiểm tra:

```powershell
git diff -- src/app.js
git status --short
```

Kết quả: Chỉ còn `src/app.js` được chỉnh sửa và dòng thời điểm cập nhật vẫn còn.

## 4. Kiểm tra kiểm thử

```powershell
npm test
```

Kết quả:

- Tests: 4
- Pass: 4
- Fail: 0

## 5. Tạo commit mới

```powershell
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả: Tạo commit `7406a96` với thông điệp `In thời điểm cập nhật`.

## 6. Kiểm tra trạng thái cuối

```powershell
git log --oneline
git status --short
npm test
```

Kết quả lịch sử commit:

```text
7406a96 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

`git status --short` không hiển thị kết quả, nghĩa là working tree sạch.

Kiểm thử cuối cùng: 4/4 tests passed, 0 failed.

## 7. Kết luận

Đã giữ lại thay đổi của Nam trong `src/app.js`, hoàn tác các thay đổi không mong muốn của agent, tạo đúng một commit mới với thông điệp yêu cầu. Repository có lịch sử hai commit và không còn tệp chưa được commit.