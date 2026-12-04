# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem số dư và khoản chi lớn nhất** | Chọn menu `'1'` (`str`) | `Số dư: <tiền> (tính bằng <đệ quy \| vòng lặp>, <n> giao dịch)`. Nếu `len(txs) <= 500` và có khoản chi: `Khoản chi lớn nhất: <mã> <tiền>`. | **Bẫy 1 (lịch sử dài, ví dụ `100.000` hoặc `20.006` giao dịch):** tự động chuyển sang `net_loop`, in `(tính bằng vòng lặp, <n> giao dịch)`, không gọi `net_rec` và `largest_spend`, chạy dưới 2 giây, không `RecursionError`.<br>**Bẫy 3 (không có khoản chi hoặc bằng nhau):** `largest_spend` trả về `None` (in `Khoản chi lớn nhất: Không có`); nếu nhiều khoản chi lớn nhất bằng tiền nhau thì lấy khoản đứng trước. |
| **2. Nạp hoặc chi** | Chọn menu `'2'` (`str`); `kind_text` (`str`: `"NAP"`/`"CHI"`, không phân biệt hoa thường, bỏ khoảng trắng); `amount_text` (`str`: chuỗi số nguyên dương) | Tạo mã `"ZP" + số thứ tự 3 chữ số`, thêm `[mã, loại, số_tiền]` vào cuối `txs`, in `Đã ghi <mã>. Số dư: <tiền>`. Chi đúng bằng số dư hiện tại vẫn hợp lệ (số dư về `0đ`). | **Bẫy 4 (dữ liệu sai / vượt số dư — `txs` giữ nguyên):**<br>- Loại khác `NAP`/`CHI`: `Lỗi: Loại phải là NAP hoặc CHI`<br>- Số tiền `<= 0`, số thực, rỗng hoặc không phải số nguyên: `Lỗi: Số tiền phải là số nguyên dương`<br>- Chi lớn hơn số dư hiện tại: `Lỗi: Số dư không đủ: còn <tiền>` |
| **3. Nạp lịch sử dài (giả lập)** | Chọn menu `'3'` (`str`) | Gán `txs = make_txs() + make_big_txs(20000)` (`20.006` giao dịch), in `Đã nạp lịch sử 20006 giao dịch.` | Sau khi nạp, `len(txs) > 500` nên mọi thao tác tính số dư (`balance`) ở Chức năng 1 và Chức năng 2 đều dùng `net_loop`, tránh `RecursionError`. |
| **4. Đo đệ quy và vòng lặp** | Chọn menu `'4'` (`str`) | In bảng `n \| đệ quy (ms) \| vòng lặp (ms)` cho `n = 200, 400, 800` (đo bằng `timeit`) và dòng `Đệ quy với 5000 giao dịch: gặp RecursionError`. | `benchmark` chỉ chạy `net_rec` với các kích thước an toàn `(200, 400, 800)` dưới `sys.getrecursionlimit()`. `recursion_fails(5000)` bắt `RecursionError` và trả về `True` nên chương trình không bị dừng đột ngột. |
| **5. Thoát** | Chọn menu `'5'` (`str`) | In `Đã đăng xuất ví. Tạm biệt!` và kết thúc vòng lặp menu. | Không có lỗi; thoát chương trình an toàn. |
| **Chọn menu sai** | Chuỗi bất kỳ ngoài `'1'..'5'` (`str`, ví dụ `'abc'`, `''`) | Không có | **Bẫy 5:** in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại hiển thị menu. |

## 2. Luồng chương trình

```text
1. Khởi tạo txs = make_txs() (6 giao dịch mẫu, số dư 411.000đ).
2. Lặp vô hạn:
   a. Gọi show_menu() in 5 lựa chọn.
   b. Đọc choice = input("Chọn chức năng (1-5): ").strip().
   c. Nếu choice == "1":
      - Gọi total, method = balance(txs):
        * Nếu len(txs) <= 500: gọi net_rec(txs, 0), method = "đệ quy".
        * Ngược lại: gọi net_loop(txs), method = "vòng lặp".
      - In "Số dư: <money(total)> (tính bằng <method>, <len(txs)> giao dịch)".
      - Nếu len(txs) <= 500: gọi top_spend = largest_spend(txs, 0);
        nếu khác None thì in "Khoản chi lớn nhất: <mã> <money(tiền)>", ngược lại in "Khoản chi lớn nhất: Không có".
   d. Nếu choice == "2":
      - Đọc kind_text và amount_text.
      - Gọi add_tx(txs, kind_text, amount_text) trong khối try...except ValueError:
        * Hợp lệ: kiểm tra kind ("NAP"/"CHI"), kiểm tra amount nguyên dương, nếu "CHI" kiểm tra amount <= balance(txs)[0], sinh mã ZPxxx, thêm vào txs, in "Đã ghi <mã>. Số dư: <money(total)>".
        * Lỗi ValueError: giữ nguyên txs, in "Lỗi: <thông báo lỗi>".
   e. Nếu choice == "3":
      - Đặt txs = make_txs() + make_big_txs(20000).
      - In "Đã nạp lịch sử 20006 giao dịch."
   f. Nếu choice == "4":
      - Gọi benchmark((200, 400, 800)) và in bảng 3 dòng kết quả (ms).
      - Gọi recursion_fails(5000) và in kết quả có gặp RecursionError hay không.
   g. Nếu choice == "5":
      - In "Đã đăng xuất ví. Tạm biệt!" và break thoát vòng lặp.
   h. Trường hợp khác:
      - In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Call stack của net_rec

Hình call stack với 3 giao dịch (`txs = [tx0, tx1, tx2]`, `len(txs) = 3`):

```text
Giai đoạn đi xuống (lời gọi đệ quy đẩy thêm stack frame):
┌─────────────────────────────┐
│ net_rec(txs, i=0)           │  đợi net_rec(txs, 1), trả về delta0 + ...
├─────────────────────────────┤
│ net_rec(txs, i=1)           │  đợi net_rec(txs, 2), trả về delta1 + ...
├─────────────────────────────┤
│ net_rec(txs, i=2)           │  đợi net_rec(txs, 3), trả về delta2 + ...
├─────────────────────────────┤
│ net_rec(txs, i=3)           │  i == len(txs) -> trường hợp cơ sở, trả về 0
└─────────────────────────────┘

Giai đoạn quay lui (thu hồi dần từng stack frame):
net_rec(txs, 3) ──(0)──▶ net_rec(txs, 2) ──(delta2 + 0)──▶ net_rec(txs, 1) ──(delta1 + delta2)──▶ net_rec(txs, 0) ──▶ delta0 + delta1 + delta2
```

- Số khung cùng lúc với `n` giao dịch, bộ nhớ phụ:
  - Khi đi tới trường hợp cơ sở `i = n`, trên call stack có tối đa **`n + 1` khung hàm** (`i = 0, 1, ..., n`) tồn tại đồng thời.
  - Vì truyền chỉ số `i` mà **không cắt list** (`txs[i + 1:]`), mỗi khung chỉ lưu tham chiếu tới `txs`, biến nguyên `i`, `tx_kind`, `amount`, `delta` và địa chỉ trả về (kích thước `O(1)` mỗi khung), nên tổng **bộ nhớ phụ là `O(n)`**. (Nếu cắt list mỗi lần gọi thì bộ nhớ phụ và thời gian còn tăng lên `O(n^2)`).
- `sys.getrecursionlimit()` trên máy của bạn: **`1000`**.
- Vì sao 5.000 giao dịch gây `RecursionError`:
  - Để tính `net_rec` cho `5.000` giao dịch cần độ sâu gọi đệ quy là `5.001` khung hàm liên tiếp trên call stack (cộng thêm các khung hàm gọi trước đó như `main`, `recursion_fails`, v.v.).
  - Vì `5.001` vượt xa ngưỡng an toàn `sys.getrecursionlimit() = 1000` của Python, trình thông dịch chủ động ném ra ngoại lệ `RecursionError: maximum recursion depth exceeded` để ngăn tràn bộ nhớ ngăn xếp (stack overflow).

## 4. Đệ quy và vòng lặp

Phiên bản Python, máy đo: **Python 3.11.9**, Windows 10 (`Windows-10-10.0.19045-SP0`), đo trực tiếp qua Chức năng 4 (`main.py`, `timeit` với `number=20`):

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---|---|---|
| 200 | 0.035 | 0.009 |
| 400 | 0.077 | 0.018 |
| 800 | 0.160 | 0.034 |

*(Kết quả thử đệ quy với 5.000 giao dịch: gặp `RecursionError`.)*

| Tiêu chí | Đệ quy (`net_rec`) | Vòng lặp (`net_loop`) |
|---|---|---|
| Thời gian | `O(n)`, nhưng chậm hơn vòng lặp khoảng **4 đến 5 lần** (với `n = 800`: `0.160 ms` so với `0.034 ms`) do chi phí tạo/hủy `n + 1` stack frame và truyền tham số ở mỗi phần tử. | `O(n)` với hằng số nhỏ, nhanh hơn rõ rệt vì chỉ lặp tuần tự trong một stack frame duy nhất. |
| Bộ nhớ phụ | `O(n)` do phải giữ `n + 1` stack frame trên call stack cùng lúc. | `O(1)` vì chỉ dùng một biến tích lũy `total` và biến lặp `tx`. |
| Độ an toàn với lịch sử dài | Không an toàn: vượt quá `sys.getrecursionlimit()` (`1000`) sẽ gây `RecursionError` (ví dụ `5.000` hoặc `20.000` giao dịch). | An toàn: xử lý tốt lịch sử dài (`20.006` hay `100.000` giao dịch chỉ mất vài chục ms, không bao giờ gặp `RecursionError`). |

Vì sao không tăng giới hạn đệ quy (`sys.setrecursionlimit`):
1. **Nguy cơ tràn stack mức C (crash chương trình):** giới hạn đệ quy của Python là cơ chế bảo vệ ngăn xếp hệ điều hành; nếu đặt giới hạn quá cao (ví dụ vài chục nghìn hay hàng trăm nghìn cho lịch sử của cửa hàng), tiến trình Python có thể bị **Segmentation Fault / Stack Overflow** ở mức hệ điều hành và chết đột ngột mà không kịp bắt ngoại lệ.
2. **Không giải quyết gốc rễ về hiệu năng và bộ nhớ:** tăng giới hạn vẫn tiêu tốn `O(n)` bộ nhớ stack và chậm hơn vòng lặp nhiều lần; ngoài ra dữ liệu lịch sử thực tế tăng liên tục theo thời gian nên bất kỳ ngưỡng cố định nào rồi cũng có thể bị vượt qua. Dùng vòng lặp (`net_loop`) cho lịch sử dài mới xử lý triệt để cả bộ nhớ `O(1)`, tốc độ lẫn độ an toàn.
