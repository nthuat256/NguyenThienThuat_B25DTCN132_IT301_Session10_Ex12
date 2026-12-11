# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trường hợp đặc biệt |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit`: số nguyên dương (`int`) | Tạo lịch sử rỗng bằng `deque(maxlen=limit)`; không có giá trị trả về riêng | `0`, số âm, số thực như `2.5`, chuỗi `"3"` đều báo `ValueError("Giới hạn phải là số nguyên dương")`. Dùng `type(limit) is int` để không nhận cả `bool`. |
| `view(product)` | `product`: chuỗi mã sản phẩm | Chuẩn hóa bằng `strip().upper()`, đưa mã lên đầu; không có giá trị trả về riêng | Mã rỗng sau chuẩn hóa thì bỏ qua, danh sách không đổi. Mã đã có thì xóa vị trí cũ rồi đưa lên đầu, không tạo bản trùng. Khi đầy, mã cũ nhất tự bị loại. |
| `items()` | Không có | Trả về một `list` mới theo thứ tự mới nhất trước | Danh sách rỗng trả về `[]`; không làm thay đổi deque nội bộ. |
| `set_limit(limit)` | `limit`: số nguyên dương (`int`) | Tạo deque mới với giới hạn mới; không có giá trị trả về riêng | Nếu giảm giới hạn, giữ đúng các mã mới nhất. Nếu tăng, giữ nguyên các mã đang có. Giới hạn sai báo cùng `ValueError` và không làm thay đổi lịch sử. |
| `clear()` | Không có | Xóa toàn bộ lịch sử; không có giá trị trả về riêng | Sau khi xóa, lần xem tiếp theo bắt đầu danh sách mới, vẫn dùng giới hạn hiện tại. |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

Quy ước **đầu trái (left) là mới nhất**, đầu phải (right) là cũ nhất.

- Thêm sản phẩm mới bằng `appendleft(product)`.
- Khi deque đầy, `appendleft()` tự loại phần tử ở đầu phải. Đây chính là sản phẩm cũ nhất nên đúng yêu cầu.
- Nếu thêm bằng `append()` trong khi quy ước mới nhất ở trái thì phần tử bị loại sẽ không đúng phía mong muốn.

## 3. Các bước của view; chạy tay

1. Bỏ khoảng trắng ở hai đầu và chuyển mã thành chữ in hoa.
2. Nếu mã sau chuẩn hóa là chuỗi rỗng thì kết thúc, không thay đổi deque.
3. Nếu mã đã có, dùng `remove()` xóa lần xuất hiện cũ.
4. Dùng `appendleft()` đưa mã vừa xem lên đầu. Nếu đầy, deque tự bỏ mã cũ nhất ở bên phải.

Chạy tay ví dụ giới hạn 3:

| Lượt xem | Xử lý | Danh sách sau lượt |
|---|---|---|
| `SP01` | Thêm đầu | `['SP01']` |
| `sp02` | Chuẩn hóa thành `SP02`, thêm đầu | `['SP02', 'SP01']` |
| ` SP03 ` | Chuẩn hóa thành `SP03`, thêm đầu | `['SP03', 'SP02', 'SP01']` |
| `SP04` | Thêm đầu; `SP01` bị loại ở bên phải | `['SP04', 'SP03', 'SP02']` |
| `SP02` | Xóa `SP02` ở vị trí cũ, thêm lại ở đầu | `['SP02', 'SP04', 'SP03']` |

Như vậy sản phẩm xem lại không bị trùng và được chuyển lên đầu. Mã chỉ có khoảng trắng không làm thay đổi kết quả.

## 4. set_limit

Thuộc tính `maxlen` của deque không thể thay đổi sau khi tạo. Vì vậy `set_limit()` kiểm tra giới hạn trước, sau đó tạo deque mới:

```python
self._items = deque(list(self._items)[:limit], maxlen=limit)
```

Deque cũ đang có thứ tự mới nhất trước, nên lấy `[:limit]` sẽ giữ lại đúng các sản phẩm mới nhất. Khi giảm giới hạn 4 xuống 2, ví dụ `['D', 'C', 'B', 'A']` trở thành `['D', 'C']`. Khi tăng giới hạn, tất cả phần tử hiện có được giữ nguyên. Kiểm tra trước khi gán giúp giới hạn sai không làm thay đổi danh sách.

## 5. Bộ dữ liệu thử

Các kết quả mong đợi được tính theo quy tắc trước khi chạy. Kết quả chạy thật dưới đây thu được khi chạy chương trình và kiểm tra các thao tác tương ứng.

| Dữ liệu / thao tác | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Giới hạn 3; xem `A, B, C, D` | `['D', 'C', 'B']` | `['D', 'C', 'B']` |
| Giới hạn 3; xem `A, B, C, A` | `['A', 'C', 'B']`, không trùng A | `['A', 'C', 'B']` |
| Giới hạn 3; xem `sp01, " SP01 ", "   ", ""` | `['SP01']` | `['SP01']` |
| Giới hạn 1; xem `A, B` | `['B']` | `['B']` |
| Giới hạn 4; xem `A, B, C, D`, giảm còn 2 | `['D', 'C']` | `['D', 'C']` |
| Từ giới hạn 2 tăng lên 3; xem `E, F` | `['F', 'E', 'D']` | `['F', 'E', 'D']` |
| Tạo hoặc đổi giới hạn thành `0, -1, 2.5, "3"` | Báo `ValueError`; danh sách cũ giữ nguyên khi đổi sai | Đều báo `ValueError`; danh sách không bị thay đổi |
| Xóa lịch sử rồi xem `B` | Sau xóa là `[]`; xem B được `['B']` | Sau xóa là `[]`; xem B được `['B']` |
| 200.000 lượt xem, giới hạn 20, mã luân phiên 50 sản phẩm | Hai mã đầu là `['SP49', 'SP48']`, hoàn thành dưới 2 giây | `['SP49', 'SP48']`; test thời gian đạt |

Kịch bản `python xem_gan_day.py` in đúng:

```text
Xem 'SP01'    -> ['SP01']
Xem 'sp02'    -> ['SP02', 'SP01']
Xem ' SP03 '  -> ['SP03', 'SP02', 'SP01']
Xem 'SP04'    -> ['SP04', 'SP03', 'SP02']
Xem 'SP02'    -> ['SP02', 'SP04', 'SP03']
Xem '   '     -> ['SP02', 'SP04', 'SP03']
Giới hạn 2: ['SP02', 'SP04']
Giới hạn 5, xem SP09: ['SP09', 'SP02', 'SP04']
```

## 6. Độ phức tạp

Gọi `N` là giới hạn số sản phẩm:

| Phương thức | Độ phức tạp thời gian | Giải thích |
|---|---|---|
| `view(product)` | `O(N)` | Chuẩn hóa mã là O(1) theo độ dài mã; kiểm tra `product in deque` và `remove()` có thể duyệt tối đa N phần tử. `appendleft()` là O(1). |
| `items()` | `O(N)` | Sao chép tối đa N phần tử từ deque sang list. |
| `set_limit(limit)` | `O(N)` | Tạo deque mới và sao chép tối đa N phần tử hiện có. |

Deque giúp thêm/xóa ở hai đầu trong O(1), không phải dịch chuyển các phần tử như list. Tuy nhiên, để chống trùng vẫn cần tìm mã cũ, nên `view()` là O(N), không phải O(1). Với N mặc định 20, mỗi lượt chỉ cần kiểm tra tối đa 20 mã; 200.000 lượt tương ứng tối đa khoảng 4.000.000 phép so sánh. Đây là lượng công việc nhỏ và test 200.000 lượt xem hoàn thành trong giới hạn 2 giây.

Nếu dùng list và `insert(0, product)`, mỗi lần thêm phải dịch chuyển các phần tử hiện có, tốn O(N); `pop(0)` cũng phải dịch chuyển. Deque tránh chi phí dịch chuyển đó khi thêm hoặc xóa ở đầu. Vì danh sách luôn bị giới hạn nhỏ, cách duyệt deque để kiểm tra trùng vẫn đơn giản và đủ nhanh.
