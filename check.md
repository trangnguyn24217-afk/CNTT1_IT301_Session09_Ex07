# Phân tích lỗi `tong_dai.py`

## 1. Chạy tay kịch bản với mã cũ

| Thao tác | `waiting` sau thao tác (trái → phải) | Trả về |
|---|---|---|
| `add("YC01")` | `[YC01]` | |
| `add("YC02")` | `[YC01, YC02]` | |
| `add("YC03")` | `[YC01, YC02, YC03]` | |
| `add_urgent("GAP1")` | `[YC01, YC02, YC03, GAP1]` | |
| `serve()` | `[YC01, YC02, YC03]` | GAP1 |
| `serve()` | `[YC01, YC02]` | YC03 |
| `serve()` | `[YC01]` | YC02 |
| `add("YC04")` | `[YC01, YC04]` | |
| `serve()` | `[YC01]` | YC04 |
| `serve()` | `[]` | YC01 |
| `serve()` | `[]` | `IndexError` |

Mã cũ dùng `append` và `pop` (cùng một đầu), nên hàng hoạt động như **Stack (LIFO)**, không phải Queue (FIFO).

## 2. Vì sao GAP1 vẫn được phục vụ đầu tiên?

Chỉ do tình cờ: GAP1 được thêm sau cùng, mà Stack lấy phần tử thêm sau cùng ra trước. Nếu thêm một yêu cầu thường YC05 ngay sau GAP1, hàng là `[YC01, YC02, YC03, GAP1, YC05]`, `pop()` trả **YC05** và GAP1 phải chờ.

## 3. Sửa `serve` và `add_urgent`

- `serve`: đổi `pop()` thành `popleft()` để lấy từ đầu hàng.
- `add_urgent`: đổi `append()` thành `appendleft()` để chèn vào đầu hàng.

Phải sửa cả hai. Nếu chỉ sửa `serve`, ba lượt đầu là `['YC01', 'YC02', 'YC03']` và GAP1 bị xếp cuối.

Với G1 rồi G2: hàng là `[G2, G1, ...]`, nên **G2 được phục vụ trước**. Đúng đặc tả ("cái đến sau đứng trước").

Lưu ý nghiệp vụ: theo quy tắc này, khi yêu cầu gấp đến liên tục thì yêu cầu gấp cũ phải chờ lâu hơn. Nhóm có thể xem lại đặc tả nếu đó không phải ý muốn.

## 4. Hàng rỗng

```python
if not self.waiting:
    return None
```

**Không** ghi `None` vào danh sách gần nhất: không có yêu cầu nào được phục vụ, và `None` sẽ đẩy mất một mã thật khỏi danh sách 3 phần tử. Vì vậy phải `return` trước dòng `appendleft`.

`serve()` chỉ trả `None`. Dòng chữ "Không còn yêu cầu" mà trưởng ca yêu cầu phải do phần màn hình hiển thị, ví dụ:

```python
code = desk.serve()
print("Không còn yêu cầu" if code is None else code)
```

Phần màn hình không nằm trong `tong_dai.py`, và kết quả mong đợi của kịch bản chạy thử vẫn in `None`, nên bản sửa này không thêm dòng chữ đó.

## 5. `deque(maxlen=3)`

- Với `appendleft`: khi đã đủ 3 mã, mã ở **bên phải** (được phục vụ lâu nhất) tự bị bỏ.
- Nếu đổi sang `append`: mã mới nằm bên phải, mã cũ nhất ở bên trái tự bị bỏ. Khi đó `recent_list` phải đảo thứ tự để mới nhất đứng trước:

```python
def recent_list(self):
    return list(reversed(self.recent))
```

## 6. Bốn bộ dữ liệu thử

| Trường hợp | Thao tác | Kết quả mong đợi |
|---|---|---|
| Hàng rỗng | `serve()`, rồi `recent_list()` | `None`; `[]` |
| Chỉ có yêu cầu gấp | `add_urgent` G1, G2; `serve` 3 lượt | `G2, G1, None`; gần nhất `['G1', 'G2']` |
| Phục vụ 5 lượt | `add` A1…A5; `serve` 5 lượt | `A1…A5`; gần nhất `['A5', 'A4', 'A3']` |
| Xen kẽ | `add` A, B; `serve`; `add_urgent` G; `add` C; `serve` 3 lượt | `A`, rồi `G, B, C`; gần nhất `['C', 'B', 'G']` |

## 7. Độ phức tạp sau khi sửa

| Thao tác | Big-O |
|---|---|
| `add` | O(1) |
| `add_urgent` | O(1) |
| `serve` | O(1) |
| `recent_list` | O(1), vì chép tối đa 3 phần tử |
