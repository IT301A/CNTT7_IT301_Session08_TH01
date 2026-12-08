
# Phân tích và thiết kế: hàng chờ Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Lựa chọn menu (str) | In danh sách khách và số khách đang chờ | Hàng trống: None, Đang chờ: 0 khách |
| 2. Lấy số | Lựa chọn menu (str) | Cấp số mới VP001, VP002... và thông báo số khách phía trước | Không dùng lại số đã cấp |
| 3. Gọi khách tiếp theo | Lựa chọn menu (str) | Mời khách đến quầy | Hàng trống: Lỗi: danh sách rỗng, không có phần tử để lấy |
| 4. Tra vị trí | Số thứ tự (str) | In vị trí khách và số khách phía trước | Sai định dạng: Lỗi: Số thứ tự phải có dạng VP và 3 chữ số; không tồn tại: Lỗi: Không có số VPxxx trong hàng chờ |
| 5. Khách bỏ về | Số thứ tự (str) | Thông báo đã xóa khách khỏi hàng chờ | Sai định dạng hoặc không tồn tại: thông báo lỗi tương ứng |
| 6. Thoát | Lựa chọn menu (str) | In thông báo thoát chương trình | Chọn ngoài 1-6: Lỗi: Vui lòng chọn chức năng từ 1 đến 6. |

## 2. Luồng chương trình

Bước 1: Khởi tạo
- Tạo hàng chờ bằng make_line().
- Cấp sẵn 4 số từ VP001 đến VP004.
- Khởi tạo head, tail và issued.

Bước 2: Hiển thị menu
- Gọi show_menu().
- Nhập lựa chọn từ bàn phím.

Bước 3: Xử lý chức năng
- Chọn 1: Duyệt danh sách và đếm số khách.
- Chọn 2: Tăng issued, tạo số mới và thêm node vào cuối.
- Chọn 3: Xóa node đầu tiên, cập nhật head.
- Chọn 4: Chuẩn hóa số thứ tự và tìm vị trí khách.
- Chọn 5: Chuẩn hóa số thứ tự và xóa khách.
- Chọn 6: Kết thúc chương trình.
- Lựa chọn khác: In thông báo lỗi và tiếp tục vòng lặp.

Bước 4: Xử lý ngoại lệ
- IndexError: Khi gọi khách nhưng hàng trống.
- ValueError: Khi nhập sai định dạng hoặc số thứ tự không tồn tại.
- Sau khi xử lý lỗi, chương trình tiếp tục hiển thị menu.

## 3. Sơ đồ head, tail sau từng thao tác

Quy ước:
- head: Khách được gọi tiếp theo.
- tail: Khách vừa lấy số.
- None: Không trỏ đến node nào.

### Ban đầu: Hàng chờ có 4 khách

head                                      tail
 |                                         |
 v                                         v
[VP001] -> [VP002] -> [VP003] -> [VP004] -> None

### Thao tác 1: Gọi khách VP001

head chuyển sang VP002.

           head                            tail
            |                               |
            v                               v
          [VP002] -> [VP003] -> [VP004] -> None

### Thao tác 2: Lấy số VP005

Thêm node mới sau tail và cập nhật tail.

           head                                      tail
            |                                         |
            v                                         v
          [VP002] -> [VP003] -> [VP004] -> [VP005] -> None

### Thao tác 3: Khách cuối VP005 bỏ về

Xóa node cuối, tail lùi về VP004.

           head                            tail
            |                               |
            v                               v
          [VP002] -> [VP003] -> [VP004] -> None

### Thao tác 4: Gọi khách cuối cùng

head = None
tail = None

None

Nếu lấy số mới VP006, node VP006 đồng thời trở thành head và tail.

## 4. Trường hợp biên

| Phương thức | Trường hợp | Trước | Sau / kết quả |
|---|---|---|---|
| remove_first() | Hàng rỗng | head = None, tail = None | Báo IndexError(EMPTY_MESSAGE) |
| remove_first() | Một node | head = tail = VP001 | Trả VP001, head = tail = None |
| remove_first() | Nhiều node | VP001 -> VP002 | Trả VP001, head = VP002, tail giữ nguyên |
| remove() | Hàng rỗng | Không có node | Trả False |
| remove() | Một node, xóa đúng | VP001 | Trả True, head = tail = None |
| remove() | Xóa trúng head | VP001 -> VP002 | Trả True, head chuyển sang VP002 |
| remove() | Xóa trúng tail | VP001 -> VP002 -> VP003 | Trả True, tail lùi về VP002 |
| remove() | Xóa node giữa | VP001 -> VP002 -> VP003 | Trả True, VP001 nối trực tiếp VP003 |
| remove() | Không có giá trị | VP001 -> VP002 | Trả False, danh sách giữ nguyên |

## 5. Big-O

Gọi n là số node trong hàng chờ.

| Phương thức | Big-O | Lý do |
|---|---|---|
| add_last() | O(1) | Thêm trực tiếp sau tail, không cần duyệt |
| remove_first() | O(1) | Xóa trực tiếp node head |
| count() | O(n) | Duyệt danh sách để đếm |
| find() | O(n) | Có thể phải duyệt hết danh sách để tìm |
| remove() | O(n) | Phải tìm node cần xóa và node đứng trước |
| take_ticket() | O(1) | Tăng issued và thêm node cuối |
| make_line() | O(1) | Luôn tạo cố định 4 node |
| normalize() | O(1) | Kiểm tra chuỗi có độ dài cố định |
| call_next() | O(1) | Gọi remove_first() |
| position() | O(n) | Tìm vị trí khách trong danh sách |
| leave() | O(n) | Tìm và xóa khách khỏi danh sách |
| to_text() | O(n) | Duyệt toàn bộ danh sách để tạo chuỗi |

Kết luận:

Sử dụng danh sách liên kết đơn có head và tail giúp thao tác thêm khách cuối hàng và gọi khách đầu hàng đạt O(1), không cần dịch chuyển các phần tử như khi sử dụng list.pop(0).

Thao tác tìm kiếm và xóa khách ở vị trí bất kỳ vẫn có độ phức tạp O(n) do phải duyệt danh sách.

Việc cập nhật chính xác head và tail giúp tránh mất dữ liệu khi khách bỏ về hoặc khi hàng chờ trở nên trống.
