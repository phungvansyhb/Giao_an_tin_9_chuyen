---
theme: default
title: "CĐ 00 - Buổi 4: Danh Sách (list), Chuỗi (str) & Hàm (def)"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 00 • BUỔI 0.4</div>

# DANH SÁCH (LIST), CHUỖI & HÀM (DEF)

<div class="brutal-card">
  Tiền nền tảng Python 3 • Chinh phục lại <u>Bài 1 Đề Test Đầu Vào</u>!
</div>

---

# 1. WARM-UP: BẮT LỖI VÒNG LẶP BUỔI 3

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

<div class="brutal-card brutal-card-lime">
  <p><strong>Tình huống:</strong> Lưu điểm 3 bạn thì tạo <code>d1, d2, d3</code>.</p>
  <p>Nhưng lưu điểm <strong>40 bạn</strong> (hoặc <strong>10.000 số</strong> trong đề thi) thì không thể đặt 10.000 tên biến!</p>
</div>

<p>👉 Giải pháp: Gộp vào 1 <u>Danh sách (<code>list</code>)</u> có đánh số ngăn từ <code>0</code>!</p>

---

# 3.1. DANH SÁCH (LIST) & CHỈ SỐ TỪ 0

<p>Cho <code>a = [45, 90, 80, 50]</code> (độ dài <code>len(a) == 4</code>):</p>

<div class="brutal-trace mt-3">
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

<div class="brutal-warn mt-4">
  Bẫy hay gặp: Truy cập <code>a[4]</code> sẽ báo <u><code>IndexError: list index out of range</code></u> vì chỉ có chỉ số <code>0, 1, 2, 3</code>!
</div>

---

# 3.2. THAO TÁC & 2 CÁCH DUYỆT LIST

<div class="brutal-grid-2">
  <div class="brutal-card brutal-card-lime">
    <h3>CÁCH 1: DUYỆT GIÁ TRỊ (Gọn nhất)</h3>

```python
a = [10, 25, 8]
a.append(40)  # Thêm 40 vào cuối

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

# 3.3. CHUỖI (STR) CƠ BẢN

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

<div class="brutal-warn mt-3">
  Lưu ý: Chuỗi <u>không sửa 1 ký tự tại chỗ</u> được (<code>s[0] = "A"</code> sẽ báo <code>TypeError</code>)!
</div>

---

# 3.4. HÀM (DEF): RETURN KHÁC GÌ PRINT?

<div class="brutal-warn">
  Cạm bẫy #1 trên Colab: <code>print()</code> chỉ <u>in ra màn hình</u> (hàm trả về <code>None</code>), còn <u><code>return</code></u> mới trả kết quả cho <code>assert</code> kiểm tra!
</div>

<div class="brutal-grid-2 mt-4">
  <div class="brutal-card">
    <h3>❌ DÙNG PRINT (assert BÁO SAI)</h3>

```python
def cong(a, b):
    print(a + b)

kq = cong(3, 4)
# In 7, nhưng kq == None!
```
  </div>
  <div class="brutal-card brutal-card-lime">
    <h3>✅ DÙNG RETURN (CHUẨN)</h3>

```python
def cong(a, b):
    return a + b

kq = cong(3, 4)
# kq == 7 -> assert PASS!
```
  </div>
</div>

---

# 3.4. MINH HỌA: TÌM MAX TRONG LIST SỐ ÂM

<p>Cho <code>a = [-5, -2, -9]</code>. Tại sao <u>KHÔNG ĐƯỢC</u> khởi tạo <code>lon_nhat = 0</code>?</p>

<div class="brutal-trace mt-4">
  <div v-click class="brutal-step">❌ Nếu đặt <code>lon_nhat = 0</code> → Không có số nào &gt; 0 → Kết quả sai ra <code>0</code> (không nằm trong mảng)!</div>
  <div v-click class="brutal-step brutal-step-lime">✅ Luôn khởi tạo <u><code>lon_nhat = a[0]</code></u> (= <code>-5</code>)!</div>
  <div v-click class="brutal-step">Duyệt <code>x = -2</code>: <code>-2 &gt; -5</code> → cập nhật <code>lon_nhat = -2</code></div>
  <div v-click class="brutal-step">Duyệt <code>x = -9</code>: <code>-9 &gt; -2</code> (Sai) → giữ nguyên <u><code>lon_nhat = -2</code></u>!</div>
</div>

---

# 4. PRACTISE: 3 NẤC PRIMM TRÊN COLAB

<div class="brutal-card brutal-card-lime">
  <p><strong>Mở Colab <code>buoi-04-list-chuoi-ham.ipynb</code> và làm cùng GV:</strong></p>
  <ol>
    <li><strong>Nấc 1 (Predict &amp; Run):</strong> Đoán <code>a[0]</code>, <code>a[-1]</code>, <code>len(a)</code>; xem sự khác nhau giữa <code>print</code> và <code>return</code>.</li>
    <li><strong>Nấc 2 (Fix 3 Bug kinh điển):</strong> Sửa <code>IndexError</code> (<code>range(len(a)+1)</code>), sửa <code>print</code> thành <code>return</code>, sửa <code>max_val = 0</code> cho mảng âm.</li>
    <li><strong>Nấc 3 (Dịch comment → code):</strong> Lọc ra danh sách mới chỉ gồm các <u>số dương</u> bằng <code>res = []</code> và <code>res.append(x)</code>.</li>
  </ol>
</div>

---

# 5. PRODUCTION: CHINH PHỤC LẠI BÀI 1 TEST ĐẦU VÀO!

<div class="brutal-card">
  <p><strong>Thử thách độc lập (35 phút trên Colab):</strong></p>
  <ol>
    <li><strong>P1 — Thống kê mảng:</strong> Trả về <code>(tong_am, dem_chan)</code> của list <code>a</code>.</li>
    <li><strong>P2 — Đếm chữ 'a'/'A':</strong> Đếm số ký tự <code>'a'</code> hoặc <code>'A'</code> trong chuỗi <code>s</code>.</li>
    <li><strong>P3 — BÀI 1 TEST ĐẦU VÀO:</strong> Cho <code>scores</code> → trả về <u><code>(count_pass, max_score, second_max)</code></u>!</li>
  </ol>
</div>

<div class="brutal-trace mt-3">
  <div v-click class="brutal-step brutal-step-lime">Gợi ý P3 (2 vòng duyệt): Vòng 1 tìm <code>count_pass</code> &amp; <code>max_score</code>; Vòng 2 tìm số lớn nhất <u>nhỏ hơn hẳn <code>max_score</code></u> (khởi tạo <code>-1</code>)!</div>
</div>

---

# 6. WRAP-UP: TỔNG KẾT CHUYÊN ĐỀ 0 & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Cột mốc hoàn thành:</u> Biến/Kiểu → <code>if/elif/else</code> → <code>for/while</code> → <code>list/str/def</code>!</li>
    <li><u>Ghi nhớ:</u> Chỉ số <code>list</code> bắt đầu từ <code>0</code>; khởi tạo max/min bằng <code>a[0]</code>; hàm luôn dùng <u><code>return</code></u>.</li>
    <li><u>Buổi tiếp theo:</u> Chính thức bước vào <strong>Chuyên đề 1 — Fast I/O &amp; Độ phức tạp</strong>!</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN (5 bài ngắn trong Phần E của Colab):</strong> Tìm min list, tìm vị trí đầu tiên của <code>x</code>, lọc số lớn hơn TBC, kiểm tra chuỗi đối xứng, đếm số nguyên tố trong list.
</div>
