# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|Xem quầy thuốc |Không có |Hiển thị danh sách thuốc và thông tin mảng |Quầy rỗng thì không có thuốc để hiển thị |
|Nhập thuốc |Mã, tên, số hộp |Thêm thuốc mới hoặc cộng số hộp nếu thuốc đã có | Mã sai: "Mã thuốc phải có dạng LC và 3 chữ số", số hộp sai: "Số hộp phải là số nguyên dương", tên trống: "Tên thuốc không được để trống" |
|Tra cứu |Mã thuốc |Hiển thị vị trí, tên và số hộp nếu tìm thấy |Không tìm thấy: "Không có thuốc này" |
|Bán thuốc |Mã thuốc, số hộp |Trừ số hộp trong kho |Không có thuốc: "Không có thuốc 'MÃ'"; số hộp sai: "Số hộp phải là số nguyên dương", không đủ hàng: "Không đủ hàng: còn n hộp" |
|Thoát chương trình |Chọn số 5 |Đóng chương trình |Chọn sai: "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5" |


## 2. Luồng chương trình
- Tạo quầy thuốc với 3 thuốc mẫu
- Hiển thị menu để người dùng chọn chức 
- Chọn 1: Hiển thị danh 
- Chọn 2: Nhập mã, tên, số hộp. Nếu thuốc đã có thì cộng thêm, chưa có 
- Chọn 3: Tìm thuốc theo mã và 
- Chọn 4: Kiểm tra số lượng 
- Chọn 5
- Nếu nhập sai thì báo lỗi và quay lại menu
## 3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

Tổng số lần chép khi thêm n thuốc:
Mỗi lần mảng đầy các phần tử cũ được chép sang mảng mới, thêm 9 thuốc thì số lần chép là 1 + 2 + 4 + 8 = 15
Với n phần tử thì tổng số lần chép nhỏ hơn 2n nên thêm một phần tử trung bình chỉ mất O(1), dù có lúc phải mở rộng mảng

## 4. Tìm theo mã và Big-O

| Thao tác | Big-O | Lý do |
|---|---|---|
| Thêm khi mảng chưa đầy | O(1) | Gán vào ô trống cuối cùng |
| Thêm khi mảng đầy | O(n) | Phải chép các phần tử cũ sang mảng mới |
| Thêm trung bình | O(1) | Không phải lần thêm nào cũng cần mở rộng mảng |
| Tìm thuốc | O(n) | Có thể phải kiểm tra tất cả phần tử |
| Lấy danh sách thuốc | O(n) | Duyệt qua các phần tử đang lưu |
