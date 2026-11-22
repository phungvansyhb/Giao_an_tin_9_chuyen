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

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào cả lớp! Thầy/Cô cùng các em bước vào <u>Chuyên đề Mảng & Truy vấn đoạn</u>.</li>
    <li><strong>Hỏi nhanh:</strong> Tính tổng từ phần tử thứ <code>L</code> đến <code>R</code> bình thường mất độ phức tạp bao nhiêu?</li>
  </ul>
</div>

---

# 2. LEAD-IN: 10⁵ TRUY VẤN TÍNH TỔNG

<div class="brutal-card brutal-card-cyan">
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

```python
# Ví dụ: A = [2, 5, 1, 4] -> P = [0, 2, 7, 8, 12]
# Tổng đoạn [2, 4] = P[4] - P[1] = 12 - 2 = 10 (tức 5 + 1 + 4)
pref = [0] * (n + 1)
for i in range(n):
    pref[i + 1] = pref[i] + a[i]
```

---

# 3. PRESENTATION (Ý 2): HAI CON TRỎ (TWO POINTERS)

<div class="brutal-card brutal-card-lime">
  <p>Dùng 2 chỉ số <code>l</code> và <code>r</code> di chuyển <u>đơn điệu (chỉ tăng, không lùi)</u>.</p>
  <p><u>Điều kiện:</u> Mảng phải có <strong>số không âm</strong> (hoặc đã sắp xếp).</p>
</div>

```python
# Ví dụ: Đoạn con dài nhất có tổng <= S (a[i] >= 0)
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

# 3. PRESENTATION (Ý 3): THUẬT TOÁN KADANE

<div class="brutal-card">
  <p>Tìm đoạn con liên tiếp có <strong>tổng lớn nhất</strong> (kể cả khi mảng có <u>số âm</u>).</p>
  <p><strong>Ví dụ:</strong> <code>[-2, 1, -3, 4, -1, 2, 1]</code> → Tổng lớn nhất là <u>6</u> (đoạn <code>[4, -1, 2, 1]</code>).</p>
</div>

```python
def kadane(a: list[int]) -> int:
    cur = best = a[0]   # Khởi tạo bằng a[0] để xử lý mảng toàn số âm!
    for x in a[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best
```

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Bài toán:</strong> Có <code>Q ≤ 10⁵</code> thao tác cộng thêm <code>V</code> vào đoạn <code>[L, R]</code>. In ra mảng sau cùng.</p>
  <ol>
    <li>Bước 1: Tạo <u>Mảng hiệu</u> <code>diff</code> toàn số 0.</li>
    <li>Bước 2: Mỗi thao tác chỉ làm: <code>diff[L] += V</code> và <code>diff[R + 1] -= V</code>.</li>
    <li>Bước 3: Tính mảng cộng dồn của <code>diff</code> để ra kết quả!</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-pink">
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
