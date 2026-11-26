---
theme: default
title: "CĐ 00 - Buổi 1: Biến, Kiểu Dữ Liệu & Nhập/Xuất"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 00 • BUỔI 0.1</div>

# BIẾN, KIỂU DỮ LIỆU & NHẬP / XUẤT

<div class="brutal-card">
  Tiền nền tảng Python 3 • Đi từ gốc, <u>vững từng dòng lệnh</u>
</div>

---

# 1. WARM-UP: LÀM QUEN & KHỞI ĐỘNG

<div class="brutal-card brutal-card-lime">
  <ul>
    <li>Chào mừng các em đến với <u>Buổi 0.1 — Khởi động Python từ con số 0</u>!</li>
    <li><strong>Nguyên tắc lớp học:</strong> Không ngại chữ đỏ (lỗi) — <u>sai là để hiểu máy tính nghĩ gì</u>.</li>
    <li><strong>Khởi động ngay:</strong> Mở Google Colab <code>buoi-01-bien-kieu-du-lieu.ipynb</code> → chọn <u>Save a copy in Drive</u> và bấm chạy ô đầu tiên!</li>
  </ul>
</div>

---

# 2. LEAD-IN: TẠI SAO CẦN BIẾN & KIỂU DỮ LIỆU?

<div class="brutal-card">
  <p><strong>Tình huống:</strong> Em mua <code>3</code> cốc trà sữa, giá <code>25000</code>đ / cốc.</p>
  <p>Ngày mai em mua <code>7</code> cốc, giá tăng lên <code>28000</code>đ. Muốn máy tính <u>tự nhớ giá và tự tính hóa đơn mới</u> thì làm thế nào?</p>
</div>

<div class="brutal-trace mt-4">
  <div v-click class="brutal-step">👉 Cần <u>BIẾN</u> = chiếc hộp có dán nhãn (<code>so_coc</code>, <code>gia_tien</code>).</div>
  <div v-click class="brutal-step brutal-step-lime">👉 Cần <u>KIỂU DỮ LIỆU</u> = máy tính biết trong hộp đựng SỐ hay CHỮ!</div>
</div>

---

# 3.1. BIẾN & PHÉP GÁN (=)

<div class="brutal-card">
  <p>Dấu <code>=</code> trong Python là <u>PHÉP GÁN (đặt giá trị vào hộp)</u>, không phải dấu bằng toán học!</p>
  <p><strong>Quy tắc đặt tên biến:</strong> Chỉ dùng chữ, số, <code>_</code>; <u>không bắt đầu bằng số</u>; <u>không có dấu cách</u>.</p>
</div>

<div class="brutal-grid-2">
  <div class="brutal-card brutal-card-lime">
    <h3>✅ TÊN ĐÚNG</h3>
    <p><code>tuoi = 14</code></p>
    <p><code>diem_toan = 9.5</code></p>
    <p><code>so1 = 100</code></p>
  </div>
  <div class="brutal-card">
    <h3>❌ TÊN SAI (SyntaxError)</h3>
    <p><code>1so = 100</code> (bắt đầu bằng số)</p>
    <p><code>diem toan = 9</code> (có dấu cách)</p>
    <p><code>ho-ten = "An"</code> (có dấu trừ)</p>
  </div>
</div>

---

# 3.1. MINH HỌA: CHẠY TAY GIÁ TRỊ BIẾN

```python {1|2|3|4|all}
x = 5
y = x + 3
x = x + 2
print(x, y)
```

<div class="brutal-trace mt-4">
  <div v-click class="brutal-step">Dòng 1: Hộp <code>x</code> nhận <code>5</code> → <code>x = 5</code></div>
  <div v-click class="brutal-step">Dòng 2: Lấy <code>x</code> (5) + 3 → <code>y = 8</code> (<code>x</code> vẫn là 5)</div>
  <div v-click class="brutal-step">Dòng 3: Lấy <code>x</code> cũ (5) + 2 = 7 → ghi đè vào <code>x</code> ⇒ <u><code>x = 7</code></u></div>
  <div v-click class="brutal-step brutal-step-lime">Dòng 4: Màn hình in ra → <u><code>7 8</code></u> (<code>y</code> KHÔNG tự đổi theo <code>x</code>!)</div>
</div>

---

# 3.2. 4 KIỂU DỮ LIỆU GỐC TRONG PYTHON

| Kiểu | Tên tiếng Việt | Ví dụ | Lưu ý bắt buộc |
|---|---|---|---|
| `int` | Số nguyên | `10`, `-5`, `0` | Không có dấu chấm thập phân |
| `float` | Số thực | `3.14`, `7.5` | Dùng dấu <u>chấm `.`</u> (không dùng `,`) |
| `str` | Chuỗi (chữ) | `"An"`, `"2026"` | Luôn bọc trong dấu nháy <u>`"..."`</u> |
| `bool` | Đúng / Sai | `True`, `False` | <u>Viết HOA chữ đầu</u> |

<div class="brutal-warn mt-3">
  Thí nghiệm vàng: <code>5 + 3</code> ra <u><code>8</code></u> (số), còn <code>"5" + "3"</code> ra <u><code>"53"</code></u> (ghép chữ)! Dùng <code>type(x)</code> để kiểm tra kiểu.
</div>

---

# 3.3. BỘ BA PHÉP CHIA: / , // VÀ %

<div class="brutal-card">
  <p>Ngoài <code>+</code>, <code>-</code>, <code>*</code>, <code>**</code> (lũy thừa), Tin học dùng cực nhiều <u>3 phép chia</u>:</p>
</div>

| Phép toán | Ý nghĩa | Ví dụ `17` và `5` | Ứng dụng thi chuyên |
|---|---|---|---|
| `/` | Chia thường (ra `float`) | `17 / 5 == 3.4` | Tính trung bình cộng |
| `//` | <u>Chia lấy phần nguyên</u> | `17 // 5 == 3` | Bỏ chữ số cuối: `n // 10` |
| `%` | <u>Chia lấy phần dư</u> | `17 % 5 == 2` | Lấy chữ số cuối: `n % 10` |

---

# 3.3. MINH HỌA: TÁCH CHỮ SỐ CỦA 472

<p>Bài toán: Tách 3 chữ số của <code>n = 472</code> chỉ bằng <code>//</code> và <code>%</code>.</p>

<div class="brutal-trace mt-4">
  <div v-click class="brutal-step">Bước 1 (Hàng trăm): <code>472 // 100</code> → <u><code>4</code></u></div>
  <div v-click class="brutal-step">Bước 2 (Bỏ hàng đơn vị): <code>472 // 10</code> → <code>47</code></div>
  <div v-click class="brutal-step">Bước 3 (Hàng chục): <code>47 % 10</code> → <u><code>7</code></u></div>
  <div v-click class="brutal-step">Bước 4 (Hàng đơn vị): <code>472 % 10</code> → <u><code>2</code></u></div>
  <div v-click class="brutal-step brutal-step-lime">Tổng 3 chữ số = <code>4 + 7 + 2</code> = <u><code>13</code></u>!</div>
</div>

---

# 3.4. NHẬP input() & XUẤT print()

<div class="brutal-warn">
  Câu thần chú: <code>input()</code> <u>LUÔN TRẢ VỀ CHUỖI (<code>str</code>)</u>! Muốn tính toán phải ép kiểu bằng <code>int()</code> hoặc <code>float()</code>!
</div>

<div class="brutal-grid-2 mt-4">
  <div class="brutal-card">
    <h3>❌ CODE SAI (TypeError)</h3>

```python
a = input("Nhập số: ")
# Nếu gõ 5 -> a là "5"
print(a + 1)
# TypeError: can only
# concatenate str to str!
```
  </div>
  <div class="brutal-card brutal-card-lime">
    <h3>✅ CODE ĐÚNG</h3>

```python
a = int(input("Nhập số: "))
# Nếu gõ 5 -> a là số 5
print(a + 1)
# Kết quả: 6
print(f"Đáp án: {a + 1}")
```
  </div>
</div>

---

# 4. PRACTISE: 3 NẤC PRIMM TRÊN COLAB

<div class="brutal-card brutal-card-lime">
  <p><strong>Mở Colab <code>buoi-01-bien-kieu-du-lieu.ipynb</code> và làm cùng GV:</strong></p>
  <ol>
    <li><strong>Nấc 1 (Predict &amp; Run):</strong> Đoán kết quả của <code>"10" + "20"</code>, <code>17 // 5</code>, <code>17 % 5</code> rồi bấm chạy.</li>
    <li><strong>Nấc 2 (Fix Bug):</strong> Sửa 3 lỗi <code>NameError</code>, <code>TypeError</code>, quên <code>int()</code>.</li>
    <li><strong>Nấc 3 (Dịch comment → code):</strong> Đổi <code>s = 3665</code> giây sang <u><code>1 giờ, 1 phút, 5 giây</code></u>.</li>
  </ol>
</div>

<div class="brutal-trace mt-3">
  <div v-click class="brutal-step">Gợi ý Nấc 3: <code>gio = s // 3600</code> → <code>du = s % 3600</code> → <code>phut = du // 60</code> → <code>giay = du % 60</code></div>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ VIẾT CODE

<div class="brutal-card">
  <p><strong>Thử thách độc lập (30 phút trên Colab — bấm <code>assert</code> kiểm tra PASS):</strong></p>
  <ol>
    <li><strong>P1 — Hình chữ nhật:</strong> Cho <code>d, r</code> → trả về <code>(chu_vi, dien_tich)</code>.</li>
    <li><strong>P2 — Tổng 3 chữ số:</strong> Cho số 3 chữ số <code>n</code> → trả về tổng 3 chữ số.</li>
    <li><strong>P3 — Chia kẹo:</strong> Có <code>k</code> cái kẹo chia cho <code>m</code> bạn → trả về <code>(moi_ban, con_du)</code>.</li>
  </ol>
</div>

<p>👉 Trước khi gõ code: viết <u>3 bước bằng tiếng Việt</u> (Input → Công thức → Output)!</p>

---

# 6. WRAP-UP: TỜ PHAO & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Ghi nhớ 1:</u> 4 kiểu gốc: <code>int</code>, <code>float</code>, <code>str</code>, <code>bool</code>.</li>
    <li><u>Ghi nhớ 2:</u> <code>/</code> chia thực, <code>//</code> lấy nguyên, <code>%</code> lấy dư.</li>
    <li><u>Ghi nhớ 3:</u> <code>input()</code> luôn ra <code>str</code> → nhớ bọc <u><code>int(input())</code></u>!</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN (5 bài ngắn trong Phần E của Colab — chạy <code>assert</code> tự chấm):</strong> Đổi °C → °F, tính tiền thừa, lấy hàng chục, đảo số 2 chữ số, tính số xe buýt 45 chỗ.
</div>
