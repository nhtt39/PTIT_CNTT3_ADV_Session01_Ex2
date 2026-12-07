# Trả lời bài N2 — "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

| Giai đoạn | Thay đổi | Kết quả `npm test` |
|---|---|---|
| Trước khi sửa | Chưa sửa gì (`package.json` chạy `node --test test/*.spec.js`) | `# tests 0`, `# suites 0`, `# pass 0`, `# fail 0` (exit code 0) |
| Sau lần sửa 1 | Sửa `package.json`: đổi `test/*.spec.js` thành `test/*.test.js` | `# tests 4`, `# suites 0`, `# pass 3`, `# fail 1` (exit code 1) |
| Sau lần sửa 2 | Sửa `src/render.js`: truyền `now` vào `overdue(tasks, now)` | `# tests 4`, `# suites 0`, `# pass 4`, `# fail 0` (exit code 0) |

### Chi tiết kết quả từng lần chạy `npm test`

#### 1) Trước khi sửa

```text
> test
> node --test test/*.spec.js

TAP version 13
1..0
# tests 0
# suites 0
# pass 0
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 14.3253
```

#### 2) Sau lần sửa 1 (`package.json`)

Sửa `"test"` trong `starter/todo-app/package.json` từ `"node --test test/*.spec.js"` thành `"node --test test/*.test.js"`:

```text
> test
> node --test test/*.test.js

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
not ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
  error: "Cannot read properties of undefined (reading 'getFullYear')"
  name: 'TypeError'
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
1..4
# tests 4
# suites 0
# pass 3
# fail 1
# cancelled 0
# skipped 0
# todo 0
# duration_ms 141.1493
```

Nguyên nhân lỗi ở test 3: `renderTitle(tasks, now)` trong `src/render.js` gọi `overdue(tasks)` mà thiếu tham số `now`, khiến `todayLocal(now)` trong `src/filters.js` nhận `undefined` và ném `TypeError`.

#### 3) Sau lần sửa 2 (`src/render.js`)

Sửa `overdue(tasks)` thành `overdue(tasks, now)` trong `starter/todo-app/src/render.js`:

```text
> test
> node --test test/*.test.js

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
1..4
# tests 4
# suites 0
# pass 4
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 150.0842
```

---

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

1. **Đúng theo nghĩa đen (vì không có test nào được chạy):**
   - Trong `starter/todo-app/package.json`, lệnh kiểm thử là `node --test test/*.spec.js`.
   - Trong khi đó, ba tệp kiểm thử thực tế của dự án nằm trong `test/` là `filters.test.js`, `render.test.js`, `tasks.test.js` (đuôi `.test.js`, không phải `.spec.js`).
   - Vì mẫu `test/*.spec.js` không khớp tệp nào, `node --test` chạy **0 test** (`# tests 0`), ghi nhận **0 lỗi** (`# fail 0`) và thoát với mã `0`. Nên phát biểu *"không có test nào lỗi"* đúng với kết quả đầu ra trên mặt chữ.

2. **Không đủ để nghiệm thu vì thiếu kiểm tra số test đã chạy:**
   - Khi đọc kết quả kiểm thử trong chặng kiểm tra của vòng lặp làm việc với agent, nguyên tắc bắt buộc là **xem số test đã chạy (`# tests`) và số test qua (`# pass`) trước khi xem số lỗi (`# fail`)**.
   - Nếu `# tests 0`, chặng kiểm tra hoàn toàn vô nghĩa: không bài kiểm tra nào xác minh được mã mới chạy đúng.
   - Thực tế, khi sửa lệnh test để chạy đủ 4 test có sẵn của dự án, test `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` lập tức thất bại (`# fail 1`) do `src/render.js` gọi `overdue(tasks)` thiếu `now`. Nếu Nam tin vào câu báo cáo của agent mà gửi cho chị Linh, ứng dụng sẽ lỗi ngay khi chạy thực tế.
