---
theme: default
title: "CĐ 00 - Buổi 2: Khai Báo Hàm (def), Rẽ Nhánh (if/elif/else) & Đọc Lỗi"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 00 • BUỔI 0.2</div>

# HÀM (DEF), RẼ NHÁNH (IF / ELSE)

<div class="brutal-card">
  <a href="https://colab.research.google.com/github/phungvansyhb/Giao_an_tin_9_chuyen/blob/main/giao-an/tien-nen-tang/buoi-02-re-nhanh-if-else.ipynb">Link bài thực hành Collab</a>
</div>

---

# 1. WARM-UP

<div class="brutal-card">
  <p><strong>Thử thách 3 phút:</strong> Mỗi dòng dưới đây bị lỗi gì? Sửa sao cho đúng?</p>
</div>

<div class="brutal-trace mt-4">
  <div class="brutal-step">1. <code>ten = An</code> <span v-click>→ ❌ <code>NameError</code>! Thiếu ngoặc kép: <u><code>ten = "An"</code></u></span></div>
  <div class="brutal-step">2. <code>x = input(); print(x + 5)</code> <span v-click>→ ❌ <code>TypeError</code>! Thiếu <u><code>int(input())</code></u></span></div>
</div>

---

# 2. LEAD-IN: MÁY BÁN VÉ XEM PHIM TỰ ĐỘNG

<div class="brutal-card">
  <p><strong>Tình huống:</strong> Rạp phim cần tính sô tiền thu được sau buổi công chiếu biết giá mỗi vé là 50.000đ </p>
</div>

---

# 3.1. CÁCH KHAI BÁO HÀM (DEF)

<div class="brutal-card">
  <p>Hàm giống <strong>1 chiếc máy</strong>: nhận đầu vào (<u>tham số</u>), xử lý bên trong rồi trả kết quả ra ngoài bằng <u><code>return</code></u>.</p>
</div>

```python {1|2-3|5|all}
def tinh_tien_ve(so_ve):   # 1. def + tên_hàm(tham_số) + dấu :
    tong = so_ve * 50000   # 2. Thân hàm thụt lề 4 ô (1 Tab)
    return tong            # 3. Trả kết quả ra ngoài

tien = tinh_tien_ve(3)     # 4. Gọi hàm → tien = 150000
```

<div class="brutal-warn mt-3">
  Nhớ 3 điểm: Bắt đầu bằng <u><code>def</code></u>, cuối dòng có <u><code>:</code></u>, thân hàm thụt lề !
</div>

---

# 3.1. KHAI BÁO HÀM CÓ TYPE HINT (GỢI Ý KIỂU)

<div class="brutal-card">
  <p><strong>Type Hint</strong> ghi rõ <u>kiểu đầu vào</u> (<code>tham_so: kieu</code>) và <u>kiểu trả về</u> (<code>-&gt; kieu</code>) — rất hay gặp trong đề thi &amp; LeetCode!</p>
</div>

<div class="brutal-grid-2 mt-3">
  <div class="brutal-card">
    <h3>CƠ BẢN</h3>

```python
def tinh_tien_ve(so_ve):
    return so_ve * 50000

def chao(ten):
    return "Chao " + ten
```
  </div>
  <div class="brutal-card brutal-card-lime">
    <h3>CÓ TYPE HINT (RÕ RÀNG)</h3>

```python
def tinh_tien_ve(so_ve: int) -> int:
    return so_ve * 50000

def chao(ten: str) -> str:
    return "Chao " + ten
```
  </div>
</div>

---

# 3.1. KHAI BÁO HÀM CÓ TYPE HINT

<div class="brutal-grid-2 mt-3">
  <div class="brutal-card">
    <h3>CƠ BẢN</h3>

```python
def tinh_tien_ve(so_ve):
    return so_ve * 50000

def chao(ten):
    return "Chao " + ten
```
  </div>
  <div class="brutal-card brutal-card-lime">
    <h3>CÓ TYPE HINT (RÕ RÀNG)</h3>

```python
def tinh_tien_ve(so_ve: int=0) -> int:
    return so_ve * 50000

def chao(ten: str) -> str:
    return "Chao " + ten
```
  </div>
</div>
<div class="brutal-card">Trường hợp hàm không trả về kết quả thì dùng -> <code>None</code></div>

---

# 3.1. THỰC HÀNH:

Em hãy gõ lại hàm vào trong ide

---

# 3.2. PHÉP SO SÁNH & KẾT QUẢ TRUE / FALSE

| Ký hiệu | Ý nghĩa | Ví dụ | Kết quả |
|---|---|---|---|
| `==` | <u>So sánh BẰNG</u> (2 dấu `=`) | `5 == 5` | `True` |
| `!=` | So sánh KHÁC | `5 != 3` | `True` |
| `<` / `<=` | Nhỏ hơn / Nhỏ hơn hoặc bằng | `4 <= 4` | `True` |
| `>` / `>=` | Lớn hơn / Lớn hơn hoặc bằng | `2 > 5` | `False` |

<div class="brutal-card mt-3">
  Cạm bẫy #1: Dấu <code>=</code> là <u>GÁN</u> (<code>a = 5</code>). Dấu <code>==</code> mới là <u>SO SÁNH</u> (<code>if a == 5:</code>)!
</div>

---

# 3.3. CÚ PHÁP IF / ELIF / ELSE


<div class="brutal-grid-2 mt-3">
  <div class="brutal-card brutal-card-lime">
    <h3>✅ CÚ PHÁP ĐÚNG</h3>

```python
if diem >= 8.0:
    print("Gioi")
elif diem >= 6.5:
    print("Kha")
else:
    print("Can co gang")
```
  </div>
  <div class="brutal-card">
    <h3>❌ LỖI HAY GẶP</h3>

```python
if diem >= 8.0   # Thiếu dấu :
print("Gioi")    # Quên thụt lề!
if diem = 8.0:   # Dùng = thay ==
    print("8d")
```
  </div>
</div>

---

# 3.3. MINH HỌA: CHẠY TAY IF / ELIF / ELSE

<p>Cho <code>diem = 7.2</code>. Xem Python kiểm tra từng nhánh như thế nào:</p>

```python {1|3|4|5-6|all}
if diem >= 8.0:        # Nhánh 1
    ket_qua = "Gioi"
elif diem >= 6.5:      # Nhánh 2
    ket_qua = "Kha"
else:                  # Nhánh còn lại
    ket_qua = "TB"
```

<div class="brutal-trace mt-3">
  <div v-click class="brutal-step">Bước 1: Kiểm tra <code>7.2 &gt;= 8.0</code> → <code>False</code> (bỏ qua Nhánh 1)</div>
  <div v-click class="brutal-step">Bước 2: Kiểm tra <code>7.2 &gt;= 6.5</code> → <u><code>True</code></u> → Gán <code>ket_qua = "Kha"</code></div>
  <div v-click class="brutal-step">Bước 3: Đã khớp 1 nhánh → <u>BỎ QUA toàn bộ <code>else</code> phía dưới!</u></div>
</div>

---

# 3.4. TOÁN TỬ LOGIC: AND, OR, NOT

<div class="brutal-card">
  <ul>
    <li><code>and</code> (VÀ): <u>Cả hai điều kiện đều Đúng</u> → mới Đúng.</li>
    <li><code>or</code> (HOẶC): <u>Chỉ cần ÍT NHẤT 1 điều kiện Đúng</u> → là Đúng.</li>
    <li><code>not</code> (KHÔNG): Đảo ngược <code>True</code> ↔ <code>False</code>.</li>
  </ul>
</div>

```python
# Kiểm tra điểm hợp lệ từ 0 đến 10:
if diem >= 0 and diem <= 10:       # (hoặc 0 <= diem <= 10)
    print("Hop le")

# Kiểm tra cuối tuần (Thứ 7 hoặc Chủ nhật):
if thu == 7 or thu == 8:
    print("Duoc nghi!")
```

---

# 3.5. THỰC HÀNH 
<div class="brutal-card">
  <p><strong>Tình huống:</strong> Rạp phim cần tính sô tiền thu được sau buổi công chiếu biết giá mỗi vé như sau: </p>

 <ul>
    <li>Dưới <code>12</code> tuổi → vé trẻ em <strong>50.000đ</strong>.</li>
    <li>Từ <code>12</code> đến <code>60</code> tuổi → vé thường <strong>90.000đ</strong>.</li>
    <li>Trên <code>60</code> tuổi → vé cao tuổi <strong>60.000đ</strong>.</li>
  </ul>
  Hãy viết hàm nhận vào độ tuổi của khác và trả về số tiền vé tương ứng 
</div>

---

# 5. PRACTICE

<div class="brutal-card">
  <p><strong>Thử thách độc lập (30 phút trên Colab — bấm <code>assert</code> kiểm tra PASS):</strong></p>
  <ol>
    <li><strong>P1 — Chẵn hay Lẻ:</strong> Cho <code>n</code> → trả về <code>"CHAN"</code> hoặc <code>"LE"</code>.</li>
    <li><strong>P2 — Max 3 số:</strong> Cho <code>a, b, c</code> → trả về số lớn nhất (tự viết bằng <code>if</code>, không dùng <code>max()</code>).</li>
    <li><strong>P3 — Tiền điện bậc thang:</strong> 50 số đầu <code>1500</code>đ/số; từ số 51 trở đi <code>2000</code>đ/số.</li>
  </ol>
</div>

<div class="brutal-card mt-3">
  Cẩn thận bài P3: Nếu <code>k = 60</code> thì 50 số đầu vẫn tính <code>1500</code>đ, chỉ <u><code>10</code> số vượt mức</u> mới tính <code>2000</code>đ!
</div>

---

# 6. WRAP-UP

<div class="brutal-card ">
  <ul>
    <li><u>Ghi nhớ 1:</u> Cuối dòng <code>if / elif / else / def</code> bắt buộc có <u><code>:</code></u> và thụt lề <u>4 ô</u>.</li>
    <li><u>Ghi nhớ 2:</u> So sánh bằng dùng <u><code>==</code></u>; nối điều kiện dùng <code>and</code>, <code>or</code>, <code>not</code>.</li>
    <li><u>Ghi nhớ 3:</u> Khai báo hàm bằng <u><code>def ten_ham(tham_so):</code></u> và trả kết quả bằng <u><code>return</code></u>.</li>
    <li><u>Ghi nhớ 4:</u> Thấy chữ đỏ → đọc <u>dòng cuối cùng</u> của lỗi trước để biết tên lỗi!</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN (5 bài ngắn trong Phần E của Colab):</strong> Trị tuyệt đối, xếp loại học lực, kiểm tra tam giác, số ngày của tháng, tính tiền gửi xe.
</div>
