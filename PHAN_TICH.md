# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không nhập thêm | Danh sách stt. tên bưu cục: số bưu phẩm | Bưu cục rỗng in 0 bưu phẩm |
| 2. Nhận bưu phẩm | Số bưu cục (str chuyển int), mã (str), giờ (str HH:MM) | Đã nhận MA tại bưu cục TEN | Kiểm tra theo thứ tự: Bưu cục phải từ 1 đến k; Mã bưu phẩm phải có dạng VP và 4 chữ số; Mã bưu phẩm đã có: MA; Giờ phải có dạng HH:MM từ 06:00 đến 21:00; Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (giờ) |
| 3. Xem bảng kê chung | Không nhập thêm | Danh sách đã trộn và Tổng n bưu phẩm, c phép so sánh (không sửa dữ liệu gốc) | Rỗng: Tổng 0 bưu phẩm, 0 phép so sánh; 1 bưu cục vẫn trả list mới |
| 4. Xem trong khung giờ | Giờ bắt đầu, giờ kết thúc (2 str HH:MM) | Danh sách bưu phẩm trong khung giờ tính cả hai đầu | Giờ sai dạng: Giờ phải có dạng HH:MM từ 06:00 đến 21:00; Giờ ngược: Giờ bắt đầu không được muộn hơn giờ kết thúc; Không có: Không có bưu phẩm trong khung giờ này |
| 5. Thoát | Chọn 5 (str) | Tạm biệt! | Chọn ngoài 1 đến 5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo offices từ make_offices().
2. Lặp vô hạn: in menu chính, đọc lựa chọn 1 đến 5.
3. Chọn 1: duyệt offices in tên từng bưu cục và số lượng bưu phẩm.
4. Chọn 2: nhập số bưu cục, mã, giờ, gọi add_parcel; thành công in xác nhận, gặp ValueError in Lỗi kèm thông báo.
5. Chọn 3: gọi merge_all(offices), in các dòng bằng show_rows và in tổng số bưu phẩm cùng số phép so sánh.
6. Chọn 4: nhập giờ đầu và giờ cuối, gọi in_window; có dữ liệu thì gọi show_rows, rỗng thì in Không có bưu phẩm trong khung giờ này; gặp ValueError in Lỗi kèm thông báo.
7. Chọn 5: in Tạm biệt! và thoát. Chọn ngoài 1 đến 5 thì báo lỗi và lặp lại.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

Giải thuật merge_all:
B1. Khởi tạo merged = [] và total_comparisons = 0.
B2. Duyệt từng bưu cục trong offices theo đúng thứ tự danh sách: gọi merged, c = merge_two(merged, parcels) và cộng c vào total_comparisons.
B3. Hết vòng lặp, trả về (merged, total_comparisons).

Lưu đồ:
Bắt đầu, đặt merged = [], total = 0.
Kiểm tra còn bưu cục chưa trộn (Sai thì trả merged, total và Kết thúc).
Đúng thì gọi merge_two(merged, parcels) với hai chỉ số i, j, cộng số phép so sánh vào total, cập nhật merged rồi quay lại vòng lặp.

Chạy tay trên 3 bưu cục mẫu:
Sau bưu cục 1 (Cầu Giấy): [07:10 VP1001, 08:40 VP1004, 10:05 VP1007], số phép so sánh tích lũy là 0 (do merged đang rỗng).
Sau bưu cục 2 (Hà Đông): [07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 09:00 VP1005, 10:05 VP1007], tốn thêm 4 phép so sánh, tích lũy là 4.
Sau bưu cục 3 (Long Biên): [06:55 VP1003, 07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 08:40 VP1006, 09:00 VP1005, 10:05 VP1007, 11:30 VP1008], tốn thêm 7 phép so sánh, tích lũy là 11.

## 4. Quy định cùng giờ

merge_all duyệt bưu cục từ đầu đến cuối, luôn truyền bảng kê đã gộp của các bưu cục trước làm left và bưu cục mới làm right.
Trong merge_two, điều kiện left[i][0] <= right[j][0] ưu tiên lấy phần tử bên left khi hai giờ bằng nhau. Nhờ vậy bưu phẩm của bưu cục đứng trước luôn đi trước bưu phẩm cùng giờ của bưu cục đứng sau, đồng thời giữ tính ổn định xuyên suốt mọi lần trộn.

## 5. Chi phí khi có k bưu cục

Với k bưu cục, mỗi bưu cục có m bưu phẩm, trộn lần lượt sẽ chép:
Lần 1 chép m phần tử, lần 2 chép 2m, lần 3 chép 3m, ..., lần k chép km phần tử.
Tổng số phần tử được chép là m x (1 + 2 + ... + k) = m x k(k + 1)/2, xấp xỉ k^2 x m / 2.

Cách trộn tốn ít hơn: trộn theo cặp chia để trị (giống Merge sort), ghép từng đôi hai bưu cục thành k/2 danh sách, rồi tiếp tục ghép đôi qua log2(k) tầng cho tới khi còn 1 danh sách. Mỗi tầng chỉ chép đúng k x m phần tử nên tổng chi phí giảm xuống cỡ k x m x log2(k).
