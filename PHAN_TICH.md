# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
Với danh sách today có len(orders)=4 điều kiện i < len(orders) - 1 tương đương i < 3
Với lại biến i chỉ nhận các giá trị bao gồm 0, 1 và 2
nên từ đó mã Dh0903 với i là 3 ,4 sẽ không được duyệt 
## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0| DH0901|Đã giao | Không khớp mã, tăng i|
| 2 | 1| DH0902|Đã hủy | Gặp continue, nhảy về đầu vòng lặp|
| 3 | 1| DH0902|Đã hủy | Tiếp tục gặp continue|

Vì sao vòng lặp không dừng:
  vì từ lần lặp thứ 2 thì giá trị của i luôn không đổi nên khi gặp lệnh DH0902 có trạng thái là đã hủy thì lệnh continue ngay lập tức bỏ qua vòng lặp tiếp theo và bỏ qua lệnh i += 1 ở cuối thân vòng lặp, khiến điều kiện i < len(orders) - 1 (1 < 2) luôn đúng vĩnh viễn
## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
## 4. Đơn đã hủy có được cộng vào checked không
Không vì trong code hiện tại, khi gặp đơn "Đã hủy" thì lệnh continue chạy trước dòng checked += 1 nên chương trình bỏ qua bước cộng này.
## 5. Tra mã DH0902 phải trả về gì
em nghĩ là trả về (none, 3) vì đơn có trạng thái đã hủy thì được xem như là không tồn tại trong hệ thống , và hê thống cũng phải duyệt 1 lần hết các đơn thì mới kết luận là không tìm thấy 
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Trường hợp tốt nhất: Xét 1 đơn 
Trường hợp xấu nhất: Xét n đơn. Xảy ra khi mã cần tìm không có trong danh sách, nằm ở vị trí cuối cùng (i = n - 1), hoặc thuộc về một đơn có trạng thái "Đã hủy".
## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có |orders = [{"code": "DH01", "status": "Đã hủy"}, {"code": "DH02", "status": "Đang giao"}], code = "DH02" | (1, 2)| (1, 2)|
| Mã không có |orders = [{"code": "DH01", "status": "Đã giao"}, {"code": "DH02", "status": "Đã hủy"}], code = "DH02" | (None, 2)| (None, 2)|
| Danh sách rỗng |orders = [], code = "DH01" |(None, 0) |(None, 0) |
