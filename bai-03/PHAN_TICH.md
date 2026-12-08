# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | Từng đơn kèm STT và `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| 2 | `mã đơn` (str), `số tiền` (str -> int > 0) | `Đã nhận đơn <MÃ>. Có <n> đơn.` | `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`, `Lỗi: Số tiền phải là số nguyên dương` |
| 3 | `mã đơn` (str) | `Đã hủy <k> đơn.` (chuyển mọi đơn `"MOI"` trùng mã sang `"HUY"`) | `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4 (3 thao tác) | Chọn `1`/`2`/`3` (str) | `Đã bỏ <k> đơn hủy. Còn <n> đơn.` / `Đã gộp <k> đơn trùng. Còn <n> đơn.` / `Đã đảo thứ tự danh sách.` | Chỉ gộp đơn liền nhau (`A, B, A` giữ nguyên); rỗng hoặc 1 đơn không lỗi; menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu chính | Lựa chọn `1`..`5` (str) | Chạy mục tương ứng; chọn `5` in `Đã chốt danh sách đơn. Tạm biệt!` và thoát | Nhập sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `orders = make_orders()`.
2. Lặp vô hạn:
   - In menu chính, đọc `choice`.
   - Chọn `"1"`: in danh sách đơn và tổng số đơn (hoặc báo trống).
   - Chọn `"2"`: nhập mã và số tiền, gọi `add_order`; bắt `ValueError` in `Lỗi: ...`.
   - Chọn `"3"`: nhập mã, gọi `cancel_order` chuyển sang `"HUY"`; nếu không tìm thấy đơn `"MOI"` thì bắt `ValueError` in `Lỗi: ...`.
   - Chọn `"4"`: hiện menu phụ; chạy `drop_cancelled`, `merge_duplicates`, hoặc `reverse_in_place` đều tại chỗ trên `orders`.
   - Chọn `"5"`: in lời chào và `break`.
   - Khác `"1"`..`"5"`: báo không hợp lệ và lặp lại.

## 3. Chạy tay compact

Trên 9 đơn mẫu (`PC1001, PC1002(HUY), PC1003, PC1003, PC1004(HUY), PC1005, PC1005, PC1005, PC1006`):

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 (`PC1001`, MOI) | 0 -> 1 | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 0 |
| 1 (`PC1002`, HUY) | 1 | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 0 |
| 2 (`PC1003`, MOI) | 1 -> 2 | `PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 2 |
| 3 (`PC1003`, MOI) | 2 -> 3 | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | 4 |
| 4 (`PC1004`, HUY) | 3 | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | 4 |
| 5 (`PC1005`, MOI) | 3 -> 4 | `PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006` | 6 |
| 6 (`PC1005`, MOI) | 4 -> 5 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006` | 8 |
| 7 (`PC1005`, MOI) | 5 -> 6 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006` | 10 |
| 8 (`PC1006`, MOI) | 6 -> 7 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004` | 12 |

Kết quả trả về: `(7, 12)`.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần xóa 1 đơn hủy ở vị trí `i` phải dịch `n - i - 1` phần tử phía sau; với `k` đơn hủy tốn cỡ `k * n` lượt dịch | O(n²) |
| Dồn tại chỗ | Mỗi phần tử chỉ xét đúng 1 lần trong một lượt duyệt (`read` từ `0` đến `n - 1`) | O(n) |

Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được: việc cắt bỏ phần đuôi ở cuối list không làm dịch chuyển bất kỳ phần tử nào phía trước, chỉ thu gọn kích thước list một lần duy nhất sau vòng lặp nên toàn bộ thao tác vẫn giữ độ phức tạp **O(n)**.
