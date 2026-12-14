# Phân tích lỗi: lịch sử nghe nhạc bằng danh sách liên kết đôi

## 1. Sau bốn lệnh add_last của mã hiện tại, prev của node ZM004 đang là gì? prev của node ZM002 là gì?

- **`ZM004.prev` là `None`:** Vì phương thức `add_last` hiện tại chỉ gán `self.tail.next = node` mà không gán `node.prev = self.tail`, con trỏ `prev` của `ZM004` giữ nguyên giá trị mặc định `None`.
- **`ZM002.prev` cũng là `None`:** Tương tự, khi thêm `ZM002` nối vào sau `ZM001`, con trỏ `ZM002.prev` không được gán trỏ về `ZM001` nên vẫn là `None`.

## 2. Vì sao duyệt từ cũ đến mới vẫn đủ bốn bài, còn duyệt từ mới về cũ chỉ được một bài?

- `to_text()` duyệt từ `self.head` (`ZM001`) đi theo con trỏ `.next` (`ZM001 -> ZM002 -> ZM003 -> ZM004 -> None`), và các liên kết `.next` đã được nối đúng nên in đủ cả 4 bài.
- `to_text_backward()` bắt đầu từ `self.tail` (`ZM004`) và đi lùi theo con trỏ `.prev`. Vì `ZM004.prev` là `None`, vòng lặp dừng ngay sau khi in `ZM004`, chỉ hiển thị đúng 1 bài.

## 3. Trong add_last, cần thêm dòng lệnh nào, ở nhánh nào? Dòng đó phải đứng trước hay sau dòng self.tail = node? Vì sao?

- Trong nhánh `else:` (khi danh sách đã có ít nhất một node), cần thêm dòng:
  ```python
  node.prev = self.tail
  ```
- Dòng này **phải đứng trước** dòng `self.tail = node`, vì lúc đó `self.tail` vẫn đang trỏ tới node cuối cũ (`ZM003`), nên `node.prev = self.tail` mới nối `node` mới (`ZM004`) lùi về đúng node cuối cũ. Nếu đặt sau `self.tail = node`, cả `node.prev` và `self.tail` đều trỏ tới chính `node` mới.

## 4. Sửa xong add_last, chạy lại chương trình: dòng "Bài đứng trước bài cũ nhất" in ra gì? Vì sao nó không còn là None?

- Dòng `"Bài đứng trước bài cũ nhất"` sẽ in ra đối tượng node **`<__main__.Node object at 0x...>`** (chính là node `ZM001`).
- Nguyên nhân: `remove_first()` hiện tại chỉ gán `self.head = self.head.next` (tức `ZM002` trở thành `head` mới), nhưng không đặt `self.head.prev = None`, nên `ZM002.prev` vẫn trỏ ngược về `ZM001` (node cũ đã bị bỏ).

## 5. Trong remove_first, cần thêm lệnh gì để head mới không còn liên kết về node đã bỏ?

Sau khi cập nhật `self.head = self.head.next` và kiểm tra `self.head` không phải `None`, cần thêm dòng:

```python
self.head.prev = None
```

## 6. Với lịch sử chỉ có một bài, sau remove_first của mã hiện tại thì head và tail là gì? Cần sửa thế nào?

- Khi lịch sử chỉ có 1 bài (`head` và `tail` cùng trỏ tới node đó), sau `self.head = self.head.next` ở mã hiện tại:
  - `self.head` trở thành `None`.
  - `self.tail` **vẫn trỏ tới node duy nhất cũ** (không thành `None`).
- Cách sửa: sau khi dời `self.head = self.head.next`, nếu `self.head is None` thì gán `self.tail = None`:
  ```python
  if self.head is None:
      self.tail = None
  ```

## 7. Vì sao gọi remove_first trên lịch sử trống sẽ báo AttributeError? Cần kiểm tra gì và báo lỗi nào?

- Khi lịch sử trống, `self.head` là `None`. Dòng `code = self.head.value` truy cập thuộc tính `.value` trên `None` (`NoneType`), gây ra `AttributeError: 'NoneType' object has no attribute 'value'`.
- Ở đầu `remove_first`, cần kiểm tra `if self.head is None:` (hoặc `self.size == 0`) và nâng ngoại lệ **`IndexError("lịch sử nghe đang trống")`**.

## 8. Vì sao chương trình không hề báo lỗi mà kết quả vẫn sai? Loại lỗi này nên được phát hiện bằng cách nào?

- Chương trình không báo lỗi runtime vì các thao tác sai (như `ZM004.prev` là `None`, `ZM002.prev` vẫn trỏ tới `ZM001`, `tail` vẫn trỏ tới node cũ sau khi xóa hết) đều là thao tác gán/đọc thuộc tính hợp lệ về mặt cú pháp và kiểu dữ liệu của Python. Đây là **lỗi logic / sai bất biến cấu trúc dữ liệu (invariant bug)** trên danh sách liên kết đôi.
- Cách phát hiện hiệu quả: viết **unit test** (như `pytest`) kiểm tra cả duyệt xuôi lẫn duyệt ngược, kiểm tra con trỏ `head`, `tail`, `.prev`, `.next`, `size` sau từng thao tác thêm/xóa và ở các trường hợp biên (danh sách rỗng, danh sách 1 phần tử, xóa đầu/cuối).