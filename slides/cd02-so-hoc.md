---
theme: default
title: "CĐ 02: Số Học & Toán Học"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 02 • BUỔI 3–5</div>

# SỐ HỌC & TOÁN HỌC TRONG THI CHUYÊN

<div class="brutal-card">
  <strong>TRỌNG TÂM:</strong> Euclid ƯCLN/BCNN • Đếm ước O(√N) • Sàng Eratosthenes • Phân tích TSNT & Lũy thừa nhị phân
</div>

---

# 1. ƯỚC CHUNG, BỘI CHUNG & ĐẾM ƯỚC O(√N)

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>CÔNG THỨC CỐT LÕI</h3>
  <ul>
    <li><code>math.gcd(a, b)</code> và <code>math.lcm(a, b)</code></li>
    <li><code>a × b = gcd(a, b) × lcm(a, b)</code></li>
    <li>Duyệt ước chỉ chạy <code>1 → isqrt(n)</code>.</li>
  </ul>
</div>
<div class="brutal-card brutal-card-yellow">
  <h3>BẪY DẤU PHẨY ĐỘNG</h3>
  <p>KHÔNG dùng <code>int(math.sqrt(n))</code> khi <code>n ≈ 10¹⁶</code>!</p>
  <p>LUÔN dùng <code>math.isqrt(n)</code>.</p>
</div>
</div>

```python
import math

def count_divisors(n: int) -> int:
    cnt = 0
    for i in range(1, math.isqrt(n) + 1):
        if n % i == 0:
            cnt += 1 if i * i == n else 2
    return cnt
```

---

# 2. SÀNG ERATOSTHENES TỐI ƯU CHO PYTHON

<div class="brutal-card brutal-card-cyan">
  <strong>MẸO TỐC ĐỘ:</strong> Dùng <code>bytearray</code> + slice assignment chạy nhanh gấp 5–10× vòng <code>for</code> thông thường trong Python!
</div>

```python
import math

def sieve(n: int) -> bytearray:
    if n < 2:
        return bytearray(n + 1)
    is_prime = bytearray([1]) * (n + 1)
    is_prime[0] = is_prime[1] = 0
    for i in range(2, math.isqrt(n) + 1):
        if is_prime[i]:
            is_prime[i * i : n + 1 : i] = bytearray(len(range(i * i, n + 1, i)))
    return is_prime
```

---

# 3. PHÂN TÍCH THỪA SỐ NGUYÊN TỐ & ĐỒNG DƯ

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>ĐỒNG DƯ & LŨY THỪA</h3>
  <ul>
    <li><code>(a + b) % M = ((a % M) + (b % M)) % M</code></li>
    <li><code>(a × b) % M = ((a % M) × (b % M)) % M</code></li>
    <li><code>pow(a, b, M)</code> tính aᵇ mod M trong <code>O(log b)</code>!</li>
  </ul>
</div>
<div class="brutal-card brutal-card-lime">
  <h3>SỐ LƯỢNG ƯỚC TỪ TSNT</h3>
  <p>Nếu <code>N = p₁^e₁ × p₂^e₂ × ...</code></p>
  <p>Số ước = <code>(e₁+1)(e₂+1)...</code></p>
</div>
</div>

```python
def factorize(n: int):
    res = []
    d = 2
    while d * d <= n:
        if n % d == 0:
            cnt = 0
            while n % d == 0:
                n //= d; cnt += 1
            res.append((d, cnt))
        d += 1 if d == 2 else 2
    if n > 1: res.append((n, 1))  # Đừng quên phần dư!
    return res
```

---

# 4. BÀI TẬP THỰC HÀNH

<div class="brutal-card">
  <ol>
    <li><strong>[Cơ bản]</strong> Đếm số nguyên tố trong đoạn <code>[L, R]</code> (<code>R ≤ 10⁶</code>) với <code>Q ≤ 10⁵</code> truy vấn.</li>
    <li><strong>[Khá]</strong> Đếm số chia hết cho A hoặc B trong <code>[L, R]</code> (<code>L, R ≤ 10¹⁸</code>).</li>
    <li><strong>[Nâng cao]</strong> Tìm số <code>K</code> nhỏ nhất để <code>N × K</code> là số chính phương (<code>N ≤ 10¹²</code>).</li>
    <li><strong>[Nâng cao]</strong> Đếm số 0 tận cùng của <code>N!</code> với <code>N ≤ 10¹⁸</code>.</li>
  </ol>
</div>
