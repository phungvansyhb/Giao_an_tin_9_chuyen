---
theme: default
title: "CĐ 03: Mảng, Prefix Sum & Hai Con Trỏ"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 03 • BUỔI 6–8</div>

# MẢNG, PREFIX SUM & HAI CON TRỎ

<div class="brutal-card">
  Truy vấn đoạn con <code>O(1)</code> • Giảm <code>O(N²)</code> xuống <u><code>O(N)</code></u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & KHỞI ĐỘNG

<div class="brutal-card brutal-card-lime">
  <ul>
    <li>Chào cả lớp! Thầy/Cô cùng các em bước vào <u>Chuyên đề Mảng & Truy vấn đoạn</u>.</li>
    <li><strong>Hỏi nhanh:</strong> Tính tổng từ phần tử thứ <code>L</code> đến <code>R</code> bình thường mất độ phức tạp bao nhiêu?</li>
  </ul>
</div>

---

# 2. LEAD-IN: 10⁵ TRUY VẤN TÍNH TỔNG

<div class="brutal-card brutal-card-lime">
  <p><strong>Tình huống:</strong> Mảng có <code>N = 10⁵</code> số và có <code>Q = 10⁵</code> câu hỏi tổng đoạn <code>[L, R]</code>.</p>
  <p>Nếu mỗi câu hỏi đều chạy vòng <code>for L → R</code>: mất <u>10¹⁰ phép tính → TLE</u>!</p>
  <p>👉 Làm sao trả lời mỗi câu hỏi chỉ trong <u>1 phép trừ</u>?</p>
</div>

---

# 3. PRESENTATION (Ý 1): MẢNG CỘNG DỒN (PREFIX SUM)

<div class="brutal-card">
  <p>Đặt <code>P[i] = A[1] + A[2] + ... + A[i]</code> (với <code>P[0] = 0</code>).</p>
  <p>Tổng đoạn <code>[L, R]</code> = <u><code>P[R] - P[L - 1]</code></u> → <strong>O(1)</strong>!</p>
</div>

```python {1-4|2-3|4|all}
pref = [0] * (n + 1)
for i in range(n):
    pref[i + 1] = pref[i] + a[i]
ans = pref[r] - pref[l - 1]
```

---

# 3. PRESENTATION (ANIMATION): PREFIX SUM A = [2, 5, 1, 4]

<p>Theo dõi mảng <code>pref</code> được xây dựng và trả lời truy vấn <code>[2, 4]</code>:</p>

<div class="brutal-trace">
  <div v-click class="brutal-step">Khởi tạo: pref = [0, 0, 0, 0, 0]</div>
  <div v-click class="brutal-step">i = 0 (a[0]=2): pref[1] = 0 + 2 = 2  → [0, 2, ...]</div>
  <div v-click class="brutal-step">i = 1 (a[1]=5): pref[2] = 2 + 5 = 7  → [0, 2, 7, ...]</div>
  <div v-click class="brutal-step">i = 2, 3:       pref = [0, 2, 7, 8, 12]</div>
  <div v-click class="brutal-step brutal-step-lime">Truy vấn [2, 4]: pref[4] - pref[1] = 12 - 2 = 10 (5 + 1 + 4)</div>
</div>

---

# 3. PRESENTATION (Ý 2): HAI CON TRỎ (TWO POINTERS)

<div class="brutal-card brutal-card-lime">
  <p>Dùng 2 chỉ số <code>l</code> và <code>r</code> di chuyển <u>đơn điệu (chỉ tăng, không lùi)</u>.</p>
  <p><u>Điều kiện:</u> Mảng phải có <strong>số không âm</strong> (hoặc đã sắp xếp).</p>
</div>

```python {1-8|3|4-6|7|all}
def longest_subarray(a: list[int], s: int) -> int:
    l = cur = best = 0
    for r, x in enumerate(a):
        cur += x
        while cur > s and l <= r:
            cur -= a[l]; l += 1
        best = max(best, r - l + 1)
    return best
```

---

# 3. PRESENTATION (ANIMATION): HAI CON TRỎ A = [3, 1, 2, 4], S = 5

<p>Tìm đoạn con dài nhất có tổng <code>≤ 5</code>:</p>

<div class="brutal-trace">
  <div v-click class="brutal-step">r=0 (x=3): [3] → cur=3 ≤ 5 → best = 1</div>
  <div v-click class="brutal-step">r=1 (x=1): [3, 1] → cur=4 ≤ 5 → best = 2</div>
  <div v-click class="brutal-step">r=2 (x=2): [3, 1, 2] → cur=6 &gt; 5 → co l=1: [1, 2], cur=3 → best = 2</div>
  <div v-click class="brutal-step brutal-step-lime">r=3 (x=4): [1, 2, 4] → cur=7 &gt; 5 → co l=2: [2, 4]=6 → co l=3: [4], cur=4 → KQ: best = 2</div>
</div>

---

# 3. PRESENTATION (Ý 3): THUẬT TOÁN KADANE

<div class="brutal-card">
  <p>Tìm đoạn con liên tiếp có <strong>tổng lớn nhất</strong> (kể cả khi mảng có <u>số âm</u>).</p>
</div>

```python {1-5|2|3-4|all}
def kadane(a: list[int]) -> int:
    cur = best = a[0]
    for x in a[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best
```

---

# 3. PRESENTATION (ANIMATION): KADANE A = [-2, 4, -1, 2]

<p>Mỗi bước quyết định: <strong>nối tiếp đoạn cũ</strong> (<code>cur + x</code>) hay <strong>bắt đầu đoạn mới</strong> (<code>x</code>)?</p>

<div class="brutal-trace">
  <div v-click class="brutal-step">Khởi tạo: cur = -2, best = -2</div>
  <div v-click class="brutal-step">x = 4: max(4, -2+4) = 4 (bắt đầu mới!) → best = 4</div>
  <div v-click class="brutal-step">x = -1: max(-1, 4-1) = 3 (nối tiếp!) → best = 4</div>
  <div v-click class="brutal-step brutal-step-lime">x = 2: max(2, 3+2) = 5 (nối tiếp!) → KẾT QUẢ: best = 5</div>
</div>

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-lime">
  <p><strong>Bài toán:</strong> Có <code>Q ≤ 10⁵</code> thao tác cộng thêm <code>V</code> vào đoạn <code>[L, R]</code>. In ra mảng sau cùng.</p>
  <ol>
    <li>Bước 1: Tạo <u>Mảng hiệu</u> <code>diff</code> toàn số 0.</li>
    <li>Bước 2: Mỗi thao tác chỉ làm: <code>diff[L] += V</code> và <code>diff[R + 1] -= V</code>.</li>
    <li>Bước 3: Tính mảng cộng dồn của <code>diff</code> để ra kết quả!</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-lime">
  <p><strong>Thử thách (15 phút tự làm):</strong></p>
  <p>Cho mảng <code>N ≤ 10⁵</code> số nguyên. Đếm số đoạn con liên tiếp có <u>tổng chia hết cho K</u>.</p>
  <p><em>Gợi ý:</em> Nếu <code>P[R] % K == P[L-1] % K</code> thì đoạn <code>[L, R]</code> chia hết cho <code>K</code>!</p>
</div>

<p>👉 Học sinh tự code, giáo viên chữa và lưu ý <u>số dư âm</u> (trong Python <code>% K</code> luôn dương!).</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Prefix Sum giải quyết truy vấn tổng đoạn trong <code>O(1)</code>.</li>
    <li><u>Tóm tắt 2:</u> Hai con trỏ chỉ dùng khi đơn điệu; có số âm dùng Kadane / Prefix Sum.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Đếm đoạn con có tổng <code>≤ S</code>; Trộn 2 mảng đã sắp xếp trong <code>O(N + M)</code>.
</div>
