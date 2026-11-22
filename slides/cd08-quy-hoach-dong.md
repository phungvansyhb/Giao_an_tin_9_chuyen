---
theme: default
title: "CĐ 08: Quy Hoạch Động (DP)"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 08 • BUỔI 20–23</div>

# QUY HOẠCH ĐỘNG (DYNAMIC PROGRAMMING)

<div class="brutal-card">
  <strong>3 BƯỚC VÀNG:</strong> Định nghĩa trạng thái <code>dp[...]</code> → Công thức truy hồi → Điều kiện cơ sở
</div>

---

# 1. DP 1 CHIỀU: ĐỔI TIỀN (COIN CHANGE)

<div class="brutal-card brutal-card-lime">
  <strong>ƯU TIÊN BOTTOM-UP (VÒNG LẶP):</strong> Trong Python, vòng lặp nhanh hơn và không lo tràn stack như đệ quy có nhớ!
</div>

```python
# Tìm số đồng xu ít nhất để tạo tổng S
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

---

# 2. DÃY CON TĂNG DÀI NHẤT (LIS)

| Cách tiếp cận | Độ phức tạp | Giới hạn `N` |
|---|---|---|
| DP cơ bản `dp[i] = max(dp[j] + 1)` | `O(N²)` | `N ≤ 2,000` |
| Nhị phân + `bisect_left` (mảng `tails`) | `O(N log N)` | `N ≤ 10⁵` |

```python
from bisect import bisect_left

def lis_nlogn(a: list[int]) -> int:
    tails = []
    for x in a:
        pos = bisect_left(tails, x)
        if pos == len(tails): tails.append(x)
        else: tails[pos] = x
    return len(tails)
```

---

# 3. CÁI TÚI KNAPSACK 0/1 (TỐI ƯU MẢNG 1D)

<div class="brutal-warn">
  BẪY KINH ĐIỂN: Knapsack 0/1 (mỗi vật chọn tối đa 1 lần) phải duyệt <code>w</code> <strong>NGƯỢC</strong> từ <code>W</code> về <code>wᵢ</code>!
  <br/>Duyệt xuôi sẽ biến thành Unbounded Knapsack (chọn vô hạn lần).
</div>

```python
def knapsack_01(weights: list[int], values: list[int], W: int) -> int:
    dp = [0] * (W + 1)
    for w_i, v_i in zip(weights, values):
        for w in range(W, w_i - 1, -1):
            if dp[w - w_i] + v_i > dp[w]:
                dp[w] = dp[w - w_i] + v_i
    return dp[W]
```

---

# 4. DP TRÊN LƯỚI & XÂU CON CHUNG (LCS)

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>DP TRÊN LƯỚI M × N</h3>
  <p><code>dp[i][j] = A[i][j] + max(dp[i-1][j], dp[i][j-1])</code></p>
</div>
<div class="brutal-card brutal-card-cyan">
  <h3>LCS (2 XÂU A, B)</h3>
  <p>Nếu <code>A[i] == B[j]</code>: <code>1 + dp[i-1][j-1]</code></p>
  <p>Ngược lại: <code>max(dp[i-1][j], dp[i][j-1])</code></p>
</div>
</div>

<div class="brutal-card">
  <h3>BÀI TẬP THỰC HÀNH</h3>
  <ol>
    <li><strong>[Cơ bản]</strong> Cầu thang N bậc; Knapsack 0/1 chuẩn.</li>
    <li><strong>[Khá]</strong> Chia mảng thành 2 tập có tổng bằng nhau; LCS hai xâu <code>≤ 1000</code>.</li>
    <li><strong>[Nâng cao]</strong> LIS với <code>N ≤ 10⁵</code>; Biến đổi xâu (Edit Distance).</li>
  </ol>
</div>
