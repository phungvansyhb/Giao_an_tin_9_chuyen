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
  Tối ưu cục bộ • Xếp lịch & Ghép cặp • <u>Hàng đợi ưu tiên <code>heapq</code></u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & KHỞI ĐỘNG

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào cả lớp! Hôm nay thầy/cô cùng các em học về <u>Thuật toán Tham lam</u>.</li>
    <li><strong>Hỏi nhanh:</strong> Khi đổi 180k thành ít tờ tiền nhất (100k, 50k, 20k, 10k), em chọn tờ nào trước?</li>
  </ul>
</div>

---

# 2. LEAD-IN: KHI NÀO "THAM" LÀ ĐÚNG, KHI NÀO SAI?

<div class="brutal-card brutal-card-cyan">
  <p><strong>Ví dụ phản chứng:</strong> Nếu hệ tiền chỉ có mệnh giá <code>{1, 3, 4}</code> và cần đổi <strong>6</strong>:</p>
  <ul>
    <li>Tham lam (chọn lớn nhất): <code>4 + 1 + 1</code> → <u>3 tờ (SAI!)</u></li>
    <li>Tối ưu thật sự: <code>3 + 3</code> → <u>2 tờ (ĐÚNG!)</u></li>
  </ul>
</div>

<p>👉 Tham lam chỉ đúng khi <u>chứng minh được tính chất chọn tối ưu</u>!</p>

---

# 3. PRESENTATION (Ý 1): BÀI TOÁN XẾP LỊCH PHÒNG HỌP

<div class="brutal-card">
  <p>Chọn nhiều cuộc họp nhất không giao nhau. <u>Quy tắc vàng:</u> Sắp xếp tăng dần theo <strong>thời gian kết thúc</strong> <code>end</code>!</p>
  <p><strong>Ví dụ:</strong> <code>[(1,4), (2,3), (3,5)]</code> → Chọn <code>(2,3)</code> rồi <code>(3,5)</code> → <u>2 cuộc họp</u>.</p>
</div>

```python
def max_meetings(intervals: list[tuple[int, int]]) -> int:
    intervals.sort(key=lambda x: x[1])
    cnt, last_end = 0, -10**18
    for s, e in intervals:
        if s >= last_end:
            cnt += 1; last_end = e
    return cnt
```

---

# 3. PRESENTATION (Ý 2): THAM LAM VỚI HEAPQ

<div class="brutal-card brutal-card-lime">
  <p><code>heapq</code> trong Python là <u>Min-Heap</u> (lấy min trong <code>O(log N)</code>).</p>
  <p><strong>Ví dụ:</strong> Nối dây <code>[4, 3, 2, 6]</code> → Nối <code>2+3=5</code>, <code>4+5=9</code>, <code>6+9=15</code> → Tổng <u>29</u>.</p>
</div>

```python
import heapq

def min_connect(ropes: list[int]) -> int:
    heapq.heapify(ropes)
    total = 0
    while len(ropes) > 1:
        c = heapq.heappop(ropes) + heapq.heappop(ropes)
        total += c
        heapq.heappush(ropes, c)
    return total
```

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Bài toán:</strong> Có <code>N</code> bạn nam và <code>M</code> bạn nữ. Ghép tối đa số cặp sao cho <u><code>|h_nam - h_nu| ≤ K</code></u>.</p>
  <ol>
    <li>Bước 1: Sắp xếp tăng dần cả 2 mảng chiều cao.</li>
    <li>Bước 2: Dùng <u>2 con trỏ <code>i, j</code></u> ghép bạn thấp nhất với bạn thấp nhất phù hợp!</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-pink">
  <p><strong>Thử thách (15 phút tự làm):</strong></p>
  <p>Cho <code>N ≤ 10⁵</code> cuộc họp <code>(start, end)</code>. Tính <u>số phòng họp tối thiểu</u> cần để tổ chức hết tất cả cuộc họp.</p>
</div>

<p>👉 Giáo viên gợi ý dùng <u>Min-Heap lưu thời gian kết thúc</u> của các phòng đang dùng và chữa bài.</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Xếp lịch luôn sort theo thời gian <strong>kết thúc</strong>.</li>
    <li><u>Tóm tắt 2:</u> Cần lấy min/max liên tục sau khi cập nhật → dùng <code>heapq</code>.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Phủ đoạn <code>[0, L]</code> bằng ít đoạn nhất; Lập lịch công việc có deadline &amp; lợi nhuận.
</div>
