# Phân tích lỗi: thống kê thời lượng danh sách phát

## 1. 8:48 là bao nhiêu giây? Thiếu số giây của bài nào? Vòng lặp bắt đầu từ node nào?

8 phút 48 giây = 8 × 60 + 48 = 528 giây.
Tổng đúng là 743 giây, nên bị thiếu 743 - 528 = 215 giây, chính là thời lượng bài `ZM001 - 215`.
Vòng lặp bắt đầu từ `playlist.head.next`, tức node thứ hai (`ZM002`), nên bỏ qua node đầu tiên.

## 2. Dòng khởi tạo current đã sửa; kết quả trên danh sách rỗng

```python
current = playlist.head
```

Khi danh sách rỗng, `current` là `None`, điều kiện vòng lặp `while current is not None` sai ngay từ đầu. Hàm trả về `0` và không còn phát sinh `AttributeError`.

## 3. Kiểu dữ liệu đang được so sánh trong longest_song; vì sao "95" > "248" là True

Hai giá trị có kiểu `str` vì phương thức `split()` trả về các chuỗi. Python so sánh chuỗi theo thứ tự từ điển, từ trái sang phải. Ký tự đầu tiên `9` lớn hơn ký tự `2`, nên `"95" > "248"` là `True`, dù 95 nhỏ hơn 248 về mặt số học.

## 4. Với "ZM001 - 95", "ZM002 - 1000" mã hiện tại chọn bài nào? Phép so sánh đúng

Mã cũ chọn `ZM001 - 95` vì `"1000" > "95"` là `False` khi so sánh chuỗi. Cần chuyển hai giá trị về số nguyên trước khi so sánh:

```python
if int(current.value.split(" - ")[1]) > int(best.value.split(" - ")[1]):
    best = current
```

Khi đó bài được chọn là `ZM002 - 1000`.

## 5. Hai bài cùng số giây: giữ bài nào, vì sao

Giữ bài đứng trước vì điều kiện cập nhật `best` sử dụng toán tử `>` chứ không phải `>=`. Khi hai thời lượng bằng nhau, điều kiện sai và `best` không thay đổi.

## 6. Kiểm tra cần thêm để danh sách rỗng trả về None

Thêm kiểm tra ở đầu hàm, trước khi truy cập `.next` hoặc `.value`:

```python
if playlist.head is None:
    return None
```

## 7. Vì sao format_duration(185) ra 3:5; cách sửa

`185 // 60 = 3` và `185 % 60 = 5`. Khi chuyển số 5 bằng `str(rest)`, kết quả là chuỗi `"5"` không có số 0 phía trước. Dùng f-string với định dạng `02d` để phần giây có ít nhất hai chữ số:

```python
return f"{minutes}:{rest:02d}"
```

Vì số giây dư nằm trong khoảng 0 đến 59, phần giây sẽ luôn có đúng hai chữ số. Kết quả là `3:05`.

## 8. Các hàm có làm đổi danh sách không? Big-O thời gian

Không. Hai hàm thống kê chỉ đọc `value`, duyệt qua `next` và cập nhật biến cục bộ, không sửa node, `head`, `tail` hay `size`. Hàm `format_duration` chỉ xử lý số giây đầu vào.

- `total_seconds`: thời gian O(n) vì duyệt tất cả n node một lần; bộ nhớ phụ O(1).
- `longest_song`: thời gian O(n) vì xét tất cả n node một lần; bộ nhớ phụ O(1).
- `format_duration`: O(1) thời gian và bộ nhớ phụ theo mô hình số nguyên có kích thước cố định.

Độ phức tạp theo n ở trên giả định độ dài chuỗi lưu trong mỗi node được giới hạn.
