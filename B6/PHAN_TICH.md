# Phân tích lỗi: báo cáo số đơn theo khung giờ

## 1. List gộp của mã hiện tại

`load_times` hiện tại trả về:
`['07:05', '07:40', '08:00', '09:15', '10:00', '07:30', '08:00', '08:45', '10:00', '11:20']`

Cặp phần tử liền kề đầu tiên vi phạm thứ tự tăng dần là `'10:00'` (chỉ số 4) và `'07:30'` (chỉ số 5) vì `'10:00' > '07:30'`.

## 2. Vị trí chèn trên list chưa xếp

- Trên list chưa xếp (`lo = 0, hi = 10`): `mid = 5` có `times[5] = '07:30' < '08:00'` nên `lo = 6`; tiếp theo `mid = 8` (`'10:00'`) -> `hi = 8`, `mid = 7` (`'08:45'`) -> `hi = 7`, `mid = 6` (`'08:00'`) -> `hi = 6`. Hàm trả về `6`.
- Trên list đã xếp đúng: `mid = 5` (`'08:45'`) -> `hi = 5`, `mid = 2` (`'07:40'`) -> `lo = 3`, `mid = 4` (`'08:00'`) -> `hi = 4`, `mid = 3` (`'08:00'`) -> `hi = 3`. Hàm trả về `3`.
- Lý do sai: tìm kiếm nhị phân giả định list tăng dần, nên khi gặp `times[5] = '07:30' < '08:00'` nó mặc định toàn bộ đoạn `0..5` đều nhỏ hơn `'08:00'`, tính nhầm cả `'08:00'`, `'09:15'`, `'10:00'` của `kho_a`.

## 3. Ngày chỉ có một kho

Khi chỉ có một kho gửi đơn thì list kho kia rỗng (`[]`), phép nối `kho_a + []` (hoặc `[] + kho_b`) giữ nguyên thứ tự tăng dần có sẵn của kho đó nên các hàm `bisect` chạy đúng.

## 4. Lỗi đếm trùng ở biên

Sau khi sửa `load_times`, tổng ba khung vẫn ra `5 + 6 + 3 = 14 / 10` do dòng `return bisect_right(times, end) - bisect_left(times, start)`. Hàm `bisect_right(times, end)` đếm luôn cả các đơn có giờ đúng bằng `end`, khiến đơn lúc `08:00` và `10:00` bị đếm ở cả hai khung liền kề.

| Giờ | bisect_left | bisect_right |
|---|---|---|
| `"08:00"` | `3` | `5` |
| `"10:00"` | `7` | `9` |
| `"12:00"` | `10` | `10` |

## 5. Quy ước [start, end) và hàm bisect

Khung `[start, end)` gồm các đơn thỏa `start <= t < end`, bằng (số đơn `< end`) trừ (số đơn `< start`). Vì `bisect_left(times, x)` chính là số phần tử nhỏ hơn `x`, cả hai biên đều phải dùng `bisect_left`: `bisect_left(times, end) - bisect_left(times, start)`.

Nếu đổi thành khung đóng `[start, end]` (`start <= t <= end`) thì lấy (số đơn `<= end`) trừ (số đơn `< start`), dùng `bisect_right(times, end) - bisect_left(times, start)`.

## 6. Gộp bằng sorted hay merge

Gọi `n` là tổng số đơn của hai kho:
- Dùng `sorted(kho_a + kho_b)`: sắp xếp tổng quát tốn `O(n log n)` trong trường hợp tổng quát (trên CPython, Timsort nhận diện được hai đoạn tăng sẵn nên chạy gần `O(n)`).
- Dùng hàm `merge` hai con trỏ (Session 17): tận dụng trực tiếp việc hai list đã tăng dần, duyệt tuyến tính một lượt nên luôn đạt `O(n)`.

## 7. Độ phức tạp

`count_in_window` gọi hai lần `bisect_left` trên list `n` đơn và thực hiện một phép trừ, nên độ phức tạp thời gian là `O(log n)`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Khung rỗng: `count_in_window(times, "08:00", "08:00")` | `0` | `0` |
| Khung sai: `count_in_window(times, "10:00", "08:00")` | `Khung giờ không hợp lệ: 10:00 - 08:00` | `Khung giờ không hợp lệ: 10:00 - 08:00` |
| List rỗng: `count_in_window([], "07:00", "12:00")` | `0` | `0` |
| Hai khung liền nhau phủ cả buổi: `count_in_window(times, "07:00", "09:00") + count_in_window(times, "09:00", "12:00")` | `10` (`6 + 4`) | `10` (`6 + 4`) |
| Giờ trùng đúng biên `08:00`, `10:00`: `count_in_window(times, "07:00", "08:00")` và `count_in_window(times, "08:00", "10:00")` | `3` và `4` | `3` và `4` |
