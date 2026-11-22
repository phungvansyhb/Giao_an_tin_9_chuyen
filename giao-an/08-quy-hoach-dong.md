# Chuyên Đề 8: Quy Hoạch Động Cơ Bản & Trung Bình (Buổi 20 – 23)

> **Mục tiêu chuyên đề**: Chuyên đề phân loại thí sinh đậu chuyên Tin. Học sinh nắm được 3 bước vàng: **Định nghĩa trạng thái `dp[...]` $\rightarrow$ Công thức truy hồi $\rightarrow$ Điều kiện cơ sở**.

---

## Buổi 20: Nhập Môn DP 1 Chiều (Fibonacci, Bậc Thang, Đổi Tiền)

### 1. Kiến thức trọng tâm
- Phân biệt Top-down (Đệ quy có nhớ) và Bottom-up (Vòng lặp — **ưu tiên trong Python** vì không tốn stack đệ quy).
- Bài toán Đếm số cách (Bậc thang, lát gạch) & Bài toán Tối ưu (Đổi tiền ít tờ nhất).

### 2. Ví dụ minh họa: Đổi tiền (Coin Change - ít đồng xu nhất)
```python
def min_coins(coins: list[int], S: int) -> int:
    INF = 10**9
    dp = [INF] * (S + 1)
    dp[0] = 0
    for x in range(1, S + 1):
        for c in coins:
            if x >= c and dp[x - c] + 1 < dp[x]:
                dp[x] = dp[x - c] + 1
    return dp[S] if dp[S] < INF else -1
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Cầu thang $N$ bậc, mỗi bước đi $1, 2$ hoặc $3$ bậc. Đếm số cách lên đỉnh.
2. **[Khá]** House Robber (Trộm nhà): Không chọn 2 phần tử kề nhau sao cho tổng lớn nhất.
3. **[Nâng cao]** Đếm số cách tạo tổng $S$ từ các mệnh giá xu (phân biệt hoán vị vs không phân biệt hoán vị).

---

## Buổi 21: Dãy Con Tăng Dài Nhất (LIS)

### 1. Kiến thức trọng tâm
- Cách 1 ($O(N^2)$): `dp[i] = 1 + max(dp[j])` với $j < i, a[j] < a[i]$.
- Cách 2 ($O(N \log N)$): Kết hợp `bisect_left` duy trì mảng `tails` (dùng cho $N \le 10^5$).

### 2. Ví dụ minh họa: LIS $O(N \log N)$ bằng `bisect`
```python
from bisect import bisect_left

def lis_nlogn(a: list[int]) -> int:
    tails = []
    for x in a:
        pos = bisect_left(tails, x)
        if pos == len(tails):
            tails.append(x)
        else:
            tails[pos] = x
    return len(tails)
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Tìm độ dài LIS với $N \le 1000$ và truy vết dãy con.
2. **[Khá]** Dãy con Bitonic dài nhất (tăng rồi giảm).
3. **[Nâng cao]** Tìm LIS với $N \le 10^5$; bài toán xếp các hộp chữ nhật lồng nhau.

---

## Buổi 22: Bài Toán Cái Túi (Knapsack 0/1) & Tổng Tập Con

### 1. Kiến thức trọng tâm
- Mỗi đồ vật chọn hoặc không chọn: `dp[i][w] = max(dp[i-1][w], dp[i-1][w - w_i] + v_i)`.
- **Tối ưu bộ nhớ 1 chiều** (rất quan trọng trong Python để tránh MLE/TLE): Duyệt $w$ **ngược** từ $W$ về $w_i$!

### 2. Ví dụ minh họa: Knapsack 0/1 tối ưu mảng 1D
```python
def knapsack_01(weights: list[int], values: list[int], W: int) -> int:
    dp = [0] * (W + 1)
    for w_i, v_i in zip(weights, values):
        for w in range(W, w_i - 1, -1):
            if dp[w - w_i] + v_i > dp[w]:
                dp[w] = dp[w - w_i] + v_i
    return dp[W]
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Knapsack 0/1 chuẩn ($N \le 100, W \le 10^4$).
2. **[Khá]** Chia mảng thành 2 tập con có tổng bằng nhau (Subset Sum / Partition Equal Subset Sum).
3. **[Nâng cao]** Cái túi có số lượng vô hạn (Unbounded Knapsack — duyệt $w$ xuôi).

---

## Buổi 23: Quy Hoạch Động Trên Lưới & Xâu Con Chung Dài Nhất (LCS)

### 1. Kiến thức trọng tâm
- DP trên lưới $M \times N$: đếm đường đi, tìm đường đi tổng lớn nhất từ $(1,1)$ tới $(M,N)$ chỉ đi xuống/phải.
- **LCS (Longest Common Subsequence)**: `dp[i][j]` là độ dài xâu con chung dài nhất của `A[:i]` và `B[:j]`.

### 2. Bài tập phân hóa
1. **[Cơ bản]** Tìm đường đi có tổng lớn nhất trên lưới $M \times N$ (chỉ đi xuống hoặc sang phải).
2. **[Khá]** Tìm độ dài Xâu con chung dài nhất (LCS) của 2 xâu $A, B$ ($|A|, |B| \le 1000$).
3. **[Nâng cao]** Biến đổi xâu (Edit Distance): số phép thêm/xóa/sửa ít nhất biến $A$ thành $B$.

### 4. Bẫy hay gặp
- Trong Knapsack 0/1 mảng 1D, duyệt $w$ **xuôi** thay vì **ngược** làm một vật bị chọn nhiều lần!
- Quên khởi tạo `dp[0][...]` hoặc lấy mod ở mỗi bước cộng trong bài toán đếm số cách.
