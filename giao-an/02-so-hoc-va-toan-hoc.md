# Chuyên Đề 2: Số Học & Toán Học (Buổi 3 – 5)

> **Mục tiêu chuyên đề**: Nắm chắc các thuật toán số học kinh điển chiếm 30–40% điểm trong đề thi chuyên Tin cấp tỉnh (thường là Bài 1 hoặc Bài 2).

---

## Buổi 3: ƯCLN, BCNN, Tính Chia Hết & Đếm Ước

### 1. Kiến thức trọng tâm
- Thuật toán Euclid: $\gcd(a, b) = \gcd(b, a \bmod b)$ — độ phức tạp $O(\log(\min(a, b)))$. Trong Python có sẵn `math.gcd(a, b)` và `math.lcm(a, b)` (từ Python 3.9+).
- Tính chất: $a \cdot b = \gcd(a, b) \cdot \text{lcm}(a, b)$.
- Đếm ước & Tổng ước của $N$ trong $O(\sqrt{N})$: duyệt $i$ từ $1$ đến $\lfloor\sqrt{N}\rfloor$.

### 2. Ví dụ minh họa: Đếm số lượng ước và kiểm tra số hoàn hảo
```python
import math

def count_and_sum_divisors(n: int):
    cnt = 0
    total = 0
    limit = math.isqrt(n)
    for i in range(1, limit + 1):
        if n % i == 0:
            cnt += 1
            total += i
            if i != n // i:
                cnt += 1
                total += n // i
    return cnt, total
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Rút gọn phân số $A/B$ và tìm BCNN của $N$ số.
2. **[Khá]** Đếm số lượng số chia hết cho $A$ hoặc $B$ trong đoạn $[L, R]$ với $L, R \le 10^{18}$ (Công thức bao hàm - loại trừ).
3. **[Nâng cao]** Cho $N \le 10^5$ số nguyên dương $a_i \le 10^6$. Tìm cặp $(i, j)$ khác nhau có $\gcd(a_i, a_j)$ lớn nhất.

---

## Buổi 4: Số Nguyên Tố & Sàng Eratosthenes

### 1. Kiến thức trọng tâm
- Kiểm tra 1 số nguyên tố $N \le 10^{12}$ trong $O(\sqrt{N})$ (tối ưu bước nhảy $6k \pm 1$).
- **Sàng Eratosthenes** tìm tất cả số nguyên tố $\le N$ ($N \le 10^6$) trong $O(N \log \log N)$.
  - Mẹo Python: Dùng `bytearray([1]) * (n + 1)` và slice assignment `is_prime[i*i : n+1 : i] = bytearray(len(...))` nhanh gấp 5–10 lần vòng `for` thường!

### 2. Ví dụ minh họa: Sàng Eratosthenes tối ưu cho Python
```python
import math

def sieve(n: int):
    if n < 2:
        return bytearray(n + 1)
    is_prime = bytearray([1]) * (n + 1)
    is_prime[0] = is_prime[1] = 0
    for i in range(2, math.isqrt(n) + 1):
        if is_prime[i]:
            # Gán 0 cho toàn bộ bội từ i*i trở đi
            is_prime[i * i : n + 1 : i] = bytearray(len(range(i * i, n + 1, i)))
    return is_prime
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Đếm số lượng số nguyên tố trong đoạn $[L, R]$ ($1 \le L \le R \le 10^6$) với $Q \le 10^5$ truy vấn (kết hợp mảng cộng dồn).
2. **[Khá]** Tìm số "siêu nguyên tố" (cắt chữ số bên phải đi vẫn là số nguyên tố) $\le N$.
3. **[Nâng cao]** Sàng trên đoạn $[L, R]$ với $R - L \le 10^6$ nhưng $L, R \le 10^{12}$ (Segmented Sieve).

---

## Buổi 5: Phân Tích Thừa Số Nguyên Tố, Đồng Dư & Lũy Thừa Nhị Phân

### 1. Kiến thức trọng tâm
- Phân tích thừa số nguyên tố $N$ trong $O(\sqrt{N})$ và bằng **SPF (Smallest Prime Factor)** khi có nhiều truy vấn ($O(\log N)$ mỗi số).
- Số lượng ước từ phân tích $N = p_1^{e_1} p_2^{e_2} \dots p_k^{e_k}$ là $(e_1+1)(e_2+1)\dots(e_k+1)$.
- **Phép toán đồng dư**:
  - $(a + b) \bmod M = ((a \bmod M) + (b \bmod M)) \bmod M$
  - $(a \cdot b) \bmod M = ((a \bmod M) \cdot (b \bmod M)) \bmod M$
- **Lũy thừa nhị phân**: Tính $a^b \bmod M$ trong $O(\log b)$ — trong Python có sẵn `pow(a, b, M)` viết bằng C cực nhanh, nhưng học sinh cần hiểu bản chất chia để trị.

### 2. Ví dụ minh họa: Tính $a^b \bmod 10^9+7$ & Phân tích TSNT
```python
def bin_pow(a: int, b: int, mod: int) -> int:
    res = 1
    a %= mod
    while b > 0:
        if b & 1:
            res = (res * a) % mod
        a = (a * a) % mod
        b >>= 1
    return res

def factorize(n: int):
    factors = []
    d = 2
    while d * d <= n:
        if n % d == 0:
            cnt = 0
            while n % d == 0:
                n //= d
                cnt += 1
            factors.append((d, cnt))
        d += 1 if d == 2 else 2
    if n > 1:
        factors.append((n, 1))
    return factors
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Tìm chữ số tận cùng của $A^B$ ($A, B \le 10^{18}$).
2. **[Khá]** Tìm số nguyên dương nhỏ nhất $K$ để $N \cdot K$ là số chính phương ($N \le 10^{12}$).
3. **[Nâng cao]** Đếm số lượng số $0$ tận cùng của $N!$ ($N \le 10^{18}$) — công thức Legendre.

### 4. Bẫy hay gặp
- Quên xử lý phần dư `n > 1` sau vòng `while d * d <= n` khi phân tích TSNT.
- Dùng `int(math.sqrt(n))` với số lớn $N \approx 10^{16}$ bị sai số dấu phẩy động $\rightarrow$ luôn dùng `math.isqrt(n)` hoặc `i * i <= n`.
