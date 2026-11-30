---
theme: default
title: "CĐ 00 - Buổi 4: Danh Sách (list)  Chuỗi (str) "
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 00 • BUỔI 0.4</div>

# DANH SÁCH (LIST) và CHUỖI

<div class="brutal-card">
  <a href="https://colab.research.google.com/github/phungvansyhb/Giao_an_tin_9_chuyen/blob/main/giao-an/tien-nen-tang/buoi-04-list-chuoi-ham.ipynb">Link bài thực hành Collab</a>
</div>

---

# 1. WARM-UP

<div class="brutal-card">
  <p><strong>Khởi động 3 phút:</strong> Tìm lỗi sai trong 3 đoạn code sau:</p>
</div>

<div class="brutal-trace mt-4">
  <div class="brutal-step">1. Tính tổng <code>1..5</code> bằng <code>range(1, 5)</code> <span v-click>→ ❌ Thiếu số 5! Phải là <u><code>range(1, 6)</code></u></span></div>
  <div class="brutal-step">2. Đặt <code>tong = 0</code> nằm bên trong <code>for</code> <span v-click>→ ❌ Reset về 0 mỗi vòng! Đưa <u>lên trên <code>for</code></u></span></div>
  <div class="brutal-step">3. <code>while n &gt; 0: print(n % 10)</code> <span v-click>→ ❌ Lặp vô tận! Thiếu <u><code>n = n // 10</code></u></span></div>
</div>

---

# 2. LEAD-IN: LƯU ĐIỂM CỦA CẢ LỚP 40 BẠN?

<div class="brutal-card">
  <p><strong>Tình huống:</strong> Lưu điểm 3 bạn thì tạo <code>d1, d2, d3</code>.</p>
  <p>Nhưng lưu điểm <strong>40 bạn</strong> (hoặc <strong>10.000 số</strong> trong đề thi) thì không thể đặt 10.000 tên biến!</p>
</div>

<p>👉 Giải pháp: Gộp vào 1 <u>Danh sách (<code>list</code>)</u> có đánh số ngăn từ <code>0</code>!</p>

---

# 3.1. DANH SÁCH (LIST)

<p>Cho <code>a = [45, 90, 80, 50]</code></p>

<div class="brutal-trace mt-3">
  <div class="brutal-step">Độ dài của mảng (length) <code> len(a)</code> </div>
  <div class="brutal-step">
    Chỉ số (index):
    <span class="brutal-arr">
      <span class="brutal-cell brutal-cell-lime">0</span><span class="brutal-cell">1</span><span class="brutal-cell">2</span><span class="brutal-cell brutal-cell-lime">3</span>
    </span>
    ← Phần tử cuối là <u><code>len(a) - 1</code></u> (hoặc <code>-1</code>)!
  </div>
  <div class="brutal-step">
    Giá trị <code>a[i]</code>:
    <span class="brutal-arr">
      <span class="brutal-cell">45</span><span class="brutal-cell">90</span><span class="brutal-cell">80</span><span class="brutal-cell">50</span>
    </span>
    ⇒ <code>a[0] == 45</code>, <code>a[-1] == 50</code>
  </div>
</div>

<div class="mt-4">
  Bẫy hay gặp: Truy cập <code>a[4]</code> sẽ báo <u><code>IndexError: list index out of range</code></u> vì chỉ có chỉ số <code>0, 1, 2, 3</code>!
</div>

---

# 3.2. THAO TÁC TRÊN LIST: THÊM, SỬA, XÓA

<p>Bắt đầu với <code>a = [10, 25, 8]</code>:</p>

| Nhóm | Lệnh Python | Ý nghĩa | Kết quả |
|---|---|---|---|
| **Thêm** | `a.append(40)` | <u>Thêm vào cuối</u> list | `[10, 25, 8, 40]` |
| **Thêm** | `a.insert(1, 99)` | <u>Chèn</u> `99` vào vị trí `1` | `[10, 99, 25, 8, 40]` |
| **Sửa** | `a[0] = 5` | <u>Gán lại</u> giá trị ở vị trí `0` | `[5, 99, 25, 8, 40]` |
| **Xóa** | `a.pop(1)` | <u>Xóa theo chỉ số</u> (`pop()` xóa cuối) | `[5, 25, 8, 40]` |
| **Xóa** | `a.remove(25)` | <u>Xóa theo giá trị</u> đầu tiên gặp | `[5, 8, 40]` |

<div class="brutal-warn mt-3">
  Lưu ý: <code>a.remove(x)</code> báo <u><code>ValueError</code></u> nếu <code>x</code> không có trong list; <code>a.pop(i)</code> báo <code>IndexError</code> nếu <code>i</code> vượt biên!
</div>

---

# 3.2. MINH HỌA: THÊM, SỬA, XÓA TỪNG BƯỚC

<p>Bắt đầu: <code>a = [10, 25, 8]</code></p>

<div class="brutal-trace mt-3">
  <div v-click class="brutal-step">
    <code>a.append(40)</code> →
    <span class="brutal-arr">
      <span class="brutal-cell">10</span><span class="brutal-cell">25</span><span class="brutal-cell">8</span><span class="brutal-cell brutal-cell-lime">40</span>
    </span>
    (Thêm cuối)
  </div>
  <div v-click class="brutal-step">
    <code>a[1] = 99</code> →
    <span class="brutal-arr">
      <span class="brutal-cell">10</span><span class="brutal-cell brutal-cell-lime">99</span><span class="brutal-cell">8</span><span class="brutal-cell">40</span>
    </span>
    (Sửa phần tử ở index 1)
  </div>
  <div v-click class="brutal-step">
    <code>a.pop()</code> →
    <span class="brutal-arr">
      <span class="brutal-cell">10</span><span class="brutal-cell">99</span><span class="brutal-cell">8</span><span class="brutal-cell brutal-cell-dim">40</span>
    </span>
    (Xóa cuối → còn 3 phần tử)
  </div>
  <div v-click class="brutal-step">
    <code>a.remove(99)</code> →
    <span class="brutal-arr">
      <span class="brutal-cell">10</span><span class="brutal-cell brutal-cell-dim">99</span><span class="brutal-cell">8</span>
    </span>
    (Xóa giá trị 99 → còn <code>[10, 8]</code>)
  </div>
</div>

---

# 3.2. DUYỆT LIST (2 CÁCH)

<div class="brutal-grid-2">
  <div class="brutal-card ">
    <h3>CÁCH 1: DUYỆT GIÁ TRỊ (Gọn nhất)</h3>

```python
a = [10, 25, 8, 40]
for x in a:
    print(x)
```
  </div>
  <div class="brutal-card">
    <h3>CÁCH 2: DUYỆT CHỈ SỐ (Cần vị trí)</h3>

```python
a = [10, 25, 8]
for i in range(len(a)):
    print(i, a[i])
```
  </div>
</div>

<div class="brutal-card mt-2">
  <p><strong>Đọc 1 dòng nhiều số từ bàn phím:</strong> <code>s = input().split()</code> → lặp <code>for w in s: a.append(int(w))</code>.</p>
</div>

---

# 3.3. CHUỖI CƠ BẢN

<div class="brutal-card">
  <p>Chuỗi <code>s = "Python"</code> giống một <code>list</code> các ký tự: có <u><code>len(s)</code></u>, <u><code>s[0]</code></u>, <u><code>s[-1]</code></u> và duyệt <u><code>for ch in s:</code></u>!</p>
</div>

```python {1|2|3-5|all}
s = "TinHoc9"
print(len(s), s[0], s[-1])     # 7 T 9
dem = 0
for ch in s:                   # Duyệt từng ký tự: 'T', 'i', 'n', ...
    if ch == "n" or ch == "N":
        dem += 1
```

<div class="brutal-card mt-3">
  Lưu ý: Chuỗi <u>không sửa 1 ký tự tại chỗ</u> được (<code>s[0] = "A"</code> sẽ báo <code>TypeError</code>)!
</div>


---

# 3.4. MINH HỌA: TÌM MAX TRONG LIST SỐ ÂM



<p>Cho <code>a = [-5, -2, -9 , 1, 0, 15]</code>. Tìm số lớn nhất trong mảng ?</p>

<div class="brutal-card mt-2">
  <p><strong>3. TÌM LỚN NHẤT / NHỎ NHẤT:</strong> Khởi tạo <code>lon_nhat</code> bằng giá trị đầu tiên, mỗi vòng kiểm tra <u><code>if x &gt; lon_nhat: lon_nhat = x</code></u>.</p>
</div>

---

# 4. PRACTICE

<div class="brutal-card">
  <p><strong>Thử thách độc lập (35 phút trên Colab):</strong></p>
  <ol>
    <li><strong>P1 — Thống kê mảng:</strong> Trả về <code>(tong_am, dem_chan)</code> của list <code>a</code>.</li>
    <li><strong>P2 — Đếm chữ 'a'/'A':</strong> Đếm số ký tự <code>'a'</code> hoặc <code>'A'</code> trong chuỗi <code>s</code>.</li>
    <li><strong>P3 — BÀI 1 TEST ĐẦU VÀO:</strong> Cho <code>scores</code> → trả về <u><code>(count_pass, max_score, second_max)</code></u>!</li>
  </ol>
</div>

---

# 5. WRAP-UP

<div class="brutal-card">
  <ul>
    <li><u>Cột mốc hoàn thành:</u> Biến/Kiểu → <code>if/elif/else</code> → <code>for/while</code> → <code>list/str/def</code>!</li>
    <li><u>Ghi nhớ:</u> Chỉ số <code>list</code> bắt đầu từ <code>0</code>; khởi tạo max/min bằng <code>a[0]</code>; hàm luôn dùng <u><code>return</code></u>.</li>
   
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN (5 bài ngắn trong Phần E của Colab):</strong> Tìm min list, tìm vị trí đầu tiên của <code>x</code>, lọc số lớn hơn TBC, kiểm tra chuỗi đối xứng, đếm số nguyên tố trong list.
</div>
