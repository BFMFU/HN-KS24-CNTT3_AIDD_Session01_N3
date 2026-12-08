# N3 — Giữ đúng phần đổi tên trường ngày hạn

## Kiểm tra trước khi sửa

Em chạy `node tao_repo.js` trong `N3/starter` để dựng `todo-n3`. Trong repo, `git log --oneline` cho thấy hai commit ban đầu là `8b2e700 Bỏ qua thư mục dữ liệu` và `96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)`.

`git status --short --ignored` hiện bốn tệp đã sửa, một tệp mới và một thư mục bị bỏ qua:

```text
 M package.json
 M src/app.js
 M src/filters.js
 M src/tasks.js
?? src/tasks.backup.js
!! data/
```

Em dùng `git diff` để đọc các thay đổi trong tệp Git theo dõi. Với tệp mới, em đọc bằng `Get-Content -Encoding UTF8 -LiteralPath src/tasks.backup.js` rồi đối chiếu với `git show HEAD:src/tasks.js`. `npm test` chạy đủ 4 test và cả 4 qua ngay từ đầu. Kết quả này xác nhận hành vi được test, còn diff cho thấy agent đã sửa thêm ngoài phạm vi.

## Quyết định theo từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
| --- | --- | --- | --- |
| `src/filters.js` | Giữ | Bộ lọc phải đọc `t.dueDate` để dùng đúng tên trường mới. | `git add -- src/filters.js src/tasks.js` |
| `src/tasks.js` | Giữ | Đổi khóa `due` thành `dueDate` ở ba việc mẫu. Các giá trị ngày hạn và hàm `markDone` giữ nguyên. | `git add -- src/filters.js src/tasks.js` |
| `src/app.js` | Bỏ thay đổi | Dòng in `Ứng dụng Todo, bản 1.0.1` nằm ngoài yêu cầu đổi tên trường. | `git restore -- package.json src/app.js` |
| `package.json` | Bỏ thay đổi | Thêm phiên bản `1.0.1` nằm ngoài phạm vi bài. | `git restore -- package.json src/app.js` |
| `src/tasks.backup.js` | Bỏ tệp | Đây là bản sao của `src/tasks.js` trong commit trước. Tệp mới có trạng thái `??`, nên em xóa trực tiếp bằng PowerShell. | `Remove-Item -LiteralPath src/tasks.backup.js -ErrorAction Stop` |
| `data/tasks.json` | Giữ nguyên ngoài Git | `.gitignore` bỏ qua `data/`. Đây là dữ liệu của nhóm và Git không có bản để khôi phục nếu tệp bị xóa. | `git check-ignore -v -- data/tasks.json` và `Get-FileHash -Algorithm SHA256 -LiteralPath data/tasks.json` để kiểm tra trước và sau. |

## Commit và kiểm tra lại

Em chạy `git diff --cached` để xác nhận phần chờ commit chỉ có đổi tên trường. Sau đó em chạy `git commit -m "Đổi tên trường ngày hạn thành dueDate"`, tạo commit `710ce6b`.

- `git log --oneline` có ba dòng, gồm `710ce6b` và hai commit ban đầu.
- `git show --stat HEAD` chỉ liệt kê `src/filters.js` và `src/tasks.js`.
- `git status --short` không in gì. `git status --short --ignored` chỉ in `!! data/`.
- SHA-256 của `data/tasks.json` trước và sau giống nhau. Tệp không nằm trong commit.
- `npm test` chạy 4 test, qua 4 và lỗi 0.
- `node kiem_tra.js` chạy từ thư mục `N3` và đạt **10/10 mục**.
