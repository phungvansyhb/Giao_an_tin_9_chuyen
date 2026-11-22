---
theme: default
title: "CĐ 05: Sắp Xếp & Tìm Kiếm Nhị Phân"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 05 • BUỔI 12–14</div>

# SẮP XẾP & TÌM KIẾM NHỊ PHÂN

<div class="brutal-card">
  <strong>TRỌNG TÂM:</strong> Sắp xếp tùy biến <code>key</code> • Thư viện <code>bisect</code> • <strong>Binary Search on Answer</strong>
</div>

---

# 1. SẮP XẾP TÙY BIẾN (TIMSORT O(N log N))

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>NHIỀU TIÊU CHÍ BẰNG TUPLE</h3>
  <p><code>a.sort(key=lambda x: (-x[0], x[1]))</code></p>
  <p>Điểm giảm dần, nếu bằng thì tên tăng dần.</p>
</div>
<div class="brutal-card brutal-card-yellow">
  <h3>SO SÁNH TÙY BIẾN (cmp_to_key)</h3>
  <p>Dùng khi tiêu chí phụ thuộc 2 phần tử ghép với nhau (VD: ghép số lớn nhất).</p>
</div>
</div>

```python
from functools import cmp_to_key

def largest_number(nums: list[int]) -> str:
    strs = list(map(str, nums))
    strs.sort(key=cmp_to_key(lambda a, b: -1 if a + b > b + a else (1 if a + b < b + a else 0)))
    res = "".join(strs)
    return "0" if res[0] == "0" else res
```

---

# 2. TÌM KIẾM NHỊ PHÂN & BISECT

<div class="brutal-card brutal-card-cyan">
  <strong>ĐIỀU KIỆN TIÊN QUYẾT:</strong> Mảng phải <strong>ĐÃ SẮP XẾP</strong>! Độ phức tạp: <code>O(log N)</code>.
</div>

| Hàm `bisect` | Ý nghĩa |
|---|---|
| `bisect_left(a, x)` | Vị trí đầu tiên có `a[i] >= x` (`lower_bound`) |
| `bisect_right(a, x)` | Vị trí đầu tiên có `a[i] > x` (`upper_bound`) |
| Đếm số lượng `x` | `bisect_right(a, x) - bisect_left(a, x)` |

---

# 3. TÌM KIẾM NHỊ PHÂN TRÊN ĐÁP ÁN (BS ON ANSWER)

<div class="brutal-card brutal-card-lime">
  <strong>DẤU HIỆU:</strong> *"Tìm giá trị NHỎ NHẤT của LỚN NHẤT"* hoặc *"LỚN NHẤT của NHỎ NHẤT"* + hàm <code>check(mid)</code> có tính đơn điệu!
</div>

```python
# Chia mảng thành <= K đoạn sao cho tổng đoạn lớn nhất là nhỏ nhất
def solve_split(a: list[int], k: int) -> int:
    def check(limit: int) -> bool:
        parts, cur = 1, 0
        for x in a:
            if cur + x > limit:
                parts += 1; cur = x
            else:
                cur += x
        return parts <= k

    l, r = max(a), sum(a)
    ans = r
    while l <= r:
        mid = (l + r) // 2
        if check(mid): ans = mid; r = mid - 1
        else: l = mid + 1
    return ans
```

---

# 4. BÀI TẬP THỰC HÀNH & BẪY HAY GẶP

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>BÀI TẬP</h3>
  <ol>
    <li><strong>[Cơ bản]</strong> Đếm phần tử trong <code>[L, R]</code> với Q truy vấn.</li>
    <li><strong>[Khá]</strong> Chặt gỗ EKO lấy ít nhất M mét gỗ.</li>
    <li><strong>[Nâng cao]</strong> Xếp bò vào chuồng (Aggressive Cows).</li>
  </ol>
</div>
<div class="brutal-warn">
  <h3>BẪY HAY GẶP</h3>
  <ul>
    <li>Lặp vô tận khi cập nhật <code>l = mid</code> trong <code>while l &lt;= r</code>.</li>
    <li>Cận <code>l, r</code> ban đầu quá hẹp (quên <code>r = 10¹⁸</code>).</li>
  </ul>
</div>
</div>
