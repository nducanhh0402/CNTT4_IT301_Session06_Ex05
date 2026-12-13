# Phân tích lỗi: bộ đệm điểm GPS

## 1. _size và _capacity sau 6 lần append (mã hiện tại)

| Lần append | _size | _capacity | Số tham chiếu chép thêm |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 3 | 1 |
| 3 | 3 | 3 | 0 |
| 4 | 4 | 5 | 3 |
| 5 | 5 | 5 | 0 |
| 6 | 6 | 7 | 5 |

Vì sao len ra 7: `__len__` trả về `_capacity` thay vì `_size`.

## 2. Chỉ số _normalize_index cho qua; chỉ số trỏ vào ô dự phòng

Mã cũ cho qua chỉ số `6` (ô `None` dự phòng) thay vì báo lỗi.

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Tăng thêm 2 ô mỗi lần khiến 10.000 điểm phải chép `25.000.000` lần, trung bình `O(n)`.

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Gấp đôi dung lượng với 10 điểm chép 15 lần, còn 10.000 điểm chép `16.383` lần.

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

Dư tối đa gần một nửa số ô để đổi lấy tốc độ `append` `O(1)`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng `DynamicArray()` | `len == 0`, đọc `a[0]` báo `IndexError` | Đạt |
| Mảng 6 phần tử, đọc `a[6]` | Báo `IndexError` | Đạt |
| 8 lần `append` | `len == 8`, `copies == 7` | Đạt |
