# Phân tích và thiết kế: lịch suất chiếu Galaxy

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **Menu chính** | `choice` (`str`: `"1"` đến `"4"`) | Điều hướng sang chức năng tương ứng | Nhập ngoài `1..4` hoặc chữ: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |
| **1. Xem suất chiếu** | `sub_choice` (`str`: `"1"` theo giờ chiếu, `"2"` theo ghế trống) | Danh sách suất theo định dạng `<mã> \| <giờ> \| <tên phim> \| <số ghế trống hoặc Hết vé>`, dòng cuối `(xếp xong sau <k> lượt)`. Không thay đổi lịch gốc. | Nhập `sub_choice` khác `1`, `2`: `Lựa chọn không hợp lệ, vui lòng nhập 1 hoặc 2.`<br>Suất có 0 ghế trống in `Hết vé`.<br>Cùng giờ hoặc cùng số ghế thì mã nhỏ đứng trước (VD: `S1` trước `S5`). |
| **2. Thêm suất chiếu** | `code` (`str`), `film` (`str`), `time_text` (`str`, dạng `HH:MM`), `seats_text` (`str` chuyển sang `int`, `0..200`) | Chuẩn hóa mã viết hoa, thêm vào cuối `shows`, in `Đã thêm suất <mã>` | Mã trống hoặc trùng (không phân biệt hoa thường): `Lỗi: Mã suất trống hoặc đã có: <mã>`<br>Tên phim trống: `Lỗi: Tên phim không được để trống`<br>Giờ sai (`07:59`, `24:00`, `9:15`, `09:60`, `09-15`, chữ): `Lỗi: Giờ chiếu phải có dạng HH:MM từ 08:00 đến 23:59`<br>Số ghế không phải số nguyên `0..200`: `Lỗi: Số ghế phải là số nguyên từ 0 đến 200` |
| **3. Đặt vé** | `code` (`str`), `qty_text` (`str` chuyển sang `int`, `1..10`) | Trừ số ghế của suất tương ứng và in `Đặt vé thành công. Còn <còn lại> ghế` | Số vé ngoài `1..10` hoặc không phải số nguyên: `Lỗi: Số vé phải từ 1 đến 10`<br>Không tìm thấy mã suất: `Lỗi: Không có suất <mã>`<br>Số vé đặt lớn hơn số ghế còn lại (kể cả khi hết vé): `Lỗi: Suất <mã> chỉ còn <k> ghế` (không thay đổi số ghế) |
| **4. Thoát** | `choice = "4"` | In `Tạm biệt!` và kết thúc chương trình | Không có |

## 2. Luồng chương trình (cả menu phụ)

```text
1. Khởi tạo danh sách shows = make_shows()
2. Lặp vô hạn:
   2.1. In menu chính (1..4) và đọc lựa chọn choice
   2.2. Nếu choice == "1":
        - In menu phụ (1. Theo giờ chiếu, 2. Theo ghế trống) và đọc sub_choice
        - Nếu sub_choice == "1" -> mode = "gio"
        - Ngược lại nếu sub_choice == "2" -> mode = "ghe"
        - Ngược lại -> in thông báo lỗi menu phụ và quay lại bước 2
        - Gọi (ordered_shows, passes) = sort_shows(shows, mode)
        - Duyệt từng suất in thông tin (nếu ghế == 0 in "Hết vé")
        - In "(xếp xong sau <passes> lượt)"
   2.3. Nếu choice == "2":
        - Đọc mã suất, tên phim, giờ chiếu, số ghế trống
        - Gọi add_show(...) trong try/except ValueError:
          + Thành công: in "Đã thêm suất <mã>"
          + Lỗi: in "Lỗi: <thông báo>"
   2.4. Nếu choice == "3":
        - Đọc mã suất, số vé
        - Gọi book(...) trong try/except ValueError:
          + Thành công: in "Đặt vé thành công. Còn <còn lại> ghế"
          + Lỗi: in "Lỗi: <thông báo>"
   2.5. Nếu choice == "4":
        - In "Tạm biệt!" và thoát vòng lặp
   2.6. Ngược lại:
        - In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4."
```

## 3. Hàm so sánh cho hai cách xếp

Hàm `_comes_before(show_a, show_b, mode)` trả về `True` khi `show_a` cần đứng trước `show_b`:

- **Xếp theo giờ chiếu (`mode == "gio"`):**
  - So sánh tuple `(show_a[2], show_a[0]) < (show_b[2], show_b[0])`.
  - Vì giờ đã chuẩn hóa đúng 5 ký tự dạng `HH:MM` (có số `0` ở đầu khi giờ nhỏ hơn 10), so sánh chuỗi tương đương hoàn toàn với so sánh thời gian tăng dần.
  - Nếu hai suất cùng giờ chiếu, Python tự động so sánh tiếp phần tử thứ hai là mã suất (`show[0]`) tăng dần.

- **Xếp theo ghế trống (`mode == "ghe"`):**
  - So sánh tuple `(-show_a[3], show_a[0]) < (-show_b[3], show_b[0])`.
  - Đảo dấu số ghế (`-show[3]`) giúp chuyển yêu cầu **số ghế giảm dần** về phép so sánh `<` thông thường (nhiều ghế hơn có giá trị âm nhỏ hơn nên đứng trước).
  - Nếu cùng số ghế (ví dụ `S1` và `S5` cùng 42 ghế), phần tử thứ hai là mã suất tăng dần nên `S1` đứng trước `S5`.

## 4. Bubble sort có cờ: giải thuật, lưu đồ, chạy tay

### Giải thuật từng bước
1. Sao chép sâu từng phần tử của `shows` sang `result` để không sửa lịch gốc; đặt `n = len(result)`, `passes = 0`.
2. Cho `i` chạy từ `0` đến `n - 2`:
   - Đặt cờ `swapped = False`, tăng `passes += 1`.
   - Cho `j` chạy từ `0` đến `n - 2 - i`:
     - Nếu `_comes_before(result[j + 1], result[j], mode)` đúng (phần tử đứng sau cần đứng trước):
       - Hoán đổi `result[j]` và `result[j + 1]`.
       - Đặt `swapped = True`.
   - Nếu `swapped == False` -> dừng sớm vòng lặp (`break`).
3. Trả về `(result, passes)`.

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu sort_shows]) --> B["Tạo bản sao result, n = len(result), passes = 0, i = 0"]
    B --> C{"i < n - 1?"}
    C -- Không --> K(["Trả về (result, passes)"])
    C -- Có --> D["swapped = False; passes += 1; j = 0"]
    D --> E{"j < n - 1 - i?"}
    E -- Có --> F{"result[j+1] đứng trước result[j]?"}
    F -- Có --> G["Hoán đổi result[j], result[j+1]; swapped = True"]
    F -- Không --> H["j += 1"]
    G --> H
    H --> E
    E -- Không --> I{"swapped == False?"}
    I -- Có --> K
    I -- Không --> J["i += 1"]
    J --> C
```

### Chạy tay xếp theo giờ trên 5 suất mẫu

Dữ liệu ban đầu:
`[S1(19:30), S2(09:15), S3(14:00), S4(10:45), S5(21:50)]`

- **Lượt 1 (`i = 0`, duyệt `j = 0..3`, `swapped = False`):**
  - `j = 0`: so `S2(09:15)` với `S1(19:30)` -> đổi chỗ -> `[S2, S1, S3, S4, S5]`, `swapped = True`
  - `j = 1`: so `S3(14:00)` với `S1(19:30)` -> đổi chỗ -> `[S2, S3, S1, S4, S5]`, `swapped = True`
  - `j = 2`: so `S4(10:45)` với `S1(19:30)` -> đổi chỗ -> `[S2, S3, S4, S1, S5]`, `swapped = True`
  - `j = 3`: so `S5(21:50)` với `S1(19:30)` -> giữ nguyên
  - **Kết thúc lượt 1:** `[S2(09:15), S3(14:00), S4(10:45), S1(19:30), S5(21:50)]`, `swapped = True`, `passes = 1`.

- **Lượt 2 (`i = 1`, duyệt `j = 0..2`, `swapped = False`):**
  - `j = 0`: so `S3(14:00)` với `S2(09:15)` -> giữ nguyên
  - `j = 1`: so `S4(10:45)` với `S3(14:00)` -> đổi chỗ -> `[S2, S4, S3, S1, S5]`, `swapped = True`
  - `j = 2`: so `S1(19:30)` với `S3(14:00)` -> giữ nguyên
  - **Kết thúc lượt 2:** `[S2(09:15), S4(10:45), S3(14:00), S1(19:30), S5(21:50)]`, `swapped = True`, `passes = 2`.

- **Lượt 3 (`i = 2`, duyệt `j = 0..1`, `swapped = False`):**
  - `j = 0`: so `S4(10:45)` với `S2(09:15)` -> giữ nguyên
  - `j = 1`: so `S3(14:00)` với `S4(10:45)` -> giữ nguyên
  - **Kết thúc lượt 3:** `[S2(09:15), S4(10:45), S3(14:00), S1(19:30), S5(21:50)]`, `swapped = False`, `passes = 3` -> **dừng sớm**.

### Vì sao lượt cuối không đổi chỗ mà vẫn phải chạy?
Sau lượt 2, danh sách thực tế đã có đúng thứ tự, nhưng trong lượt 2 vẫn có một lần đổi chỗ (`S3` và `S4`) nên cờ `swapped = True`. Thuật toán chỉ kiểm tra từng cặp kề nhau, chưa có bằng chứng rằng mọi cặp còn lại phía trước đều đã đúng thứ tự. Do đó nó bắt buộc chạy thêm **lượt 3** để xác nhận không còn cặp nghịch thế nào (`swapped == False`) rồi mới dừng.
