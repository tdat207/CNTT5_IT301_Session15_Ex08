# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | 75, 99 | Sai |
| 1 | 99, 99 | Đúng, tăng count lên 1 |
| 2 | 99, 129 | Sai |
| 3 | 129, 149 | Sai |
| 4 | 149, prices[5] | IndexError vì không có prices[5] |

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa vòng lặp thì cặp 99, 99 vẫn bị tính do dòng 5 dùng dấu >=. Hàm đếm được 1 cặp lệch và gợi ý Insertion sort.

## 3. Lỗi với list một phần tử

Với [120], bad và len(prices) - 1 đều bằng 0. Bản cũ xét xếp ngược trước nên trả nhầm. Đưa nhánh bad == 0 lên trước là đủ.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có 3 lỗi. Bảng ghi số dòng trong mã ban đầu.

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Duyệt thừa một lượt | 4 | `[120]` |
| Tính cả hai giá bằng nhau | 5 | `[20, 20]` |
| Xét xếp ngược trước khi xét 0 cặp lệch | 13–16 | `[120]` sau khi sửa vòng lặp |

## 5. List xếp ngược

List giảm dần có n - 1 cặp lệch. Đảo list mất O(n), còn Bubble sort với 1000 phần tử giảm dần phải so sánh 1000 × 999 / 2 = 499500 lần.

## 6. Chi phí đo trước

Hàm đếm so sánh n - 1 lần với list có ít nhất một phần tử. List gần xếp xong thường chỉ cần khoảng n lần so sánh để chèn, nên đo trước chỉ đáng khi có thể bỏ hẳn bước xếp hoặc dùng cách nhanh hơn.

## 7. Một cặp lệch mà vẫn tốn nhiều

List [2, 3, 4, 5, 6, 1] chỉ lệch ở cặp 6, 1. Bốn lượt đầu so sánh 4 lần, lượt chèn số 1 so thêm 5 lần, tổng là 9.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| `[120]` | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| `[20, 20]` | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| `[20, 10]` | 1, Xếp ngược: đảo list | 1, Xếp ngược: đảo list |
| `[75, 99, 99, 129, 149]` | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| `[259, 99, 389, 149, 459, 129]` | 3, Xáo trộn: sorted() | 3, Xáo trộn: sorted() |
