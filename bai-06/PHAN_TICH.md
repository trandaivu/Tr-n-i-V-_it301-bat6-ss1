# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Chia đôi bằng số nguyên

`batch / 2` cho số thực (`float`). Dùng `(batch + 1) // 2` cho nửa lớn và `batch // 2` cho nửa còn lại. Với 625 đơn, hai nửa là 313 và 312, tổng vẫn là 625.

## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | `batch` trước | `batch >= 500` | `batch` sau |
|---|---|---|---|
| 1 | 1000 | Đúng | 500.0 |
| 2 | 500.0 | Đúng | 250.0 |
| 3 | 250.0 | Sai | Dừng |

Điều kiện `>=` vẫn cho chia khi lô đã vừa sức chứa. Đổi thành `batch > capacity`.

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt đã chia | `batch / 2` | `batch // 2` |
|---|---|---|
| 0 | 100 | 100 |
| 1 | 50.0 | 50 |
| 2 | 25.0 | 25 |
| 3 | 12.5 | 12 |
| 7 | 0.78125 | 0 |
| 8 | 0.390625 | 0 |

Cả hai cách chia đều giữ `batch >= 0`, nên điều kiện cũ luôn đúng. Trả về `None` trước vòng lặp nếu `capacity <= 0`.

## 4. Số lần chia đôi theo n

| n | Số lần chia |
|---|---|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

Với sức chứa 500, mỗi lần tăng số đơn gấp 10 làm tăng lần lượt 4, 3 và 3 lượt chia.

## 5. Vì sao là O(log n)

Mỗi lượt giảm kích thước lô xuống khoảng một nửa, nên số lượt tăng theo logarit của số đơn. Đổi cơ số log chỉ nhân với một hằng số, nên Big-O vẫn là `O(log n)`.

## 6. Ước lượng với 8.000.000 đơn

Ước lượng 14 lượt với sức chứa 500 vì `2**13 < 8_000_000 / 500 <= 2**14`. Chạy `split_batches(8_000_000, 500)` cho `(14, 489)`.
