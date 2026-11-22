---
theme: default
title: "CĐ 07: Đệ Quy, Quay Lui & Sinh"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 07 • BUỔI 17–19</div>

# ĐỆ QUY, QUAY LUI & NHÁNH CẬN

<div class="brutal-card">
  <strong>MỤC TIÊU:</strong> Giải quyết bài toán vét cạn thông minh (<code>N ≤ 20</code>) • Ăn trọn điểm Subtask 1–2
</div>

---

# 1. KHUÔN MẪU QUAY LUI (BACKTRACKING)

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>2 THÀNH PHẦN BẮT BUỘC</h3>
  <ol>
    <li><strong>Base case:</strong> Khi đủ cấu hình → xử lý &amp; <code>return</code>.</li>
    <li><strong>Recursive step:</strong> Thử giá trị → Đánh dấu → Gọi đệ quy → <strong>Trả trạng thái</strong>.</li>
  </ol>
</div>
<div class="brutal-warn">
  <h3>ĐỘ SÂU ĐỆ QUY PYTHON</h3>
  <p>Mặc định giới hạn là <strong>1000</strong>!</p>
  <p>Luôn thêm: <code>sys.setrecursionlimit(10**6)</code></p>
</div>
</div>

```python
def gen_binary(n: int):
    x = [0] * n
    def backtrack(i: int):
        if i == n:
            print("".join(map(str, x))); return
        for bit in (0, 1):
            x[i] = bit
            backtrack(i + 1)
    backtrack(0)
```

---

# 2. SINH HOÁN VỊ & BÀI TOÁN N QUÂN HẬU

<div class="brutal-card brutal-card-yellow">
  <strong>MẸO ĐÁNH DẤU ĐƯỜNG CHÉO:</strong> Đường chéo chính có <code>r - c = const</code>; Đường chéo phụ có <code>r + c = const</code>!
</div>

```python
def total_n_queens(n: int) -> int:
    col = [False] * n
    d1, d2 = [False] * (2 * n), [False] * (2 * n)
    ans = 0
    def backtrack(r: int):
        nonlocal ans
        if r == n: ans += 1; return
        for c in range(n):
            if not col[c] and not d1[r - c + n] and not d2[r + c]:
                col[c] = d1[r - c + n] = d2[r + c] = True
                backtrack(r + 1)
                col[c] = d1[r - c + n] = d2[r + c] = False
    backtrack(0)
    return ans
```

---

# 3. NHÁNH CẬN (BRANCH & BOUND) & BÀI TẬP

<div class="brutal-card brutal-card-cyan">
  <strong>CẮT TỈA:</strong> Nếu <code>cur_cost + lower_bound &gt;= best</code> → <code>return</code> ngay không đi tiếp nhánh vô ích!
</div>

<div class="brutal-card">
  <h3>BÀI TẬP PHÂN HÓA</h3>
  <ol>
    <li><strong>[Cơ bản]</strong> Liệt kê hoán vị của <code>N ≤ 8</code>; tổ hợp chập <code>K</code> của <code>N</code>.</li>
    <li><strong>[Khá]</strong> Chia <code>N ≤ 20</code> quả táo thành 2 nhóm chênh lệch nhỏ nhất.</li>
    <li><strong>[Nâng cao]</strong> Bài toán Người du lịch (TSP) <code>N ≤ 12</code> tối ưu bằng nhánh cận.</li>
  </ol>
</div>
