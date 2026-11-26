---
theme: default
title: "CĐ 00 - Buổi 2: Câu Lệnh Rẽ Nhánh (if/elif/else) & Đọc Lỗi"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 00 • BUỔI 0.2</div>

# RẼ NHÁNH (IF / ELIF / ELSE) & ĐỌC LỖI

<div class="brutal-card">
  Tiền nền tảng Python 3 • Dạy máy tính <u>biết ra quyết định</u>
</div>

---

# 1. WARM-UP: BẮT 3 LỖI ĐỎ BUỔI TRƯỚC

<div class="brutal-card">
  <p><strong>Thử thách 3 phút:</strong> Mỗi dòng dưới đây bị lỗi gì? Sửa sao cho đúng?</p>
</div>

<div class="brutal-trace mt-4">
  <div class="brutal-step">1. <code>ten = An</code> <span v-click>→ ❌ <code>NameError</code>! Thiếu ngoặc kép: <u><code>ten = "An"</code></u></span></div>
  <div class="brutal-step">2. <code>x = input(); print(x + 5)</code> <span v-click>→ ❌ <code>TypeError</code>! Thiếu <u><code>int(input())</code></u></span></div>
  <div class="brutal-step">3. <code>7 / 2 == 3</code> <span v-click>→ ❌ <code>7 / 2</code> ra <code>3.5</code>! Phải dùng <u><code>7 // 2</code></u></span></div>
</div>

---

# 2. LEAD-IN: MÁY BÁN VÉ XEM PHIM TỰ ĐỘNG

<div class="brutal-card brutal-card-lime">
  <p><strong>Tình huống:</strong> Rạp phim tính giá vé theo độ tuổi khách hàng:</p>
  <ul>
    <li>Dưới <code>12</code> tuổi → vé trẻ em <strong>50.000đ</strong>.</li>
    <li>Từ <code>12</code> đến <code>60</code> tuổi → vé thường <strong>90.000đ</strong>.</li>
    <li>Trên <code>60</code> tuổi → vé cao tuổi <strong>60.000đ</strong>.</li>
  </ul>
</div>

<p>👉 Máy tính cần biết <u>kiểm tra điều kiện</u> rồi <u>chọn đúng 1 nhánh</u> để thực hiện!</p>

---

# 3.1. PHÉP SO SÁNH & KẾT QUẢ TRUE / FALSE

| Ký hiệu | Ý nghĩa | Ví dụ | Kết quả |
|---|---|---|---|
| `==` | <u>So sánh BẰNG</u> (2 dấu `=`) | `5 == 5` | `True` |
| `!=` | So sánh KHÁC | `5 != 3` | `True` |
| `<` / `<=` | Nhỏ hơn / Nhỏ hơn hoặc bằng | `4 <= 4` | `True` |
| `>` / `>=` | Lớn hơn / Lớn hơn hoặc bằng | `2 > 5` | `False` |

<div class="brutal-warn mt-3">
  Cạm bẫy #1: Dấu <code>=</code> là <u>GÁN</u> (<code>a = 5</code>). Dấu <code>==</code> mới là <u>SO SÁNH</u> (<code>if a == 5:</code>)!
</div>

---

# 3.2. CÚ PHÁP IF / ELIF / ELSE

<div class="brutal-card">
  <p><strong>2 quy tắc SỐNG CÒN của Python:</strong> (1) Cuối dòng điều kiện <u>PHẢI CÓ DẤU <code>:</code></u> — (2) Khối lệnh bên trong <u>PHẢI THỤT LỀ 4 Ô (1 phím Tab)</u>.</p>
</div>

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

# 3.2. MINH HỌA: CHẠY TAY IF / ELIF / ELSE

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
  <div v-click class="brutal-step brutal-step-lime">Bước 2: Kiểm tra <code>7.2 &gt;= 6.5</code> → <u><code>True</code></u> → Gán <code>ket_qua = "Kha"</code></div>
  <div v-click class="brutal-step">Bước 3: Đã khớp 1 nhánh → <u>BỎ QUA toàn bộ <code>else</code> phía dưới!</u></div>
</div>

---

# 3.3. TOÁN TỬ LOGIC: AND, OR, NOT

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

# 3.4. CẨM NANG ĐỌC 4 LỖI ĐỎ PHỔ BIẾN

| Tên lỗi Python báo | Nguyên nhân thường gặp nhất | Cách sửa nhanh |
|---|---|---|
| `SyntaxError` | Quên dấu `:`, thiếu ngoặc `)`, dùng `=` trong `if` | Kiểm tra cuối dòng vừa báo lỗi |
| `IndentationError` | Quên thụt lề sau `:` hoặc thụt lệch số dấu cách | Dùng đúng **4 dấu cách** (1 Tab) |
| `TypeError` | So sánh/cộng `str` với `int` (`"5" > 3`) | Thêm `int(...)` khi nhập |
| `NameError` | Gõ sai chính tả tên biến (`deim` thay `diem`) | So lại tên biến đã khai báo |

---

# 4. PRACTISE: 3 NẤC PRIMM TRÊN COLAB

<div class="brutal-card brutal-card-lime">
  <p><strong>Mở Colab <code>buoi-02-re-nhanh-if-else.ipynb</code> và làm cùng GV:</strong></p>
  <ol>
    <li><strong>Nấc 1 (Predict &amp; Run):</strong> So sánh 3 lệnh <code>if</code> rời nhau vs <code>if / elif / else</code> khi <code>diem = 9</code> → phát hiện lỗi logic!</li>
    <li><strong>Nấc 2 (Fix Bug):</strong> Tự đọc lỗi đỏ và sửa 3 đoạn code lỗi <code>SyntaxError</code>, <code>IndentationError</code>, <code>=</code> vs <code>==</code>.</li>
    <li><strong>Nấc 3 (Dịch comment → code):</strong> Kiểm tra <u>năm nhuận</u> (chia hết 400, HOẶC chia hết 4 VÀ không chia hết 100).</li>
  </ol>
</div>

<div class="brutal-trace mt-3">
  <div v-click class="brutal-step">Công thức năm nhuận: <code>(nam % 400 == 0) or (nam % 4 == 0 and nam % 100 != 0)</code></div>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ VIẾT CODE

<div class="brutal-card">
  <p><strong>Thử thách độc lập (30 phút trên Colab — bấm <code>assert</code> kiểm tra PASS):</strong></p>
  <ol>
    <li><strong>P1 — Chẵn hay Lẻ:</strong> Cho <code>n</code> → trả về <code>"CHAN"</code> hoặc <code>"LE"</code>.</li>
    <li><strong>P2 — Max 3 số:</strong> Cho <code>a, b, c</code> → trả về số lớn nhất (tự viết bằng <code>if</code>, không dùng <code>max()</code>).</li>
    <li><strong>P3 — Tiền điện bậc thang:</strong> 50 số đầu <code>1500</code>đ/số; từ số 51 trở đi <code>2000</code>đ/số.</li>
  </ol>
</div>

<div class="brutal-warn mt-3">
  Cẩn thận bài P3: Nếu <code>k = 60</code> thì 50 số đầu vẫn tính <code>1500</code>đ, chỉ <u><code>10</code> số vượt mức</u> mới tính <code>2000</code>đ!
</div>

---

# 6. WRAP-UP: TỜ PHAO & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Ghi nhớ 1:</u> Luôn kiểm tra 2 thứ sau <code>if / elif / else</code>: dấu <u><code>:</code></u> và <u>thụt lề 4 ô</u>.</li>
    <li><u>Ghi nhớ 2:</u> So sánh bằng dùng <u><code>==</code></u>; nối điều kiện dùng <code>and</code>, <code>or</code>, <code>not</code>.</li>
    <li><u>Ghi nhớ 3:</u> Thấy chữ đỏ → đọc <u>dòng cuối cùng</u> của lỗi trước để biết tên lỗi!</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN (5 bài ngắn trong Phần E của Colab):</strong> Trị tuyệt đối, xếp loại học lực, kiểm tra tam giác, số ngày của tháng, tính tiền gửi xe.
</div>
