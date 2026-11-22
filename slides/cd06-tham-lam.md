---
theme: default
title: "CĐ 06: Thuật Toán Tham Lam"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 06 • BUỔI 15–16</div>

# THUẬT TOÁN THAM LAM (GREEDY)

<div class="brutal-card">
  <strong>TƯ DUY:</strong> Chọn tối ưu cục bộ tại mỗi bước • Xếp lịch & Ghép cặp • Hàng đợi ưu tiên <code>heapq</code>
</div>

---

# 1. BÀI TOÁN KINH ĐIỂN: XẾP LỊCH PHÒNG HỌP

<div class="brutal-grid-2">
<div class="brutal-card brutal-card-pink">
  <span class="brutal-badge brutal-badge-red">SAI LẦM</span>
  <p>Chọn cuộc họp <strong>bắt đầu sớm nhất</strong> hoặc <strong>ngắn nhất</strong> → Dễ bị chặn nhiều cuộc họp khác!</p>
</div>
<div class="brutal-card brutal-card-lime">
  <span class="brutal-badge brutal-badge-lime">CHUẨN XÁC</span>
  <p>Sắp xếp tăng dần theo <strong>thời gian kết thúc</strong> <code>end</code> → Luôn để lại nhiều thời gian nhất cho tương lai.</p>
</div>
</div>

```python
def max_meetings(intervals: list[tuple[int, int]]) -> int:
    intervals.sort(key=lambda x: x[1])
    cnt, last_end = 0, -10**18
    for start, end in intervals:
        if start >= last_end:
            cnt += 1
            last_end = end
    return cnt
```

---

# 2. THAM LAM KẾT HỢP HÀNG ĐỢI ƯU TIÊN (HEAPQ)

<div class="brutal-card brutal-card-cyan">
  <strong>LƯU Ý PYTHON:</strong> <code>heapq</code> mặc định là <strong>Min-Heap</strong> (<code>O(log N)</code>). Cần Max-Heap → đẩy <code>-x</code> vào heap!
</div>

```python
import heapq

# Nối N sợi dây chi phí nhỏ nhất (Huffman)
def min_connect_cost(ropes: list[int]) -> int:
    heapq.heapify(ropes)
    total = 0
    while len(ropes) > 1:
        cost = heapq.heappop(ropes) + heapq.heappop(ropes)
        total += cost
        heapq.heappush(ropes, cost)
    return total
```

---

# 3. BÀI TẬP THỰC HÀNH

<div class="brutal-card">
  <ol>
    <li><strong>[Cơ bản]</strong> Mua tối đa đồ vật với ngân sách <code>S</code>; nối dây chi phí nhỏ nhất.</li>
    <li><strong>[Khá]</strong> Ghép cặp nam-nữ sao cho <code>|h₁ - h₂| ≤ K</code> nhiều cặp nhất.</li>
    <li><strong>[Khá]</strong> Lập lịch công việc có thời hạn <code>dᵢ</code> và lợi nhuận <code>pᵢ</code>.</li>
    <li><strong>[Nâng cao]</strong> Số phòng họp tối thiểu cần thiết để tổ chức toàn bộ N cuộc họp.</li>
  </ol>
</div>
