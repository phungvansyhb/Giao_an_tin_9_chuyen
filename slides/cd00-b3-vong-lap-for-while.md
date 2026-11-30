---
theme: default
title: "CĐ 00 - Buổi 3: Vòng Lặp (for, while) & 3 Khuôn Mẫu Vàng"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 00 • BUỔI 0.3</div>

# VÒNG LẶP FOR / WHILE

<div class="brutal-card">
  <a href="https://colab.research.google.com/github/phungvansyhb/Giao_an_tin_9_chuyen/blob/main/giao-an/tien-nen-tang/buoi-03-vong-lap-for-while.ipynb">Link bài thực hành Collab</a>
</div>

---

# 1. WARM-UP

<div class="brutal-card">
  <p><strong>Khởi động 3 phút:</strong> Cho <code>a = 6</code>, <code>b = 10</code>. Biểu thức nào <code>True</code>, biểu thức nào <code>False</code>?</p>
</div>

<div class="brutal-trace mt-4">
  <div class="brutal-step">1. <code>a % 2 == 0 and b &gt; 10</code> <span v-click>→ <u><code>False</code></u> (vì <code>10 &gt; 10</code> là Sai!)</span></div>
  <div class="brutal-step">2. <code>a == 6 or b == 99</code> <span v-click>→ <u><code>True</code></u> (chỉ cần 1 vế Đúng!)</span></div>
  <div class="brutal-step">3. <code>not (a &gt; b)</code> <span v-click>→ <u><code>True</code></u> (đảo của <code>False</code>!)</span></div>
</div>

---

# 2. LEAD-IN: KHÔNG THỂ COPY-PASTE 1000 LẦN!

<div class="brutal-card ">
  <p><strong>Bài toán:</strong> Tính tổng <code>S = 1 + 2 + 3 + ... + 1000</code> hoặc đếm có bao nhiêu số chia hết cho 3 từ <code>1</code> đến <code>N</code>.</p>
  <p>Gõ từng số bằng tay sẽ mất hàng giờ và dễ sai!</p>
</div>

<p>👉 Chỉ với <u>3 dòng vòng lặp <code>for</code></u>, Python tính xong trong chưa đầy 0.001 giây!</p>

---

# 3.1. VÒNG LẶP FOR & HÀM RANGE()

<div class="brutal-card">
  Quy tắc của hàm <code>range(start, stop, step)</code>: Chạy tới <u><code>stop - 1</code> (KHÔNG BAO GỒM <code>stop</code>)</u>!
</div>

| Câu lệnh | Các giá trị `i`  | Ghi chú |
|---|---|---|
| `range(5)` | `0, 1, 2, 3, 4` | Đúng 5 số, bắt đầu từ `0` |
| `range(1, 6)` | `1, 2, 3, 4, 5` | Muốn lấy tới `n` → viết <u>`range(1, n + 1)`</u> |
| `range(2, 11, 2)` | `2, 4, 6, 8, 10` | Bước nhảy `+2` |
| `range(5, 0, -1)` | `5, 4, 3, 2, 1` | Đếm ngược bước `-1` |

---

# 3.2. 3 CÁC PATERN VỚI VÒNG LẶP

<div class="brutal-grid-2">
  <div class="brutal-card ">
    <h3>1. TÍNH TỔNG / TÍCH</h3>

```python
tong = 0
for i in range(1, n + 1):
    tong += i
```
  </div>
  <div class="brutal-card">
    <h3>2. ĐẾM SỐ LẦN THỎA MÃN ĐIỀU KIỆN</h3>

```python
dem = 0
for i in range(1, n + 1):
    if i % 2 == 0:
        dem += 1
```
  </div>
</div>

---

# 3.2. MINH HỌA: CHẠY TAY TÍNH TỔNG (n = 4)

```python {1|2|3|4|all}
tong = 0
for i in range(1, 5):   # i chạy: 1, 2, 3, 4
    tong = tong + i
print(tong)
```

<div class="brutal-trace mt-4">
  <div v-click class="brutal-step">Khởi tạo: <code>tong = 0</code> (đặt <u>TRƯỚC</u> vòng <code>for</code>!)</div>
  <div v-click class="brutal-step">Lượt 1 (<code>i = 1</code>): <code>tong = 0 + 1</code> → <code>1</code></div>
  <div v-click class="brutal-step">Lượt 2 (<code>i = 2</code>): <code>tong = 1 + 2</code> → <code>3</code></div>
  <div v-click class="brutal-step">Lượt 3 (<code>i = 3</code>): <code>tong = 3 + 3</code> → <code>6</code></div>
  <div v-click class="brutal-step brutal-step-lime">Lượt 4 (<code>i = 4</code>): <code>tong = 6 + 4</code> → <u><code>10</code></u> (Hết vòng, in 10!)</div>
</div>

---

# 3.3. VÒNG LẶP WHILE & TÁCH CHỮ SỐ

<div class="brutal-card">
  <p>Dùng <code>while</code> khi <u>chưa biết trước số lần lặp</u> (chỉ biết điều kiện tiếp tục).</p>

</div>

```python {1-2|3|4|5|6|all}
# Khuôn mẫu tách từng chữ số của n bất kỳ:
tong_cs = 0
while n > 0:
    chu_so = n % 10      # Lấy chữ số tận cùng
    tong_cs += chu_so
    n = n // 10          # Bỏ chữ số tận cùng (BẮT BUỘC!)
```

---

# 3.3. MINH HỌA: CHẠY TAY WHILE (n = 257)

<p>Theo dõi <code>n</code> và <code>tong_cs</code> qua từng bước lặp:</p>

<div class="brutal-trace mt-4">
  <div v-click class="brutal-step">Đầu vào: <code>n = 257</code>, <code>tong_cs = 0</code></div>
  <div v-click class="brutal-step">Vòng 1: <code>n=257 &gt; 0</code> → lấy <u><code>7</code></u>, <code>tong_cs = 7</code>, <code>n = 257 // 10 = 25</code></div>
  <div v-click class="brutal-step">Vòng 2: <code>n=25 &gt; 0</code> → lấy <u><code>5</code></u>, <code>tong_cs = 12</code>, <code>n = 25 // 10 = 2</code></div>
  <div v-click class="brutal-step">Vòng 3: <code>n=2 &gt; 0</code> → lấy <u><code>2</code></u>, <code>tong_cs = 14</code>, <code>n = 2 // 10 = 0</code></div>
  <div v-click class="brutal-step brutal-step-lime">Kiểm tra: <code>n = 0</code> (không &gt; 0) → <u>DỪNG</u>! Đáp án: <code>14</code>.</div>
</div>

---

# 3.4. BREAK & CONTINUE (ĐIỀU KHIỂN VÒNG LẶP)

<div class="brutal-grid-2">
  <div class="brutal-card">
    <h3><code>break</code> — THOÁT NGAY</h3>
    <p>Dừng hẳn vòng lặp lập tức (VD: tìm thấy số cần tìm rồi thì thôi không lặp nữa).</p>

```python
for i in range(1, 10):
    if i == 4:
        break
    print(i)  # In: 1, 2, 3
```
  </div>
  <div class="brutal-card">
    <h3><code>continue</code> — BỎ QUA LƯỢT NÀY</h3>
    <p>Bỏ qua phần còn lại của lượt hiện tại, nhảy sang lượt kế tiếp.</p>

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i)  # In: 1, 2, 4, 5
```
  </div>
</div>

---

# 4. PRACTICE

<div class="brutal-card">
  <p><strong>Thử thách độc lập (30 phút trên Colab — bấm <code>assert</code> kiểm tra PASS):</strong></p>
  <ol>
    <li><strong>P1 — Tổng số chẵn:</strong> Tính tổng các số chẵn từ <code>1</code> đến <code>n</code>.</li>
    <li><strong>P2 — Đếm ước số:</strong> Đếm xem <code>n</code> có bao nhiêu ước nguyên dương (<code>n % i == 0</code>).</li>
    <li><strong>P3 — Chữ số lớn nhất:</strong> Tìm chữ số lớn nhất của số nguyên dương <code>n</code> bằng <code>while</code>.</li>
  </ol>
</div>

<p>👉 Nhận ra chưa? Bài <strong>P2 (Đếm ước)</strong> chính là nền tảng cho Bài 2 "Số tam ước" trong đề test đầu vào!</p>

---

# 5. WRAP-UP

<div class="brutal-card">
  <ul>
    <li><u>Ghi nhớ 1:</u> <code>range(1, n + 1)</code> mới lấy đủ từ <code>1</code> tới <code>n</code>!</li>
    <li><u>Ghi nhớ 2:</u> Biến tích lũy (<code>tong = 0</code>, <code>dem = 0</code>, <code>tich = 1</code>) luôn đặt <u>TRƯỚC</u> vòng lặp.</li>
    <li><u>Ghi nhớ 3:</u> Tách chữ số → <code>while n &gt; 0:</code> lấy <code>n % 10</code> rồi cập nhật <u><code>n = n // 10</code></u>.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN (5 bài ngắn trong Phần E của Colab):</strong> Giai thừa <code>n!</code>, đếm số chia hết 3 hoặc 5 trong <code>[a, b]</code>, kiểm tra số nguyên tố, đếm số chữ số, đảo ngược số.
</div>
