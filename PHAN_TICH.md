# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| add YC01 | [YC01] | không |
| add YC02 | [YC01, YC02] | không |
| add YC03 | [YC01, YC02, YC03] | không |
| add_urgent GAP1 (hiện là `append`) | [YC01, YC02, YC03, GAP1] | không |
| serve (`pop`) | [YC01, YC02, YC03] | GAP1 |
| serve | [YC01, YC02] | YC03 |
| serve | [YC01] | YC02 |
| add YC04 | [YC01, YC04] | không |
| serve | [YC01] | YC04 |
| serve | [] | YC01 |
| serve | [] | `IndexError: pop from an empty deque` |

ADT đang hoạt động: **ngăn xếp (Stack, vào sau ra trước)**, vì thêm bằng `append` và lấy bằng `pop` ở cùng một đầu (bên phải). Đặc tả cần một **hàng đợi (Queue)**: thêm một đầu, lấy đầu kia.

## 2. Vì sao GAP1 vẫn ra đầu tiên

`add_urgent` hiện chỉ gọi `append`, giống `add`, nên `GAP1` nằm ở **cuối** hàng (bên phải), và `serve` lấy bằng `pop` cũng ở bên phải. Vì thế `GAP1` ra đầu tiên chỉ do tình cờ nó là người vào sau cùng, không phải do được ưu tiên.

Nếu thêm một yêu cầu thường sau `GAP1` (ví dụ `YC09`), hàng là `[YC01, YC02, YC03, GAP1, YC09]` và `pop` lấy `YC09` trước: yêu cầu gấp lại phải chờ sau yêu cầu thường mới đến.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

- `add(code)`: giữ `append` (xếp cuối hàng, bên phải).
- `add_urgent(code)`: đổi sang `appendleft` (đưa lên đầu hàng, bên trái).
- `serve()`: đổi `pop()` thành `popleft()` (lấy người đứng đầu, bên trái).

Hai yêu cầu gấp `G1` rồi `G2`: `appendleft(G1)` cho `[G1, ...]`, rồi `appendleft(G2)` cho `[G2, G1, ...]`. Vậy `G2` được phục vụ trước, rồi đến `G1`. Điều này **đúng đặc tả** ("nhiều yêu cầu gấp thì cái đến sau đứng trước"), và đúng với test `["G2", "G1", "A", "B"]`.

## 4. Hàng rỗng

Sửa `serve` kiểm tra hàng rỗng trước: nếu `self.waiting` rỗng thì `return None`, không gọi `popleft`. Màn hình chỉ cần hiện "Không còn yêu cầu" khi nhận `None`, không sập vì `IndexError`.

**Không** nên ghi `None` vào danh sách gần nhất: `None` không phải một yêu cầu đã được phục vụ, và nếu ghi vào thì nó chiếm một trong 3 chỗ, đẩy một yêu cầu thật ra khỏi danh sách. Vì vậy phần `return None` phải đặt **trước** dòng `self.recent.appendleft(code)`. Test `test_hang_rong` kiểm tra điều này: sau khi phục vụ `A` rồi `serve()` thêm lần nữa trả `None`, `recent_list()` vẫn là `["A"]`.

## 5. recent với maxlen

`recent = deque(maxlen=3)` kèm `appendleft`: yêu cầu mới nhất luôn ở bên trái. Khi đã đủ 3 mã mà thêm tiếp, deque tự bỏ phần tử ở **đầu đối diện, tức bên phải, là mã được phục vụ cũ nhất**. Ví dụ trong kịch bản, sau `YC03` thì `GAP1` bị bỏ, sau `YC04` thì `YC01` bị bỏ, còn lại `[YC04, YC03, YC02]`.

Nếu đổi sang `append`: mã mới nhất nằm bên phải và mã cũ nhất bị bỏ ở bên trái (vẫn đúng), nhưng thứ tự lưu thành cũ → mới. Khi đó `recent_list` phải đảo lại để trả mới nhất trước: `list(reversed(self.recent))`.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: `serve()`, rồi `recent_list()` | `None`, `[]` | `None`, `[]` |
| Chỉ có yêu cầu gấp: `add_urgent("G1")`, `add_urgent("G2")`, `serve()` ba lần | `G2`, `G1`, `None` | `G2`, `G1`, `None` |
| Thêm `A, B, C, D, E`, phục vụ 5 lượt, rồi `recent_list()` | `["E", "D", "C"]` | `["E", "D", "C"]` |
| Xen kẽ: `add A`, `add B`, `serve`, `add C`, `serve`, `serve`, `serve`, rồi `recent_list()` | `A`, `B`, `C`, `None`; gần nhất `["C", "B", "A"]` | khớp |

## 7. Big-O của bốn thao tác sau khi sửa

| Thao tác | Big-O | Lý do |
|---|---|---|
| `add` | O(1) | `append` ở đầu phải của deque |
| `add_urgent` | O(1) | `appendleft` ở đầu trái của deque |
| `serve` | O(1) | `popleft` O(1), cộng một lần `appendleft` vào `recent` (tự bỏ phần tử cũ khi đầy, vẫn O(1)) |
| `recent_list` | O(1) | `recent` luôn chứa tối đa 3 phần tử, nên chuyển sang list là hằng số |

Cả bốn thao tác ở hai đầu của `deque` đều O(1); nếu dùng `list` với `pop(0)` thì `serve` là O(n).