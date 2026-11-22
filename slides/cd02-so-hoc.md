---
theme: default
title: "CĐ 02: Số Học & Toán Học"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 02 • BUỔI 3–5</div>

# SỐ HỌC & TOÁN HỌC THI CHUYÊN

<div class="brutal-card">
  ƯCLN/BCNN • Đếm ước <code>O(√N)</code> • Sàng Eratosthenes • <u>Đồng dư & Lũy thừa</u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & KHỞI ĐỘNG

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào các em! Hôm nay thầy/cô cùng lớp chinh phục <u>Chuyên đề Số học</u>.</li>
    <li>Số học chiếm <u>30–40% số điểm</u> trong đề thi chuyên Tin cấp tỉnh!</li>
    <li><strong>Hỏi nhanh:</strong> Trong Python, hàm tìm ƯCLN có sẵn tên là gì?</li>
  </ul>
</div>

---

# 2. LEAD-IN: ĐẾM ƯỚC CỦA 10¹²

<div class="brutal-card brutal-card-cyan">
  <p><strong>Câu hỏi gợi mở:</strong> Nếu đề bắt đếm số ước của <code>N = 10¹²</code>:</p>
  <ul>
    <li>Duyệt <code>1 → N</code> mất <code>10¹²</code> bước → <strong>Chạy mất 5 ngày!</strong></li>
    <li>Làm sao để rút xuống chỉ còn <u>10⁶ bước</u>?</li>
  </ul>
</div>

---

# 3. PRESENTATION (Ý 1): ĐẾM ƯỚC TRONG O(√N)

<div class="brutal-card">
  <p>Các ước luôn đi thành cặp <code>(i, N // i)</code>. Chỉ cần duyệt <code>1 → math.isqrt(n)</code>.</p>
  <p><u>Bẫy:</u> Không dùng <code>int(math.sqrt(n))</code> vì sai số với số lớn!</p>
</div>

```python
import math
# Ví dụ: N = 36 -> cặp (1,36), (2,18), (3,12), (4,9), (6,6) -> 9 ước
def count_divisors(n: int) -> int:
    cnt = 0
    for i in range(1, math.isqrt(n) + 1):
        if n % i == 0:
            cnt += 1 if i * i == n else 2
    return cnt
```

---

# 3. PRESENTATION (Ý 2): SÀNG ERATOSTHENES

<div class="brutal-card brutal-card-lime">
  <p>Dùng khi cần tìm nhiều số nguyên tố <code>≤ N</code> (<code>N ≤ 10⁶</code>).</p>
  <p><u>Mẹo Python:</u> Dùng <code>bytearray</code> + slice nhanh gấp 10× vòng <code>for</code>!</p>
</div>

```python
def sieve(n: int) -> bytearray:
    is_prime = bytearray([1]) * (n + 1)
    is_prime[0] = is_prime[1] = 0
    for i in range(2, math.isqrt(n) + 1):
        if is_prime[i]:
            is_prime[i*i : n+1 : i] = bytearray(len(range(i*i, n+1, i)))
    return is_prime
```

---

# 3. PRESENTATION (Ý 3): PHÂN TÍCH TSNT & ĐỒNG DƯ

<div class="brutal-card">
  <p>Lũy thừa nhanh <code>aᵇ mod M</code> trong Python: dùng sẵn <u><code>pow(a, b, M)</code></u> (<code>O(log b)</code>).</p>
  <p><u>Ví dụ:</u> <code>pow(2, 1000000000, 10**9 + 7)</code> chạy tức thì!</p>
</div>

```python
def factorize(n: int):  # Ví dụ: 60 -> [(2, 2), (3, 1), (5, 1)]
    res, d = [], 2
    while d * d <= n:
        if n % d == 0:
            cnt = 0
            while n % d == 0: n //= d; cnt += 1
            res.append((d, cnt))
        d += 1 if d == 2 else 2
    if n > 1: res.append((n, 1))  # Đừng quên phần dư n > 1!
    return res
```

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Bài toán:</strong> Đếm số nguyên tố trong đoạn <code>[L, R]</code> (<code>R ≤ 10⁶</code>) với <code>Q ≤ 10⁵</code> truy vấn.</p>
  <ol>
    <li>Bước 1: Dùng <u>Sàng Eratosthenes</u> đánh dấu nguyên tố đến <code>10⁶</code>.</li>
    <li>Bước 2: Tạo <u>mảng cộng dồn</u> <code>pref[i]</code> đếm số nguyên tố <code>≤ i</code>.</li>
    <li>Bước 3: Trả lời mỗi truy vấn trong <code>O(1)</code>: <code>pref[R] - pref[L - 1]</code>.</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-pink">
  <p><strong>Thử thách (15 phút tự làm):</strong></p>
  <p>Cho <code>N ≤ 10¹²</code>. Tìm số nguyên dương <u><code>K</code> nhỏ nhất</u> để <code>N × K</code> là <strong>số chính phương</strong>.</p>
  <p><em>Ví dụ:</em> <code>N = 12 = 2² × 3¹</code> → Cần nhân thêm <code>K = 3</code> để thành <code>36 = 6²</code>.</p>
</div>

<p>👉 Giáo viên thu bài, gọi học sinh nêu quy luật <u>số mũ chẵn</u> và chữa code.</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Luôn dùng <code>math.isqrt(n)</code> thay cho <code>math.sqrt(n)</code>.</li>
    <li><u>Tóm tắt 2:</u> Sàng dùng <code>bytearray</code>; đồng dư lũy thừa dùng <code>pow(a, b, M)</code>.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Đếm số chia hết cho A hoặc B trong <code>[L, R]</code>; Đếm số 0 tận cùng của <code>N!</code>.
</div>
