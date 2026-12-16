
# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem toàn bộ | Chọn 1 | In danh sách và tổng số khách | Lựa chọn không hợp lệ |
| Xem một trang | Vị trí (int) | In tối đa 3 khách | Vị trí phải là số nguyên; vị trí phải từ 1 đến n |
| Khách đặt cọc | Mã khách (str) | Thêm khách vào cuối danh sách | Mã sai định dạng; khách đã tồn tại |
| Chèn ưu tiên | Mã khách (str), vị trí (int) | Chèn khách vào vị trí yêu cầu | Mã sai, mã trùng, vị trí sai |
| Hủy suất | Vị trí (int) | Xóa khách tại vị trí | Danh sách đặt cọc đang trống; vị trí sai |
| Thoát | Chọn 5 | Kết thúc chương trình | Lựa chọn không hợp lệ |

## 2. Luồng chương trình

1. Tạo danh sách mẫu KH101 đến KH105.
2. Hiển thị menu chính và nhận lựa chọn.
3. Nếu chọn xem danh sách, chọn xem toàn bộ hoặc một trang 3 khách.
4. Nếu chọn đặt cọc, kiểm tra mã rồi thêm vào cuối.
5. Nếu chọn chèn ưu tiên, kiểm tra mã, kiểm tra vị trí rồi chèn.
6. Nếu chọn hủy, kiểm tra danh sách và vị trí rồi xóa khách.
7. Nếu chọn 5, kết thúc chương trình.
8. Nếu nhập sai, thông báo lỗi và quay lại menu.

## 3. Sơ đồ con trỏ khi chèn, hủy

### Chèn vào đầu

Trước:

head -> A -> B -> C -> None
                  tail

Sau:

head -> X -> A -> B -> C -> None
                       tail

- X.next trỏ đến head cũ.
- Cập nhật head = X.

### Chèn vào giữa

Trước:

head -> A -> B -> C -> None

Sau:

head -> A -> X -> B -> C -> None

- X.next = A.next.
- A.next = X.

### Chèn vào cuối (n + 1)

Trước:

head -> A -> B -> C -> None
                  tail

Sau:

head -> A -> B -> C -> X -> None
                       tail

- tail.next = X.
- tail = X.

### Hủy ở cuối (vị trí n)

Trước:

head -> A -> B -> C -> None
                  tail

Sau:

head -> A -> B -> None
             tail

- Node B trỏ đến None.
- Cập nhật tail = B.

## 4. Số node đi qua và Big-O

| Phương thức | Số node đi qua (vị trí k) | Big-O |
|---|---|---|
| get(k) | Tối đa k + 1 node | O(n) |
| insert_at(k) | k node | O(n) |
| remove_at(k) | k node | O(n) |
| page(k) | k - 1 + tối đa 3 node | O(n) |

Trong đó n là tổng số khách trong danh sách.

## 5. So với list Python

- **Danh sách liên kết đơn:** Chèn đầu chỉ cần tạo node và cập nhật head, độ phức tạp O(1).
- **List Python:** Chèn đầu phải dịch chuyển các phần tử sang phải, độ phức tạp O(n).

**Kết luận:** Danh sách liên kết đơn phù hợp khi cần chèn, xóa node thường xuyên mà không phải dịch chuyển các phần tử khác.
