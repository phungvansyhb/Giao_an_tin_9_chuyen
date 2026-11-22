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
  <strong>MỤC TIÊU:</strong> Xử lý truy vấn đoạn con trong <code>O(1)</code> • Giảm thuật toán <code>O(N²)</code> xuống <code>O(N)</code>
</div>

---

# 1. MẢNG CỘNG DỒN (PREFIX SUM 1D & 2D)

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>PREFIX SUM 1D</h3>
  <p><code>P[i] = P[i-1] + A[i]</code> (với <code>P[0] = 0</code>)</p>
  <p>Tổng đoạn <code>[L, R]</code> = <code>P[R] - P[L-1]</code> → <strong>O(1)</strong></p>
</div>
<div class="brutal-card brutal-card-cyan">
  <h3>MẢNG HIỆU (DIFFERENCE ARRAY)</h3>
  <p>Cộng <code>V</code> vào đoạn <code>[L, R]</code>:</p>
  <p><code>diff[L] += V</code>; <code>diff[R+1] -= V</code></p>
</div>
</div>

```python
# Xây dựng Prefix Sum 1D (1-indexed)
pref = [0] * (n + 1)
for i in range(n):
    pref[i + 1] = pref[i] + a[i]

# Trả lời truy vấn [l, r] trong O(1)
ans = pref[r] - pref[l - 1]
```

---

# 2. KỸ THUẬT HAI CON TRỎ (TWO POINTERS)

<div class="brutal-card brutal-card-yellow">
  <strong>TƯ DUY:</strong> Dùng 2 chỉ số <code>l</code> và <code>r</code> di chuyển <strong>đơn điệu</strong> (chỉ tăng, không lùi) → tổng số bước ≤ 2N → <strong>O(N)</strong>.
</div>

```python
# Đoạn con dài nhất có tổng <= S (a[i] >= 0)
def longest_subarray(a: list[int], s: int) -> int:
    l = cur = best = 0
    for r, x in enumerate(a):
        cur += x
        while cur > s and l <= r:
            cur -= a[l]
            l += 1
        best = max(best, r - l + 1)
    return best
```

<div class="brutal-warn">
  BẪY: Nếu mảng có <strong>số âm</strong>, tính đơn điệu bị phá vỡ → KHÔNG dùng được Two Pointers kiểu này!
</div>

---

# 3. CỬA SỔ TRƯỢT & THUẬT TOÁN KADANE

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>CỬA SỔ TRƯỢT (FIXED K)</h3>
  <p>Khi trượt từ <code>i-1</code> sang <code>i</code>:</p>
  <p><code>sum = sum + a[i] - a[i - k]</code></p>
</div>
<div class="brutal-card brutal-card-lime">
  <h3>KADANE (MAX SUBARRAY)</h3>
  <p>Hoạt động tốt cả khi mảng có <strong>số âm</strong>!</p>
  <p><code>cur = max(x, cur + x)</code></p>
</div>
</div>

```python
def kadane(a: list[int]) -> int:
    cur = best = a[0]
    for x in a[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best
```

---

# 4. BÀI TẬP THỰC HÀNH

<div class="brutal-card">
  <ol>
    <li><strong>[Cơ bản]</strong> Cho mảng <code>N ≤ 10⁵</code> và <code>Q ≤ 10⁵</code> truy vấn tổng đoạn <code>[L, R]</code>.</li>
    <li><strong>[Khá]</strong> Có <code>Q ≤ 10⁵</code> thao tác cộng <code>V</code> vào <code>[L, R]</code>. In ra mảng cuối cùng.</li>
    <li><strong>[Khá]</strong> Đếm số đoạn con có tổng <code>≤ S</code> (với <code>aᵢ &gt; 0</code>).</li>
    <li><strong>[Nâng cao]</strong> Đếm số đoạn con liên tiếp có tổng chia hết cho <code>K</code> (<code>N ≤ 10⁵</code>).</li>
  </ol>
</div>
