---
theme: default
title: "CĐ 01: Nền Tảng Python & Độ Phức Tạp"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 01 • BUỔI 1–2</div>

# NỀN TẢNG PYTHON THI CHUYÊN & ĐỘ PHỨC TẠP

<div class="brutal-card">
  <strong>MỤC TIÊU:</strong> Đồng bộ cú pháp Python • Thành thạo Fast I/O & File • Đánh giá Big-O để không bị TLE
</div>

---

# 1. CẤU TRÚC NHẬP / XUẤT CHUẨN (FAST I/O)

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>TẠI SAO KHÔNG DÙNG input()?</h3>
  <ul>
    <li><code>input()</code> chậm khi N ≥ 10<sup>4</sup> dòng.</li>
    <li>Input đề thi tỉnh có thể xuống dòng bất thường.</li>
    <li><strong>Giải pháp:</strong> <code>sys.stdin.read().split()</code></li>
  </ul>
</div>
<div class="brutal-card brutal-card-lime">
  <h3>THI BẰNG FILE (.INP / .OUT)</h3>
  <p>Nhiều Sở GD chấm file! Luôn sẵn sàng chuyển hướng:</p>
  <p><code>sys.stdin = open("BAI1.INP", "r")</code></p>
  <p><code>sys.stdout = open("BAI1.OUT", "w")</code></p>
</div>
</div>

```python
import sys

def solve():
    data = sys.stdin.read().split()
    if not data:
        return
    n = int(data[0])
    arr = list(map(int, data[1:n+1]))
    sys.stdout.write(str(sum(arr)) + "\n")

if __name__ == "__main__":
    solve()
```

---

# 2. ĐỘ PHỨC TẠP CHO PYTHON (GIỚI HẠN 1 GIÂY)

<div class="brutal-warn">
  CẢNH BÁO: Python chậm hơn C++ ~10–30 lần! An toàn ở ~2×10⁶ phép tính / giây.
</div>

| Giới hạn `N` | Độ phức tạp an toàn | Thuật toán tương ứng |
|---|---|---|
| `N ≤ 20` | `O(2ⁿ)` hoặc `O(N!)` | Quay lui, vét cạn |
| `N ≤ 500` | `O(N²)` | 2 vòng `for`, DP 2D |
| `N ≤ 5,000` | `O(N²)` (cẩn thận!) | Tốt nhất nên tối ưu `O(N log N)` |
| `N ≤ 10⁵` | `O(N log N)` / `O(N)` | Sort, Binary Search, DP 1D, BFS |
| `N ≤ 10⁶` | `O(N)` | Duyệt 1 vòng + Fast I/O |
| `N ≤ 10¹²` | `O(√N)` / `O(log N)` | Số học, Nhị phân |

---

# 3. VÍ DỤ: ĐẾM CẶP CÓ TỔNG BẰNG K

<div class="brutal-grid-2">
<div class="brutal-card brutal-card-pink">
  <span class="brutal-badge brutal-badge-red">TLE: O(N²)</span>
  <p>2 vòng lặp lồng nhau → N = 10⁵ mất 10¹⁰ phép tính → <strong>QUÁ GIỜ!</strong></p>
</div>
<div class="brutal-card brutal-card-cyan">
  <span class="brutal-badge brutal-badge-lime">AC: O(N)</span>
  <p>Dùng <code>dict</code> lưu tần suất các số đã đi qua ở phía trước.</p>
</div>
</div>

```python
def count_pairs(a: list[int], k: int) -> int:
    cnt = {}
    ans = 0
    for x in a:
        ans += cnt.get(k - x, 0)
        cnt[x] = cnt.get(x, 0) + 1
    return ans
```

---

# 4. BÀI TẬP THỰC HÀNH & BẪY HAY GẶP

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>BÀI TẬP PHÂN HÓA</h3>
  <ol>
    <li><strong>[Cơ bản]</strong> Đọc N số từ file, tính tổng số chẵn & đếm số âm.</li>
    <li><strong>[Khá]</strong> Tính tổng <code>1 + 2 + ... + N</code> với <code>N ≤ 10¹⁵</code> trong O(1).</li>
    <li><strong>[Nâng cao]</strong> Đếm bộ ba <code>(i &lt; j &lt; k)</code> có tổng chia hết cho 3 với <code>N ≤ 10⁵</code>.</li>
  </ol>
</div>
<div class="brutal-card brutal-card-yellow">
  <h3>BẪY PYTHON CẦN TRÁNH</h3>
  <ul>
    <li><code>list.pop(0)</code> / <code>insert(0, x)</code> → O(N)!</li>
    <li>Cộng chuỗi <code>s += ch</code> trong vòng lặp → dùng <code>"".join(res)</code>.</li>
    <li>Quên kiểm tra mảng rỗng hoặc <code>N = 1</code>.</li>
  </ul>
</div>
</div>
