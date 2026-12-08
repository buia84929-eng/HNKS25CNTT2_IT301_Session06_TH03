Phân tích và thiết kế: dọn đơn Pharmacity

1. Input / Output
- Chức năng 1: Xem danh sách đơn
Dữ liệu nhập (kiểu): Không có
Kết quả in ra khi hợp lệ: Danh sách mã đơn, trạng thái, số tiền
Thông báo trong các bẫy: Danh sách đơn trống

- Chức năng 2: Nhận đơn
Dữ liệu nhập (kiểu): Mã đơn (str), số tiền (str)
Kết quả in ra khi hợp lệ: Thông tin đơn vừa nhận
Thông báo trong các bẫy: Mã đơn phải có dạng PC và 4 chữ số; Số tiền phải là số nguyên dương

- Chức năng 3: Hủy đơn
Dữ liệu nhập (kiểu): Mã đơn (str)
Kết quả in ra khi hợp lệ: Đã hủy k đơn
Thông báo trong các bẫy: Không có đơn <MÃ> đang chờ

- Chức năng 4: Dọn danh sách
Dữ liệu nhập (kiểu): Lựa chọn thao tác (str)
Kết quả in ra khi hợp lệ: Số đơn đã bỏ, số đơn đã gộp hoặc thông báo đã đảo thứ tự
Thông báo trong các bẫy: Lựa chọn không hợp lệ. Danh sách rỗng hoặc một đơn vẫn xử lý bình thường; chỉ gộp mã trùng liền nhau

- Chức năng 5: Thoát
Dữ liệu nhập (kiểu): Không có
Kết quả in ra khi hợp lệ: Đã chốt danh sách đơn. Tạm biệt!
Thông báo trong các bẫy: Không có

2. Luồng chương trình
- Khởi tạo danh sách bằng make_orders()
- Hiển thị menu và nhập lựa chọn
- Kiểm tra dữ liệu, gọi hàm nghiệp vụ tương ứng
- Dọn đơn bằng hai chỉ số, thực hiện tại chỗ
- Bắt lỗi và thông báo nếu nhập sai
- Lặp lại menu đến khi chọn 5 thì thoát

3. Chạy tay compact
Chỉ số đọc: 0, 1, 2, 3, 4, 5, 6, 7, 8.
Chỉ số ghi (trước mỗi bước): 0, 1, 1, 2, 3, 3, 4, 5, 6.
Danh sách mã sau từng bước:
- Bước 1, 2: [1, 2, 3, 3, 4, 5, 5, 5, 6]
- Bước 3: [1, 3, 2, 3, 4, 5, 5, 5, 6]
- Bước 4, 5: [1, 3, 3, 2, 4, 5, 5, 5, 6]
- Bước 6: [1, 3, 3, 5, 4, 2, 5, 5, 6]
- Bước 7: [1, 3, 3, 5, 5, 2, 4, 5, 6]
- Bước 8: [1, 3, 3, 5, 5, 5, 4, 2, 6]
- Bước 9: [1, 3, 3, 5, 5, 5, 6, 2, 4]
Số lần gán (cộng dồn): 0, 0, 2, 4, 4, 6, 8, 10, 12
Kết quả: 7 đơn MOI, 12 lần gán

4. remove trong vòng lặp và dồn tại chỗ
- Cách : remove trong vòng lặp
Số phần tử bị dịch : 7 + 4 = 11 (với 9 đơn mẫu)
Big-O : O(n^2) trong trường hợp xấu nhất

- Cách : Dồn tại chỗ
Số phần tử bị dịch : 0, thực hiện 12 lần gán
Big-O : O(n)
del orders[k:] chỉ xóa phần đuôi một lần, không phải dịch các phần tử phía trước nên tổng thời gian vẫn là O(n)
Chọn dồn tại chỗ vì giữ nguyên thứ tự đơn MOI và phù hợp với 200.000 đơn