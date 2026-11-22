# Chuyên Đề 3: Mảng, Prefix Sum, Hai Con Trỏ & Cửa Sổ Trượt (Buổi 6 – 8)

> **Mục tiêu chuyên đề**: Xử lý các bài toán truy vấn đoạn con, dãy con liên tiếp trong $O(N)$ thay vì $O(N^2)$.

---

## Buổi 6: Mảng Đánh Dấu & Mảng Cộng Dồn (Prefix Sum 1D / 2D)

### 1. Kiến thức trọng tâm
- **Mảng cộng dồn 1D**: $P[i] = P[i-1] + A[i]$ ($P[0] = 0$). Tổng đoạn $[L, R]$ là $P[R] - P[L-1]$ trong $O(1)$.
- **Mảng hiệu (Difference Array)**: Tăng tất cả phần tử đoạn $[L, R]$ lên $V$ trong $O(1)$: `diff[L] += V`, `diff[R+1] -= V`, cuối cùng tính mảng cộng dồn.
- **Mảng cộng dồn 2D**:
  $$P[i][j] = A[i][j] + P[i-1][j] + P[i][j-1] - P[i-1][j-1]$$

### 2. Ví dụ minh họa: Truy vấn tổng đoạn & Mảng hiệu
```python
import sys

def solve():
    data = sys.stdin.read().split()
    n, q = int(data[0]), int(data[1])
    a = list(map(int, data[2:2+n]))
    pref = [0] * (n + 1)
    for i in range(n):
        pref[i + 1] = pref[i] + a[i]
    out = []
    idx = 2 + n
    for _ in range(q):
        l, r = int(data[idx]), int(data[idx + 1])
        idx += 2
        out.append(str(pref[r] - pref[l - 1]))
    sys.stdout.write("\n".join(out))
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Cho mảng $N \le 10^5$ và $Q \le 10^5$ truy vấn tính tổng đoạn $[L, R]$.
2. **[Khá]** Có $Q \le 10^5$ thao tác cộng $V$ vào đoạn $[L, R]$. In ra mảng sau tất cả thao tác.
3. **[Nâng cao]** Đếm số đoạn con liên tiếp có tổng chia hết cho $K$ ($N \le 10^5$) — Prefix Sum kết hợp đếm số dư.

---

## Buổi 7: Kỹ Thuật Hai Con Trỏ (Two Pointers)

### 1. Kiến thức trọng tâm
- Ý tưởng: Dùng 2 chỉ số `l`, `r` di chuyển đơn điệu (chỉ tăng, không lùi) để giảm $O(N^2)$ xuống $O(N)$.
- Hai mô hình chính:
  1. **Cùng chiều**: Tìm đoạn con liên tiếp dài nhất/ngắn nhất thỏa mãn điều kiện (với mảng số không âm).
  2. **Ngược chiều**: `l = 0, r = n - 1` trên mảng **đã sắp xếp** (tìm cặp có tổng bằng $K$, tổng gần $K$ nhất).

### 2. Ví dụ minh họa: Đoạn con dài nhất có tổng $\le S$ ($a_i \ge 0$)
```python
def longest_subarray_le_s(a: list[int], s: int) -> int:
    l = 0
    cur_sum = 0
    best = 0
    for r, val in enumerate(a):
        cur_sum += val
        while cur_sum > s and l <= r:
            cur_sum -= a[l]
            l += 1
        best = max(best, r - l + 1)
    return best
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Trộn 2 mảng đã sắp xếp thành 1 mảng sắp xếp trong $O(N + M)$.
2. **[Khá]** Đếm số đoạn con có tổng $\le S$ (với $a_i > 0$).
3. **[Nâng cao]** Cho 3 mảng đã sắp xếp $A, B, C$. Tìm bộ $(a, b, c)$ sao cho $\max(a,b,c) - \min(a,b,c)$ nhỏ nhất.

---

## Buổi 8: Cửa Sổ Trượt (Sliding Window) & Kadane

### 1. Kiến thức trọng tâm
- **Cửa sổ trượt kích thước cố định $K$**: Duy trì trạng thái của đúng $K$ phần tử liên tiếp khi dịch chuyển từ trái sang phải.
- **Thuật toán Kadane**: Tìm đoạn con liên tiếp có tổng lớn nhất trong $O(N)$ (hoạt động cả khi có số âm!).

### 2. Ví dụ minh họa: Thuật toán Kadane
```python
def max_subarray_sum(a: list[int]) -> int:
    cur = best = a[0]
    for x in a[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Tìm đoạn con dài $K$ có tổng lớn nhất.
2. **[Khá]** Đếm số đoạn con dài $K$ chứa toàn bộ các số phân biệt.
3. **[Nâng cao]** Tìm đoạn con có độ dài $\ge K$ có trung bình cộng lớn nhất (hoặc tổng lớn nhất dùng Prefix Sum + min prefix).

### 4. Bẫy hay gặp
- Áp dụng Two Pointers cho bài toán tổng $\le S$ khi mảng có **số âm** (tính đơn điệu bị phá vỡ!).
- Quên khởi tạo `best = a[0]` trong Kadane khiến sai khi toàn mảng là số âm.
