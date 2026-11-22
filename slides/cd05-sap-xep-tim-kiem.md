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
  <code>sort(key=...)</code> • Thư viện <code>bisect</code> • <u>Binary Search on Answer</u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & KHỞI ĐỘNG

<div class="brutal-card brutal-card-lime">
  <ul>
    <li>Chào cả lớp! Hôm nay ta học kỹ thuật ăn điểm câu 3–4 đề chuyên: <u>Tìm kiếm nhị phân</u>.</li>
    <li><strong>Trò chơi đoán số:</strong> Đoán 1 số từ 1 đến 1,000,000 chỉ mất tối đa <u>bao nhiêu lần hỏi</u>?</li>
  </ul>
</div>

---

# 2. LEAD-IN: TỪ TÌM SỐ ĐẾN TÌM ĐÁP ÁN

<div class="brutal-card brutal-card-lime">
  <p>Đoán số từ 1 đến 10⁶ chỉ mất <strong>20 lần hỏi</strong> (<code>log₂(10⁶) ≈ 20</code>).</p>
  <p>👉 Ý tưởng: Nếu ta <u>đoán được đáp án</u> và kiểm tra xem đáp án đó có hợp lệ không → Ta tìm được đáp án tối ưu trong <code>O(N log(Range))</code>!</p>
</div>

---

# 3. PRESENTATION (Ý 1): SẮP XẾP TÙY BIẾN (KEY)

<div class="brutal-card">
  <p>Python dùng Timsort <code>O(N log N)</code>. Có thể sắp xếp nhiều tiêu chí bằng <u><code>tuple</code></u>.</p>
  <p><strong>Ví dụ:</strong> Xếp điểm giảm dần, bằng điểm thì tên tăng dần:</p>
</div>

```python {1-3|2|3|all}
students = [(9, "Binh"), (10, "An"), (9, "Anh")]
students.sort(key=lambda x: (-x[0], x[1]))
# Kết quả: [(10, 'An'), (9, 'Anh'), (9, 'Binh')]
```

---

# 3. PRESENTATION (Ý 2): THƯ VIỆN BISECT (O(log N))

<div class="brutal-card brutal-card-lime">
  <p><u>Điều kiện bắt buộc:</u> Mảng phải <strong>đã sắp xếp</strong>!</p>
  <ul>
    <li><code>bisect_left(a, x)</code>: Vị trí đầu tiên <code>≥ x</code>.</li>
    <li><code>bisect_right(a, x)</code>: Vị trí đầu tiên <code>&gt; x</code>.</li>
  </ul>
</div>

```python {1-4|2|4|all}
from bisect import bisect_left, bisect_right
a = [1, 2, 2, 2, 5]
# Đếm số lần xuất hiện của số 2:
count_2 = bisect_right(a, 2) - bisect_left(a, 2)  # 4 - 1 = 3
```

---

# 3. PRESENTATION (ANIMATION Ý 2): BISECT_LEFT(A, 2)

<p>Tìm vị trí đầu tiên <code>≥ 2</code> trong <code>a = [1, 2, 2, 2, 5]</code> (<code>l = 0, r = 5</code>):</p>

<div class="brutal-trace">
  <div v-click class="brutal-step">Bước 1: l=0, r=5 → mid = 2 → a[2] = 2 ≥ 2 → thu hẹp r = 2</div>
  <div v-click class="brutal-step">Bước 2: l=0, r=2 → mid = 1 → a[1] = 2 ≥ 2 → thu hẹp r = 1</div>
  <div v-click class="brutal-step">Bước 3: l=0, r=1 → mid = 0 → a[0] = 1 &lt; 2 → tăng l = 1</div>
  <div v-click class="brutal-step brutal-step-lime">l == r == 1 → Dừng! bisect_left(a, 2) = 1 (tương tự bisect_right = 4)</div>
</div>

---

# 3. PRESENTATION (Ý 3): TÌM KIẾM NHỊ PHÂN TRÊN ĐÁP ÁN

<div class="brutal-card">
  <p><u>Dấu hiệu:</u> Đề hỏi <em>"Nhỏ nhất của lớn nhất"</em> hoặc <em>"Lớn nhất của nhỏ nhất"</em>.</p>
  <p><strong>Ví dụ:</strong> Chia <code>[7, 2, 5, 10, 8]</code> thành <code>K = 2</code> đoạn để tổng đoạn lớn nhất nhỏ nhất.</p>
</div>

```python {1-7|1-2|3-4|5-6|all}
l, r = max(a), sum(a)
ans = r
while l <= r:
    mid = (l + r) // 2
    if check(mid): ans = mid; r = mid - 1
    else: l = mid + 1
```

---

# 3. PRESENTATION (ANIMATION Ý 3): CHIA MẢNG K = 2

<p>Chạy BS on Answer với <code>a = [7, 2, 5, 10, 8]</code> (<code>l = 10, r = 32</code>):</p>

<div class="brutal-trace">
  <div v-click class="brutal-step">mid = 21 → chia [7,2,5] | [10,8] (2 đoạn ≤ 2) → True! ans=21, r=20</div>
  <div v-click class="brutal-step">mid = 15 → chia [7,2,5] | [10] | [8] (3 đoạn &gt; 2) → False! l=16</div>
  <div v-click class="brutal-step">mid = 18 → chia [7,2,5] | [10,8] (2 đoạn ≤ 2) → True! ans=18, r=17</div>
  <div v-click class="brutal-step brutal-step-lime">mid = 16, 17 → đều False → Dừng! KẾT QUẢ: ans = 18</div>
</div>

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-lime">
  <p><strong>Bài toán (Chặt gỗ EKO):</strong> Có <code>N ≤ 10⁵</code> cây cao <code>hᵢ</code>. Đặt lưỡi cưa ở độ cao <code>H</code> để thu ít nhất <code>M</code> mét gỗ. Tìm <u><code>H</code> lớn nhất</u>.</p>
  <ol>
    <li>Bước 1: Khoảng tìm kiếm <code>l = 0, r = max(h)</code>.</li>
    <li>Bước 2: Viết hàm <code>check(H)</code> tính tổng <code>max(0, hᵢ - H) &gt;= M</code>.</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-lime">
  <p><strong>Thử thách (15 phút tự làm):</strong></p>
  <p>Có <code>N ≤ 10⁵</code> vị trí chuồng và <code>C</code> con bò. Xếp bò vào chuồng sao cho <u>khoảng cách nhỏ nhất giữa 2 con bất kỳ là lớn nhất</u>.</p>
</div>

<p>👉 Giáo viên gọi học sinh viết hàm <code>check(dist)</code> bằng <u>tham lam</u> và chữa lỗi cận <code>l, r</code>.</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Dùng <code>bisect_left / right</code> để tìm kiếm nhanh trên mảng đã sắp xếp.</li>
    <li><u>Tóm tắt 2:</u> BS on Answer = Xác định khoảng <code>[L, R]</code> + Hàm <code>check(mid)</code> đơn điệu.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Ghép số lớn nhất (<code>cmp_to_key</code>); Đếm số tam giác tạo được từ N thanh gỗ.
</div>
