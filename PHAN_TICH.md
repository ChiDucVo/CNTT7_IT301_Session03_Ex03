# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| `reverse_code("ABC")` | `"A" + reverse_code("BC")` | `"A" + "BC" = "ABC"` |
| `reverse_code("BC")` | `"B" + reverse_code("C")` | `"B" + "C" = "BC"` |
| `reverse_code("C")` | `"C" + reverse_code("")` | `"C" + "" = "C"` |
| `reverse_code("")` | Trường hợp cơ sở | `""` |

- **Vì sao kết quả không đổi**: Khi quay lên, ký tự đầu `code[0]` lại được ghép **vào trước** phần còn lại `reverse_code(code[1:])`, nên thứ tự ký tự không bị đảo.
- **Cách sửa phần ghép**: Đưa `code[0]` ra **sau** phần đệ quy của đuôi: `return reverse_code(code[1:]) + code[0]`.

## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi | Ghi chú |
|---|---|---|
| 1 | `"7887"` | `len = 4 != 1`; `'7' == '7'`, gọi tiếp `is_symmetric("88")` |
| 2 | `"88"` | `len = 2 != 1`; `'8' == '8'`, gọi tiếp `is_symmetric("")` |
| 3 | `""` | `len = 0 != 1`, không vào cơ sở; truy cập `code[0] != code[-1]` gây **`IndexError: string index out of range`** |

Lời gọi thứ 3 (`is_symmetric("")`) gây lỗi `IndexError` vì chuỗi độ dài chẵn sau khi cắt hai đầu mỗi bước `2` ký tự sẽ giảm về chuỗi rỗng `""` (độ dài `0`), nhưng điều kiện cơ sở cũ chỉ kiểm tra `len(code) == 1`.

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

- `"121"` có độ dài lẻ (`3`), mỗi lần cắt hai đầu độ dài giảm `2`, nên chắc chắn chạm chuỗi độ dài `1` (`"2"`) trước khi trở thành rỗng, đúng với điều kiện `len(code) == 1` trong mã cũ.
- Thử thêm một mã độ dài lẻ không đối xứng: `"12345"` → `'1' != '5'` trả về `False` (hoặc `"12351"` → cắt hai đầu còn `"235"` → `'2' != '5'` → `False`).

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

Sửa điều kiện cơ sở thành `if len(code) <= 1: return True` để bao phủ cả chuỗi rỗng (`len == 0`) và chuỗi 1 ký tự (`len == 1`).

- `""`: `len("") == 0 <= 1` → trả về `True`.
- `"11"`: `'1' == '1'` → gọi `is_symmetric("")` → `len("") == 0 <= 1` → trả về `True`.
- `"12"`: `'1' != '2'` → trả về `False`.

## 5. Ba câu hỏi kiểm tra sau khi sửa

1. **Trường hợp cơ sở đã đúng và đầy đủ chưa?** Đúng và đủ: `reverse_code` dừng khi `code == ""` trả về `""`; `is_symmetric` dừng khi `len(code) <= 1` trả về `True`, hoặc khi `code[0] != code[-1]` trả về `False`.
2. **Mỗi bước đệ quy có làm bài toán nhỏ đi về phía cơ sở không?** Có: `reverse_code` truyền `code[1:]` (độ dài giảm `1` mỗi bước về `0`); `is_symmetric` truyền `code[1:-1]` (độ dài giảm `2` mỗi bước về `0` hoặc `1`).
3. **Phần ghép kết quả có đúng không?** Đúng: `reverse_code(code[1:]) + code[0]` đảo toàn bộ phần đuôi rồi đặt ký tự đầu ra cuối; `is_symmetric` kiểm tra hai ký tự ngoài cùng khớp nhau và phần ở giữa đối xứng.

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

- `reverse_code`: thực hiện **`k + 1`** lời gọi (gồm lời gọi ban đầu độ dài `k` đến lời gọi cơ sở `""` độ dài `0`).
- `is_symmetric`: trong trường hợp xấu nhất (chuỗi đối xứng), thực hiện **`⌊k / 2⌋ + 1`** lời gọi (mỗi bước giảm `2` ký tự).
- Với mã dài **5.000 ký tự**: `reverse_code` cần `5.001` tầng đệ quy và `is_symmetric` cần `2.501` tầng. Cả hai đều vượt quá giới hạn ngăn xếp gọi đệ quy mặc định của Python (~`1.000` tầng), nên sẽ ném ngoại lệ **`RecursionError: maximum recursion depth exceeded`**.

## 7. Bốn bộ dữ liệu thử cho is_symmetric

| Trường hợp | Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Đối xứng độ dài lẻ | `"12321"` | `True` | `True` |
| Đối xứng độ dài chẵn | `"7887"` | `True` | `True` |
| Không đối xứng chỉ khác ở giữa | `"123421"` | `False` | `False` |
| Mã rỗng | `""` | `True` | `True` |
