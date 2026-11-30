# Chuyên Đề 0: Tiền Nền Tảng Python (4 Buổi Đệm Cho Học Sinh Mới / Mất Gốc)

> **Đối tượng áp dụng**: Học sinh lớp 9 ôn thi chuyên Tin nhưng qua bài test đầu vào ([`giao-an/test-dau-vao/de-test-dau-vao.md`](test-dau-vao/de-test-dau-vao.md)) chưa nắm vững kiểu dữ liệu, cú pháp câu lệnh cơ bản (`input`, `if/else`, `for/while`, `list`, `def`).
>
> **Nguyên tắc sư phạm xuyên suốt**:
> 1. **Tách cú pháp khỏi thuật toán**: 4 buổi này chỉ dùng bài toán Toán cấp 2 quen thuộc; **chưa dạy** `sys.stdin`, `map()`, `list comprehension`, hay Big-O.
> 2. **Mô hình PRIMM**: *Predict (Đoán) → Run (Chạy) → Investigate (Phân tích) → Modify (Sửa/Điền khuyết) → Make (Tự viết)*.
> 3. **Dạy lỗi sai chủ động**: Mọi cú pháp mới đều có cặp **Ví dụ ĐÚNG vs SAI (lỗi đỏ)** đặt cạnh nhau.
> 4. **Thực hành trực tiếp trên Google Colab**: Mỗi buổi có 1 notebook tương tác riêng tại thư mục [`giao-an/tien-nen-tang/`](tien-nen-tang/) kèm `assert` chấm tự động `PASS/FAIL`.

---

## Tổng Quan 4 Buổi Đệm

| Buổi | Chủ đề | Slidev | Notebook thực hành Colab | Mục tiêu đầu ra bắt buộc |
| :---: | :--- | :--- | :--- | :--- |
| **0.1** | Biến, Kiểu dữ liệu & Nhập/Xuất | [`cd00-b1-bien-kieu-du-lieu.md`](../slides/cd00-b1-bien-kieu-du-lieu.md) | [`buoi-01-bien-kieu-du-lieu.ipynb`](tien-nen-tang/buoi-01-bien-kieu-du-lieu.ipynb) | Phân biệt `int`, `float`, `str`, `bool`; dùng đúng `/`, `//`, `%`; không bị `TypeError` khi dùng `input()`. |
| **0.2** | Rẽ nhánh (`if/elif/else`) & Đọc lỗi | [`cd00-b2-re-nhanh-if-else.md`](../slides/cd00-b2-re-nhanh-if-else.md) | [`buoi-02-re-nhanh-if-else.ipynb`](tien-nen-tang/buoi-02-re-nhanh-if-else.ipynb) | Viết đúng `if/elif/else`, `==`, `and/or/not`, dấu `:` & thụt lề 4 ô; tự sửa `SyntaxError`, `IndentationError`. |
| **0.3** | Vòng lặp (`for`, `while`) & 3 Khuôn mẫu vàng | [`cd00-b3-vong-lap-for-while.md`](../slides/cd00-b3-vong-lap-for-while.md) | [`buoi-03-vong-lap-for-while.ipynb`](tien-nen-tang/buoi-03-vong-lap-for-while.ipynb) | Hiểu `range()`, `while`, `break/continue`; thuộc 3 khuôn mẫu: **Tính tổng**, **Đếm**, **Tìm max/min**. |
| **0.4** | Danh sách (`list`), Chuỗi (`str`) & Hàm (`def`) | [`cd00-b4-list-chuoi-ham.md`](../slides/cd00-b4-list-chuoi-ham.md) | [`buoi-04-list-chuoi-ham.ipynb`](tien-nen-tang/buoi-04-list-chuoi-ham.ipynb) | Tạo/duyệt `list`, dùng `len()`, `append()`, `split()`, viết `def ... return`; **giải lại được Bài 1 Test Đầu Vào**. |

---

## Buổi 0.1: Biến, Kiểu Dữ Liệu & Nhập/Xuất (120 phút)

### 1. Warm-up (00' – 05')
- Chào hỏi, tạo tâm lý thoải mái: *"Mọi lập trình viên giỏi đều từng gõ sai dòng `print` đầu tiên. Hôm nay mục tiêu duy nhất là ra lệnh cho máy tính hiểu và tính toán đúng."*
- Mở Google Colab của buổi học [`buoi-01-bien-kieu-du-lieu.ipynb`](tien-nen-tang/buoi-01-bien-kieu-du-lieu.ipynb), hướng dẫn HS lưu bản sao (*File → Save a copy in Drive*) và bấm chạy ô chào mừng.

### 2. Lead-in (05' – 15')
- **Tình huống**: Em đi mua `3` cốc trà sữa, mỗi cốc `25000` đồng. Nếu bấm máy tính cầm tay thì gõ `3 * 25000`. Nếu muốn máy tính nhớ giá tiền để ngày mai chỉ cần đổi số cốc là tự tính ra hóa đơn mới thì làm thế nào?
- Dẫn dắt sang khái niệm **Biến (cái hộp có dán nhãn)** và **Kiểu dữ liệu (loại đồ đựng bên trong hộp)**.

### 3. Presentation (15' – 40')
Chia thành 4 ý nhỏ (mỗi slide 1 ý, dạy 5 phút là cho HS chạy thử ngay trên Colab):

1. **Biến & Phép gán (`=`)**:
   - Dấu `=` trong Python là **gán (đặt vào hộp)**, không phải dấu bằng toán học.
   - Quy tắc đặt tên biến: chỉ dùng chữ, số, `_`; **không bắt đầu bằng số**, **không có dấu cách**, phân biệt HOA/thường (`tuoi` khác `Tuoi`).
   - Trace table mẫu: `x = 5` → `x = x + 2` (lấy giá trị cũ `5`, cộng `2` được `7`, ghi đè lại vào hộp `x`).
2. **4 Kiểu dữ liệu gốc (dạy qua hành vi)**:
   - `int` (số nguyên): `10`, `-5`, `0`.
   - `float` (số thực): `3.14`, `7.5` (dùng dấu chấm `.`, không dùng dấu phẩy `,`).
   - `str` (chuỗi ký tự): `"An"`, `"2026"` (luôn nằm trong dấu nháy `"..."` hoặc `'...'`).
   - `bool` (đúng/sai): `True`, `False` (viết hoa chữ đầu).
   - **Thí nghiệm so sánh**: `"5" + "3"` ra `"53"` (ghép chữ), còn `5 + 3` ra `8` (cộng số). Dùng `type(x)` để soi kiểu dữ liệu.
3. **Các phép toán số học quan trọng trong Tin học**:
   - `+`, `-`, `*`, `**` (lũy thừa: `2 ** 3 == 8`).
   - **Bộ ba phép chia dễ nhầm nhất**:
     - `/` chia thường (luôn trả về `float`): `7 / 2 == 3.5`, `6 / 2 == 3.0`.
     - `//` chia lấy phần nguyên: `7 // 2 == 3`.
     - `%` chia lấy phần dư: `7 % 2 == 1` (cực kỳ quan trọng: lấy chữ số hàng đơn vị `n % 10`, bỏ chữ số hàng đơn vị `n // 10`, kiểm tra chia hết).
4. **Nhập `input()` & Xuất `print()`**:
   - **Câu thần chú**: `input()` **LUÔN trả về kiểu `str`**!
   - Cặp **SAI vs ĐÚNG**:
     ```python
     # SAI: a là chuỗi "5", a + 1 gây TypeError!
     a = input("Nhập số: ")
     print(a + 1)

     # ĐÚNG: Ép kiểu sang int ngay khi nhập
     a = int(input("Nhập số: "))
     print(a + 1)
     ```
   - `print()` nhiều giá trị cách nhau bởi dấu phẩy hoặc dùng f-string: `print(f"Tổng = {a + b}")`.

### 4. Practise — 3 Nấc PRIMM (40' – 75')
Làm trực tiếp trên Colab [`buoi-01-bien-kieu-du-lieu.ipynb`](tien-nen-tang/buoi-01-bien-kieu-du-lieu.ipynb):
- **Nấc 1 (Predict & Run)**: Đoán kết quả của `"10" + "20"`, `17 // 5`, `17 % 5`, cập nhật biến `a = 4; b = a + 3; a = 10` rồi chạy kiểm chứng.
- **Nấc 2 (Fix & Fill-in-the-blank)**:
  - Sửa 3 đoạn code lỗi: thiếu dấu nháy (`NameError`), cộng chuỗi với số (`TypeError`), quên `int()` khi tính chu vi hình chữ nhật.
- **Nấc 3 (Dịch comment → code cùng GV)**:
  - Bài toán: Đổi tổng số giây `s` (VD: `3665` giây) sang `giờ, phút, giây` (`1 giờ, 1 phút, 5 giây`).
  - GV viết sẵn khung comment `# Bước 1: tính giờ = s // 3600`, `# Bước 2: số giây còn dư = s % 3600`, `# Bước 3: tính phút và giây`, HS gõ dòng Python tương ứng ngay bên dưới.

### 5. Production — Học sinh tự làm & GV chữa (75' – 110')
HS tự viết 3 hàm ngắn trong Colab (chưa bắt tự gõ `input()` phức tạp để `assert` chấm tự động được ngay; kèm 1 ô tự chạy `input()` thử):
1. **Bài P1 — Hình chữ nhật**: Cho chiều dài `d`, chiều rộng `r` (`int`), trả về tuple `(chu_vi, dien_tich)`.
2. **Bài P2 — Tách 3 chữ số**: Cho số nguyên dương `n` có đúng 3 chữ số (VD: `472`), trả về tổng 3 chữ số của nó (`4 + 7 + 2 = 13`) bằng `//` và `%`.
3. **Bài P3 — Chia kẹo**: Có `k` chiếc kẹo chia đều cho `m` bạn học sinh. Trả về `(moi_ban, con_du)` — số kẹo mỗi bạn nhận và số kẹo dư.

**Đáp án mẫu GV chữa bài**:
```python
def hinh_chu_nhat(d, r):
    chu_vi = (d + r) * 2
    dien_tich = d * r
    return (chu_vi, dien_tich)

def tong_3_chu_so(n):
    hang_tram = n // 100
    hang_chuc = (n // 10) % 10
    hang_don_vi = n % 10
    return hang_tram + hang_chuc + hang_don_vi

def chia_keo(k, m):
    moi_ban = k // m
    con_du = k % m
    return (moi_ban, con_du)
```

### 6. Wrap-up & BTVN (110' – 120')
- **Tờ phao 1 trang**: HS tự điền lại 4 kiểu dữ liệu, ý nghĩa `/`, `//`, `%`, và lệnh ép kiểu `int(input())`.
- **5 bài BTVN nhỏ** (có sẵn `assert` trong notebook):
  1. Đổi độ C sang độ F: `F = C * 9 / 5 + 32`.
  2. Tính số tiền còn lại sau khi mua `x` quyển vở giá `p` đồng từ số tiền `m`.
  3. Lấy chữ số hàng chục của một số nguyên dương `n >= 10`.
  4. Đảo ngược một số có đúng 2 chữ số (VD: `38` → `83`).
  5. Tính số xe buýt 45 chỗ tối thiểu cần thuê để chở đủ `n` học sinh (gợi ý công thức làm tròn lên `(n + 44) // 45`).

---

## Buổi 0.2: Câu Lệnh Rẽ Nhánh (`if / elif / else`) & Kỹ Năng Đọc Lỗi (120 phút)

### 1. Warm-up (00' – 05')
- Minigame **"Bắt 3 lỗi đỏ"** từ Buổi 0.1: đưa 3 dòng code bị lỗi `TypeError`, `NameError`, sai `//` với `/` → HS gọi tên lỗi và đọc cách sửa.

### 2. Lead-in (05' – 15')
- **Tình huống**: Máy bán vé xem phim tự động kiểm tra tuổi khách:
  - Dưới `12` tuổi: vé trẻ em `50k`.
  - Từ `12` đến `60` tuổi: vé thường `90k`.
  - Trên `60` tuổi: vé người cao tuổi `60k`.
- Hỏi HS: *"Nếu chương trình chỉ chạy thẳng từ trên xuống dưới như Buổi 0.1 thì có tính đúng giá vé được không?"* → Dẫn sang **cấu trúc rẽ nhánh**.

### 3. Presentation (15' – 40')
1. **Cách khai báo & gọi hàm (`def` và `return`)**:
   - Hình ảnh trực quan: Hàm giống **1 chiếc máy** — nhận nguyên liệu đầu vào (**tham số**), xử lý bên trong, rồi trả kết quả ra ngoài bằng **`return`**.
   - Cú pháp chuẩn (chỉ dùng phép tính Buổi 0.1, chưa cần `if/else`):
     ```python
     def tinh_tien_ve(so_ve):   # Từ khóa def + tên_hàm(tham_số) + dấu :
         tong = so_ve * 50000   # Thân hàm thụt lề 4 ô (1 Tab)
         return tong            # Trả kết quả về nơi gọi và dừng hàm ngay

     tien = tinh_tien_ve(3)     # Gọi hàm → tien = 150000
     ```
   - **Khai báo kèm Type Hint (gợi ý kiểu dữ liệu)** — giúp đọc đề & code rõ ràng (rất phổ biến trên LeetCode và bài thi):
     ```python
     def tinh_tien_ve(so_ve: int) -> int:   # so_ve kiểu int, hàm trả về kiểu int
         return so_ve * 50000

     def chao(ten: str) -> str:             # ten kiểu str, hàm trả về kiểu str
         return "Chao " + ten
     ```
     *(Các kiểu thường gặp: `int`, `float`, `str`, `bool`, `None`; nếu hàm không `return` giá trị thì viết `-> None`.)*
   - **Lưu ý quan trọng khi làm bài trên Colab**: Phân biệt nhanh `return` (trả giá trị để `assert` chấm đúng) với `print()` (chỉ in ra màn hình, hàm trả về `None`).
2. **Toán tử so sánh & Kết quả `bool` (`True`/`False`)**:
   - `==` (so sánh bằng), `!=` (khác), `<`, `<=`, `>`, `>=`.
   - **Bẫy số 1**: Nhầm `=` (gán) với `==` (so sánh) trong `if`!
3. **Cú pháp `if`, `if ... else`, `if ... elif ... else`**:
   - Hai ký hiệu **bắt buộc** của Python:
     1. Dấu hai chấm `:` ở cuối dòng `if`, `elif`, `else`.
     2. **Thụt lề đúng 4 dấu cách (1 phím Tab)** cho các lệnh nằm bên trong nhánh.
   - Trace table với bài xếp loại điểm (`>= 8.0` Giỏi, `>= 6.5` Khá, `>= 5.0` TB, còn lại Yếu): nhấn mạnh **khi 1 nhánh đúng, Python bỏ qua toàn bộ các nhánh `elif`/`else` phía sau**.
4. **Toán tử logic `and`, `or`, `not`**:
   - `and`: **cả hai** đều đúng mới đúng (VD: `a >= 0 and a <= 10`, Python còn hỗ trợ `0 <= a <= 10`).
   - `or`: **chỉ cần ít nhất một** điều kiện đúng (VD: `thang == 1 or thang == 3`).
   - `not`: đảo ngược Đúng ↔ Sai.
5. **Cẩm nang đọc 4 thông báo lỗi cơ bản (xóa sợ chữ đỏ)**:
   - `SyntaxError`: quên dấu `:`, thiếu ngoặc `)`, dùng `=` thay `==`.
   - `IndentationError`: quên thụt lề hoặc thụt lề không đều.
   - `TypeError`: so sánh hoặc cộng `str` với `int` (VD: `"5" > 3`).
   - `NameError`: gõ sai tên biến hoặc chưa gán giá trị trước khi dùng.

### 4. Practise — 3 Nấc PRIMM (40' – 75')
Làm trực tiếp trên Colab [`buoi-02-re-nhanh-if-else.ipynb`](tien-nen-tang/buoi-02-re-nhanh-if-else.ipynb):
- **Nấc 1 (Predict & Run)**: So sánh đoạn code dùng `if / if / if` độc lập vs `if / elif / else` với cùng input `diem = 9` → HS tự phát hiện tại sao dùng nhiều `if` độc lập lại in ra cả 3 dòng `"Giỏi"`, `"Khá"`, `"TB"`!
- **Nấc 2 (Fix & Fill-in-the-blank)**:
  - Sửa 3 đoạn code cố tình gài lỗi: quên `:`, dùng `=` thay `==`, thụt lề sai.
  - Điền điều kiện `___` cho bài kiểm tra số dương / âm / bằng 0.
- **Nấc 3 (Dịch comment → code cùng GV)**:
  - Bài toán: Kiểm tra năm nhuận (chia hết cho `400`, **hoặc** chia hết cho `4` **và** không chia hết cho `100`).

### 5. Production — Học sinh tự làm & GV chữa (75' – 110')
1. **Bài P1 — Kiểm tra chẵn lẻ**: Cho số nguyên `n`, trả về `"CHAN"` nếu chẵn, `"LE"` nếu lẻ.
2. **Bài P2 — Tìm số lớn nhất trong 3 số**: Cho `a, b, c`, trả về số lớn nhất (yêu cầu tự viết bằng `if/else`, chưa dùng `max()`).
3. **Bài P3 — Tính tiền điện bậc thang đơn giản**: Cho số kWh `k` (`int >= 0`):
   - `50` số đầu: `1500`đ/số.
   - Từ số `51` trở đi: `2000`đ/số.
   - Trả về tổng tiền điện. (Lưu ý bẫy hay gặp: HS nhân toàn bộ `k * 2000` thay vì tách `50 * 1500 + (k - 50) * 2000`!)

**Đáp án mẫu GV chữa bài**:
```python
def kiem_tra_chan_le(n):
    if n % 2 == 0:
        return "CHAN"
    else:
        return "LE"

def max_3_so(a, b, c):
    lon_nhat = a
    if b > lon_nhat:
        lon_nhat = b
    if c > lon_nhat:
        lon_nhat = c
    return lon_nhat

def tinh_tien_dien(k):
    if k <= 50:
        return k * 1500
    else:
        return 50 * 1500 + (k - 50) * 2000
```

### 6. Wrap-up & BTVN (110' – 120')
- **Tờ phao 1 trang**: Khung `if / elif / else`, bảng 6 phép so sánh, `and / or / not`, khung khai báo hàm `def ten_ham(tham_so): ... return ...`, và 4 tên lỗi hay gặp.
- **5 bài BTVN nhỏ**:
  1. Trả về giá trị tuyệt đối của `x` (không dùng `abs()`).
  2. Xếp loại học lực từ điểm trung bình `dtb` (`>= 8.0` → `"Gioi"`, `>= 6.5` → `"Kha"`, `>= 5.0` → `"TB"`, còn lại `"Yeu"`).
  3. Kiểm tra 3 cạnh `a, b, c` dương có tạo thành một tam giác hợp lệ không (`a + b > c and a + c > b and b + c > a`).
  4. Cho `thang` (`1..12`) và `nam`, trả về số ngày của tháng đó (có xét năm nhuận cho tháng 2).
  5. Tính giá vé gửi xe: `2` giờ đầu trọn gói `5000`đ, mỗi giờ tiếp theo tính thêm `3000`đ.

---

## Buổi 0.3: Vòng Lặp (`for`, `while`) & 3 Khuôn Mẫu Vàng (120 phút)

### 1. Warm-up (00' – 05')
- Đố nhanh: Đưa 2 đoạn `if/elif` kiểm tra điều kiện phức hợp từ Buổi 0.2, HS đoán `True`/`False`.

### 2. Lead-in (05' – 15')
- **Tình huống**: Nếu cần in lời chúc `"Cố lên!"` `5` lần thì copy-paste `5` dòng `print` được. Nhưng nếu đề bài yêu cầu tính tổng `1 + 2 + 3 + ... + 1000` hoặc đếm bao nhiêu số chẵn từ `1` đến `n` thì không thể copy-paste!
- Dẫn sang **Vòng lặp** — sức mạnh thực sự của máy tính.

### 3. Presentation (15' – 40')
1. **Vòng lặp `for` với `range()`**:
   - **Quy tắc quan trọng nhất của `range`**: **Chạy tới `stop - 1` (KHÔNG lấy điểm dừng `stop`)**!
     - `range(5)` → `0, 1, 2, 3, 4` (đúng `5` số).
     - `range(1, 6)` → `1, 2, 3, 4, 5` (muốn lấy đến `n` phải viết `range(1, n + 1)`!).
     - `range(2, 11, 2)` → `2, 4, 6, 8, 10` (bước nhảy `+2`).
     - `range(5, 0, -1)` → `5, 4, 3, 2, 1` (đếm ngược).
2. **3 Khuôn mẫu vàng (Patterns) phải thuộc lòng**:
   - **Khuôn mẫu 1 — Tích lũy (Tổng / Tích)**:
     ```python
     tong = 0                      # Khởi tạo 0 (nếu tính tích thì = 1!)
     for i in range(1, n + 1):
         tong = tong + i           # (hoặc tong += i)
     ```
   - **Khuôn mẫu 2 — Đếm thỏa điều kiện**:
     ```python
     dem = 0
     for i in range(1, n + 1):
         if i % 3 == 0:
             dem = dem + 1
     ```
   - **Khuôn mẫu 3 — Tìm lớn nhất / nhỏ nhất**: luôn khởi tạo bằng phần tử đầu tiên (hoặc giá trị hợp lệ đầu tiên), rồi cập nhật khi gặp phần tử tốt hơn.
3. **Bảng chạy tay (Trace table) từng vòng lặp**:
   - Minh họa chi tiết `tong = 0` qua `i = 1, 2, 3, 4` để HS thấy rõ `tong` đổi từng bước (`0 → 1 → 3 → 6 → 10`).
4. **Vòng lặp `while`, `break` & `continue`**:
   - Dùng `while` khi **không biết trước số lần lặp** (kinh điển nhất: **tách từng chữ số của một số nguyên dương `n` bất kỳ** bằng `while n > 0:`).
   - **Bẫy chết người**: Vòng lặp vô tận (quên thay đổi biến điều kiện bên trong `while`).
   - `break`: thoát ngay khỏi vòng lặp; `continue`: bỏ qua lượt hiện tại để sang lượt kế tiếp.

### 4. Practise — 3 Nấc PRIMM (40' – 75')
Làm trực tiếp trên Colab [`buoi-03-vong-lap-for-while.ipynb`](tien-nen-tang/buoi-03-vong-lap-for-while.ipynb):
- **Nấc 1 (Predict & Run)**: Liệt kê các số mà `range(4)`, `range(1, 5)`, `range(10, 0, -3)` sinh ra; theo dõi trace table của vòng `while n > 0` với `n = 257`.
- **Nấc 2 (Fix & Fill-in-the-blank)**:
  - Sửa 3 bug kinh điển: viết `range(1, n)` bị thiếu `n` (off-by-one), đặt `tong = 0` **bên trong** vòng `for` (bị reset mỗi vòng!), đặt `tich = 0` khi tính giai thừa `n!` (kết quả luôn ra `0`!).
- **Nấc 3 (Dịch comment → code cùng GV)**:
  - Bài toán: Tính tổng các chữ số của số nguyên dương `n` bất kỳ (VD: `n = 9052` → `9 + 0 + 5 + 2 = 16`) bằng `while n > 0`.

### 5. Production — Học sinh tự làm & GV chữa (75' – 110')
1. **Bài P1 — Tổng các số chẵn**: Cho `n >= 1`, trả về tổng tất cả các số chẵn từ `1` đến `n`.
2. **Bài P2 — Đếm ước số**: Cho số nguyên dương `n`, đếm xem `n` có bao nhiêu ước nguyên dương (VD: `n = 6` có `4` ước: `1, 2, 3, 6`). *(Đây là bước đệm hoàn hảo cho Bài 2 "Số tam ước" trong đề test đầu vào!)*
3. **Bài P3 — Chữ số lớn nhất**: Cho số nguyên dương `n`, tìm chữ số lớn nhất xuất hiện trong `n` (VD: `n = 3942` → `9`) bằng vòng `while`.

**Đáp án mẫu GV chữa bài**:
```python
def tong_so_chan(n):
    tong = 0
    for i in range(1, n + 1):
        if i % 2 == 0:
            tong += i
    return tong

def dem_uoc(n):
    dem = 0
    for i in range(1, n + 1):
        if n % i == 0:
            dem += 1
    return dem

def chu_so_lon_nhat(n):
    lon_nhat = 0
    while n > 0:
        chu_so = n % 10
        if chu_so > lon_nhat:
            lon_nhat = chu_so
        n = n // 10
    return lon_nhat
```

### 6. Wrap-up & BTVN (110' – 120')
- **Tờ phao 1 trang**: `range(start, stop, step)`, 3 khuôn mẫu (Tổng/Tích, Đếm, Max/Min), khuôn mẫu tách chữ số `while n > 0`.
- **5 bài BTVN nhỏ**:
  1. Tính giai thừa `n! = 1 * 2 * ... * n` (với `0! = 1`).
  2. Đếm có bao nhiêu số trong đoạn `[a, b]` chia hết cho `3` hoặc chia hết cho `5`.
  3. Kiểm tra `n` (`n >= 1`) có phải là số nguyên tố không bằng cách đếm số ước (trả về `True`/`False`).
  4. Đếm số lượng chữ số của số nguyên dương `n` (VD: `n = 1024` → `4`).
  5. Đảo ngược một số nguyên dương `n` bất kỳ (VD: `1234` → `4321`, `1200` → `21`).

---

## Buổi 0.4: Danh Sách (`list`), Chuỗi (`str`) & Hàm (`def`) (120 phút)

### 1. Warm-up (00' – 05')
- Đố nhanh 3 câu về `range()` và 3 lỗi vòng lặp phổ biến (đặt `tong = 0` trong `for`, quên `n = n // 10` trong `while`).

### 2. Lead-in (05' – 15')
- **Tình huống**: Muốn lưu điểm kiểm tra của `3` bạn thì dùng `d1, d2, d3`. Nhưng cả lớp có `40` bạn (hoặc đề thi cho `1000` số) thì không thể đặt `d1 ... d1000`!
- Giới thiệu **`list` (dãy tủ có đánh số ngăn từ `0`)** và **`def` (đóng gói công cụ để dùng lại nhiều lần)**.

### 3. Presentation (15' – 40')
1. **Danh sách (`list`) & Chỉ số (Index bắt đầu từ `0`)**:
   - Tạo list: `a = [10, 25, 8, 40]`.
   - **Chỉ số bắt đầu từ `0`**: phần tử đầu là `a[0]`, phần tử cuối là `a[len(a) - 1]` (hoặc `a[-1]`).
   - **Bẫy số 1**: `IndexError` khi truy cập `a[len(a)]` (vượt ngoài biên!).
   - **Thao tác Thêm – Sửa – Xóa trên `list`** (bắt đầu từ `a = [10, 25, 8]`):
     - **Thêm**: `a.append(40)` (thêm cuối → `[10, 25, 8, 40]`), `a.insert(1, 99)` (chèn vào chỉ số `1` → `[10, 99, 25, 8, 40]`).
     - **Sửa**: `a[0] = 5` (gán lại trực tiếp theo chỉ số → `[5, 99, 25, 8, 40]`).
     - **Xóa**: `a.pop(1)` (xóa theo chỉ số, `a.pop()` xóa cuối → `[5, 25, 8, 40]`), `a.remove(25)` (xóa theo giá trị đầu tiên gặp → `[5, 8, 40]`), `del a[0]` (xóa tại chỉ số `0`). Lưu ý `remove(x)` báo `ValueError` nếu `x` không tồn tại.
2. **2 Cách duyệt `list` (và khi nào dùng cách nào)**:
   - **Cách 1 — Duyệt theo giá trị** (gọn nhất khi chỉ cần đọc số):
     ```python
     for x in a:
         print(x)
     ```
   - **Cách 2 — Duyệt theo chỉ số** (dùng khi cần biết vị trí `i` hoặc sửa trực tiếp `a[i]`):
     ```python
     for i in range(len(a)):
         print(i, a[i])
     ```
   - Cách đọc 1 dòng nhiều số từ bàn phím (viết tường minh, chưa cần `map`):
     ```python
     chuoi_so = input().split()   # VD: "10 20 30" -> ["10", "20", "30"]
     a = []
     for s in chuoi_so:
         a.append(int(s))         # Đổi từng phần tử sang int -> [10, 20, 30]
     ```
3. **Chuỗi (`str`) cơ bản**:
   - Chuỗi gần giống list các ký tự: có `len(s)`, `s[0]`, `s[-1]`, duyệt `for ch in s:`.
   - Điểm khác: chuỗi **không sửa từng chữ cái tại chỗ** được (`s[0] = 'A'` báo `TypeError`); muốn tạo chuỗi mới thì ghép hoặc dùng `.lower()`, `.upper()`, `.split()`.
4. **Hàm (`def`) & `return` vs `print`**:
   - Cấu trúc:
     ```python
     def ten_ham(tham_so_1, tham_so_2):
         # xử lý
         return ket_qua
     ```
   - **Bẫy số 2 (rất nhiều HS nhầm khi làm bài Colab)**:
     - `print(kq)` chỉ **in ra màn hình cho người xem**, hàm sẽ trả về `None` → ô `assert` báo sai!
     - `return kq` **trả kết quả về cho chương trình** để tính tiếp hoặc để `assert` kiểm tra, đồng thời kết thúc hàm ngay lập tức.

### 4. Practise — 3 Nấc PRIMM (40' – 75')
Làm trực tiếp trên Colab [`buoi-04-list-chuoi-ham.ipynb`](tien-nen-tang/buoi-04-list-chuoi-ham.ipynb):
- **Nấc 1 (Predict & Run)**: Đoán `a[0]`, `a[-1]`, `len(a)` trên `a = [5, 12, 7, 20]`; phân biệt hàm dùng `print` vs hàm dùng `return`.
- **Nấc 2 (Fix & Fill-in-the-blank)**:
  - Sửa lỗi `IndexError` (`range(len(a) + 1)`), lỗi `print` thay `return`, và lỗi khởi tạo `max_val = 0` khi mảng chứa toàn số âm `[-5, -2, -9]`!
- **Nấc 3 (Dịch comment → code cùng GV)**:
  - Bài toán: Cho list `a`, tạo và trả về list mới chỉ gồm các số dương trong `a` (dùng `res = []` và `res.append(x)`).

### 5. Production — Cột Mốc "Vượt Qua Test Đầu Vào" (75' – 110')
1. **Bài P1 — Thống kê mảng cơ bản**: Cho list số nguyên `a` (không rỗng), trả về `(tong_am, dem_chan)` — tổng các số âm và số lượng số chẵn trong `a`.
2. **Bài P2 — Đếm chữ cái trong chuỗi**: Cho chuỗi `s`, đếm có bao nhiêu chữ cái `'a'` hoặc `'A'` trong `s`.
3. **Bài P3 — CHINH PHỤC LẠI BÀI 1 ĐỀ TEST ĐẦU VÀO**:
   - Đề giống hệt Bài 1 trong [`de-test-dau-vao.md`](test-dau-vao/de-test-dau-vao.md): cho `scores`, trả về `(count_pass, max_score, second_max)`.
   - Gợi ý 2 vòng duyệt cực dễ hiểu (đúng kiến thức vừa học):
     - Vòng 1: Đếm `count_pass` (`>= 50`) và tìm `max_score = scores[0]`.
     - Vòng 2: Tìm `second_max` — số lớn nhất nhưng **nhỏ hơn hẳn `max_score`** (khởi tạo `second_max = -1`).
   - Khi HS tự chạy thấy `✅ PASS` đúng bài từng bỏ trống lúc đầu vào → **cú hích tâm lý cực lớn** trước khi bước sang Chuyên đề 1!

**Đáp án mẫu GV chữa bài**:
```python
def thong_ke_mang(a):
    tong_am = 0
    dem_chan = 0
    for x in a:
        if x < 0:
            tong_am += x
        if x % 2 == 0:
            dem_chan += 1
    return (tong_am, dem_chan)

def dem_chu_a(s):
    dem = 0
    for ch in s:
        if ch == "a" or ch == "A":
            dem += 1
    return dem

def bai1_test_dau_vao(scores):
    count_pass = 0
    max_score = scores[0]
    for x in scores:
        if x >= 50:
            count_pass += 1
        if x > max_score:
            max_score = x

    second_max = -1
    for x in scores:
        if x < max_score and x > second_max:
            second_max = x

    return (count_pass, max_score, second_max)
```

### 6. Wrap-up & BTVN (110' – 120')
- **Tờ phao tổng kết 4 buổi**: Biến/Kiểu → `if/elif/else` → `for/while` (3 khuôn mẫu) → `list`/`str`/`def`.
- **5 bài BTVN nhỏ**:
  1. Tìm giá trị nhỏ nhất của list `a` (kể cả khi `a` có toàn số âm, không dùng `min()`).
  2. Tìm vị trí (chỉ số đầu tiên) của số `x` trong list `a`; không thấy trả về `-1`.
  3. Lọc ra list các số lớn hơn trung bình cộng của mảng `a`.
  4. Kiểm tra chuỗi `s` có phải chuỗi đối xứng (palindrome) không bằng vòng `for` (VD: `"radar"` → `True`).
  5. Viết hàm `dem_so_nguyen_to(a)` gọi lại hàm `la_nguyen_to(x)` để đếm có bao nhiêu số nguyên tố trong list `a`.

---

## Điều Kiện Chuyển Tiếp Sang Chuyên Đề 1

Học sinh sẵn sàng bước sang [`01-nen-tang-python-va-do-phuc-tap.md`](01-nen-tang-python-va-do-phuc-tap.md) khi đạt **4/4 tiêu chí**:
- [ ] Tự viết được chương trình nhập/xuất cơ bản không còn lỗi `TypeError` với `input()`.
- [ ] Tự viết được `if/elif/else` và `for`/`while` không quên dấu `:` hay sai thụt lề; biết tự đọc thông báo lỗi khi gõ nhầm.
- [ ] Thành thạo 3 khuôn mẫu: tính tổng, đếm điều kiện, tìm max/min trên `list`.
- [ ] Tự giải đúng **Bài 1 Test Đầu Vào** (`count_pass, max_score, second_max`) với hàm `def` và `return`.
