# Phân tích lỗi: hàm đo hiệu năng

## 1. Tính tay thời gian thật ở n = 1.000
- Thời gian thật của một lần `scan_catalog` không bị máy làm chậm: $0.002 \times 1000 / 1000 = 0.002\text{ s} = 2.000\text{ ms}$.
- Thời gian của `load_catalog(1000)`: $0.05 \times 1000 / 1000 = 0.05\text{ s} = 50.000\text{ ms}$.
- Mã hiện tại bấm giờ cả việc tạo danh mục `make_input(n)` và việc chạy hàm `func(data)` giữa hai lần đọc đồng hồ `start = clock()` và `elapsed = clock() - start`[cite: 1].

## 2. Lỗi bấm giờ cả phần tạo dữ liệu
- Dòng đặt việc tạo dữ liệu vào trong phần bấm giờ: `data = make_input(n)` nằm sau `start = clock()` trong vòng lặp `for _ in range(repeat):`[cite: 1].
- Lỗi này trái với bước **B1** (gọi `make_input(n)` một lần, ngoài phần bấm giờ) và **B2** (chỉ đọc đồng hồ ngay trước và ngay sau lời gọi `func(data)`).
- Số lần `make_input(n)` bị gọi thừa cho mỗi kích thước `n`: `repeat - 1` lần (với `repeat = 5`, bị gọi thừa `4` lần cho mỗi `n`).

## 3. Lỗi giữ sai lần chạy
- Mã hiện tại giữ lần chạy **lớn nhất** (chậm nhất) trong `repeat` lần do khởi tạo `best = 0` và điều kiện `if elapsed > best:`[cite: 1].
- Lần chậm nhất không đại diện cho chi phí thật của hàm vì nó chịu thêm độ trễ lớn nhất do hệ thống/nhiễu nền (`NOISE`), không phản ánh thời gian thực thi thuần của thuật toán.
- Cách sửa: khởi tạo `best = float("inf")` và đổi điều kiện thành `if elapsed < best:` (hoặc `best = elapsed if best is None or elapsed < best else best`).

## 4. Lỗi đơn vị
- Ở `n = 1.000`, lần chạy chậm nhất có `NOISE[0] = 0.004 s`. Tổng thời gian ghi nhận là:
  $$0.05\text{ s (load)} + 0.002\text{ s (scan)} + 0.004\text{ s (noise)} = 0.056\text{ s}$$
- Giá trị được lưu trực tiếp là `0.056` (đơn vị giây) vì thiếu phép đổi đơn vị từ **giây sang mili giây** (`best * 1000`).

## 5. Bảng số đo sau khi sửa

| n | Thời gian từng lần chạy (ms) | Lần được giữ | Tỉ lệ |
|---|---|---|---|
| 1.000 | 6.000, 2.000, 3.000, 2.500, 4.000 | Lần 2 (2.000 ms, noise = 0.0) | — |
| 2.000 | 8.000, 4.000, 5.000, 4.500, 6.000 | Lần 2 (4.000 ms, noise = 0.0) | x2.0 |
| 4.000 | 12.000, 8.000, 9.000, 8.500, 10.000 | Lần 2 (8.000 ms, noise = 0.0) | x2.0 |
| 8.000 | 20.000, 16.000, 17.000, 16.500, 18.000 | Lần 2 (16.000 ms, noise = 0.0) | x2.0 |

## 6. Vì sao truyền đồng hồ vào hàm
- Tách phụ thuộc vào đồng hồ thật (`time.perf_counter`) để có thể tiêm đồng hồ giả lập (`SimClock`) khi kiểm thử.
- Lợi ích cho việc viết test: kết quả đo mang tính xác định (deterministic), không phụ thuộc tốc độ CPU hay tải hệ thống tại thời điểm chạy `pytest`, không phải `time.sleep`, chạy nhanh và kiểm chứng chính xác từng chữ số thập phân.

## 7. Bộ dữ liệu thử

| Tình huống | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `repeat = 1`, `cost = 0.25s`, `noise = [0.0]` | `[(1, 250.0)]` | `[(1, 250.0)]` |
| `sizes = []` (rỗng) | `[]`, `table([]) == []` | `[]`, `table([]) == []` |
| Lần chậm nhất nằm đầu: `cost = 0.010s`, `noise = [0.5, 0.2, 0.0, 0.3]` | `[(1, 10.0)]` | `[(1, 10.0)]` |
| Lần chậm nhất nằm cuối: `cost = 0.010s`, `noise = [0.0, 0.2, 0.9]` | `[(1, 10.0)]` | `[(1, 10.0)]` |
| `make_input` rất chậm (`3.0s`), `cost(n) = n * 0.001s`, `sizes = [10, 20]`, `repeat = 3` | `[(10, 10.0), (20, 20.0)]` | `[(10, 10.0), (20, 20.0)]` |