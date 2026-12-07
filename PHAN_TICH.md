# Phân tích lỗi nhật ký chuyến đi

## Mô phỏng mở rộng mảng động

| Append thứ | Size trước khi mở rộng | Capacity mới | Tham chiếu phải chép |
|---:|---:|---:|---:|
| 2 | 1 | 2 | 1 |
| 3 | 2 | 4 | 2 |
| 5 | 4 | 8 | 4 |
| 9 | 8 | 16 | 8 |

Tổng cộng chép 1 + 2 + 4 + 8 = **15 tham chiếu**. Trong `simulate_append`,
dòng `copies += 1` đếm sai: phải cộng `size`, tức số tham chiếu đang nằm trong
mảng cũ. Capacity được cập nhật đúng nên kích thước cuối vẫn là 16.

Với n = 2ᵏ lần append (capacity ban đầu 1), số tham chiếu được chép là:

`1 + 2 + 4 + ... + 2ᵏ⁻¹ = 2ᵏ - 1 = n - 1`.

Do đó tổng công việc của n lần append là O(n), trung bình khấu hao mỗi lần
append là O(1). Các lần mở rộng riêng lẻ vẫn có thể chép nhiều tham chiếu.

## Chi phí nối list và thời gian đo mã cũ

Với `log = log + [event]`, ở lần thêm thứ i (đếm từ 1), list mới phải chép i - 1
tham chiếu từ list cũ. Tổng số tham chiếu chép khi thêm n sự kiện là
`0 + 1 + ... + (n - 1) = n(n - 1)/2`, tức O(n²). Với 100.000 sự kiện, con số
là **4.999.950.000 tham chiếu**, xấp xỉ 5 tỷ.

Đo `build_log` của mã cũ trên máy thực hiện bài tập (giây):

| Số sự kiện | Thời gian |
|---:|---:|
| 5.000 | 0,042541 |
| 10.000 | 0,196960 |
| 20.000 | 0,615195 |

Khi n tăng gấp đôi, các lần đo trên tăng lần lượt khoảng 4,63 lần và 3,12 lần.
Số đo thực tế chịu ảnh hưởng của tải máy và chi phí cố định; xu hướng tiến về
4 lần khi n gấp đôi phù hợp với độ phức tạp O(n²), không phải tăng tuyến tính.
Thay bằng `list(events)` tạo list mới một lượt, thời gian O(n).

## Dung lượng nhật ký

`sys.getsizeof(log)` chỉ đo đối tượng list và vùng chứa các tham chiếu; nó
không cộng dung lượng các đối tượng mà list trỏ tới. Vì vậy list chứa một
chuỗi 1.000 ký tự vẫn có thể có `getsizeof` nhỏ: list chỉ lưu một tham chiếu.
Hàm `log_bytes` được sửa để cộng `sys.getsizeof` của list và từng bản ghi.
Đây là tổng kích thước nông của list và bản ghi, không tính các đối tượng lồng
bên trong bản ghi nếu chúng có.

## Bộ dữ liệu thử và kết quả mong đợi

**`simulate_append`**

| n | Kết quả mong đợi `(capacity, số tham chiếu chép)` |
|---:|---:|
| 1 | `(1, 0)` |
| 5 | `(8, 7)` |
| 10 | `(16, 15)` |
| 1000 | `(1024, 1023)` |

**`log_bytes`** (kết quả byte nêu theo công thức để không phụ thuộc phiên bản
Python/kiến trúc):

| Dữ liệu | Kết quả mong đợi |
|---|---|
| `[]` | `sys.getsizeof([])` |
| `["GB2001"]` | `sys.getsizeof(["GB2001"]) + sys.getsizeof("GB2001")` |
| `["GB2001 " + "x" * 1000]` | `sys.getsizeof(log) + sys.getsizeof(log[0])`, lớn hơn 400 byte |
