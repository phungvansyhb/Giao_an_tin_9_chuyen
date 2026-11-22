---
theme: default
title: "CĐ 08: Quy Hoạch Động (DP)"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 08 • BUỔI 20–23</div>

# QUY HOẠCH ĐỘNG (DP)

<div class="brutal-card">
  3 bước vàng: <u>Trạng thái</u> → <u>Công thức truy hồi</u> → <u>Cơ sở</u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & KHỞI ĐỘNG

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào cả lớp! Hôm nay là chuyên đề quan trọng nhất để <u>đậu Chuyên Tin</u>: <strong>Quy hoạch động</strong>.</li>
    <li><strong>Hỏi nhanh:</strong> Tính số Fibonacci thứ 50 bằng đệ quy thường mất bao lâu?</li>
  </ul>
</div>

---

# 2. LEAD-IN: ĐỪNG TÍNH LẠI ĐIỀU ĐÃ BIẾT!

<div class="brutal-card brutal-card-cyan">
  <p>Đệ quy thường tính lại <code>F(3), F(4)</code> hàng triệu lần!</p>
  <p>👉 <strong>Quy hoạch động:</strong> Lưu kết quả các bài toán con vào mảng <code>dp[]</code> để <u>mỗi trạng thái chỉ tính đúng 1 lần</u>!</p>
</div>

---

# 3. PRESENTATION (Ý 1): DP 1D — BÀI TOÁN ĐỔI TIỀN

<div class="brutal-card">
  <p><u>Trạng thái:</u> <code>dp[x]</code> = số đồng xu ít nhất tạo tổng <code>x</code>.</p>
  <p><strong>Ví dụ:</strong> Xu <code>[1, 3, 4]</code>, <code>S = 6</code> → <code>dp[6] = 2</code> (gồm <code>3 + 3</code>).</p>
</div>

```python
def min_coins(coins: list[int], S: int) -> int:
    dp = [10**9] * (S + 1)
    dp[0] = 0
    for x in range(1, S + 1):
        for c in coins:
            if x >= c: dp[x] = min(dp[x], dp[x - c] + 1)
    return dp[S] if dp[S] < 10**9 else -1
```

---

# 3. PRESENTATION (Ý 2): DÃY CON TĂNG DÀI NHẤT (LIS)

<div class="brutal-card brutal-card-lime">
  <p><strong>Ví dụ:</strong> <code>[10, 9, 2, 5, 3, 7, 101]</code> → LIS là <code>[2, 3, 7, 101]</code> (độ dài <u>4</u>).</p>
  <p>Với <code>N ≤ 10⁵</code>: dùng <code>bisect_left</code> để đạt <u><code>O(N log N)</code></u>.</p>
</div>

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

# 3. PRESENTATION (Ý 3): CÁI TÚI KNAPSACK 0/1

<div class="brutal-warn">
  <u>BẪY KINH ĐIỂN:</u> Tối ưu mảng 1D cho Knapsack 0/1 phải duyệt <code>w</code> <strong>NGƯỢC</strong> từ <code>W</code> về <code>wᵢ</code> để mỗi vật chỉ chọn 1 lần!
</div>

```python
# Ví dụ: weights=[2,3,4], values=[3,4,5], W=5 -> Max value = 7 (2+3)
def knapsack_01(weights: list[int], values: list[int], W: int) -> int:
    dp = [0] * (W + 1)
    for w_i, v_i in zip(weights, values):
        for w in range(W, w_i - 1, -1):
            dp[w] = max(dp[w], dp[w - w_i] + v_i)
    return dp[W]
```

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Bài toán:</strong> Cầu thang có <code>N</code> bậc, mỗi bước đi 1, 2 hoặc 3 bậc. Đếm <u>số cách lên đỉnh</u>.</p>
  <ol>
    <li>Bước 1: <code>dp[0] = 1</code>, <code>dp[1] = 1</code>, <code>dp[2] = 2</code>.</li>
    <li>Bước 2: Truy hồi <code>dp[i] = dp[i-1] + dp[i-2] + dp[i-3]</code>.</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-pink">
  <p><strong>Thử thách (20 phút tự làm):</strong></p>
  <p>Cho mảng <code>N ≤ 100</code> số nguyên dương. Kiểm tra xem có thể <u>chia mảng thành 2 tập con có tổng bằng nhau</u> không?</p>
  <p><em>Ví dụ:</em> <code>[1, 5, 11, 5]</code> → <code>True</code> (<code>[1, 5, 5]</code> và <code>[11]</code>).</p>
</div>

<p>👉 Giáo viên hướng dẫn quy về <u>Subset Sum với tổng <code>S // 2</code></u> và chữa bài.</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Luôn ưu tiên viết Bottom-up (vòng <code>for</code>) trong Python.</li>
    <li><u>Tóm tắt 2:</u> Nhớ duyệt ngược <code>w</code> trong Knapsack 0/1 và dùng <code>bisect</code> cho LIS.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Xâu con chung dài nhất (LCS); Đường đi tổng lớn nhất trên lưới <code>M × N</code>.
</div>
