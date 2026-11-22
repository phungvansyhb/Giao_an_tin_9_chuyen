---
theme: default
title: "Demo Giảng Dạy 30 Phút: Binary Search (Python)"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">Gia sư Phùng Sỹ</div>

# TÌM KIẾM NHỊ PHÂN (BINARY SEARCH)

<div class="brutal-card">
  Tìm kiếm siêu tốc <u><code>O(log N)</code></u> trên <u>mảng đã sắp xếp</u>
</div>

---

# 1. CHÀO HỎI & LÀM QUEN

<div class="brutal-card">
  <ul>
    <li>Xin chào các em học sinh lớp 9 ôn thi <u>Chuyên Tin vào 10</u>!</li>
    <li><strong>Giới thiệu người dạy:</strong> Anh sẽ đồng hành cùng lớp trong buổi học <strong>30 phút</strong> hôm nay.</li>
    <li><strong>Mục tiêu buổi học:</strong> Làm chủ thuật toán <u>Tìm kiếm nhị phân</u> &amp; biết áp dụng giải đề thi chuyên.</li>
  </ul>
</div>

---

# 2. TRÒ CHƠI ĐOÁN SỐ

<div class="brutal-card ">
  <p><strong>Thử thách:</strong> Các em nghĩ trong đầu 1 số bí mật từ <code>1</code> đến <code>100</code>.</p>
  <p>Mỗi lần đoán, em chỉ trả lời: <strong>"Lớn hơn"</strong>, <strong>"Nhỏ hơn"</strong> hoặc <strong>"Đúng rồi"</strong>.</p>
</div>

<div class="brutal-trace mt-8">
  <div v-click class="brutal-step">Cách 1 (Đoán lần lượt 1, 2, 3...): Tệ nhất mất <code>100</code> lần!</div>
  <div v-click class="brutal-step ">Cách 2 (<u>Luôn đoán SỐ Ở GIỮA</u>): Tối đa chỉ mất ĐÚNG <code>7</code> LẦN !</div>
</div>

---

# 3.1. BẢN CHẤT BINARY SEARCH

<div class="brutal-card">
<p><u>Điều kiện áp dụng:</u> Dữ liệu tìm kiếm <u>đã sắp xếp</u> (tăng dần hoặc giảm dần)!</p>
  <p><u>Nguyên lý:</u> So sánh với <u>phần tử ở giữa</u> để loại bỏ ngay một nửa khoảng tìm kiếm sau mỗi bước.</p>
  
</div>
   


| Kích thước `N`  | Tìm tuần tự `O(N)` | Tìm nhị phân `O(log N)` |
| --------------- | ------------------ | ----------------------- |
| `1,000`         | 1,000 bước         | **10 bước**             |
| `1,000,000`     | 1,000,000 bước     | **20 bước**             |
| `1,000,000,000` | 1 tỷ bước (TLE!)   | **30 bước (AC!)**       |

---

# 3.2. GIẢI THUẬT

```python {1-9|2|3-4|5-6|7-8|all}
def binary_search(a: list[int], x: int) -> int:
    l, r = 0, len(a) - 1
    while l <= r:
        mid = l + (r - l) // 2
        if a[mid] == x:
            return mid
        elif a[mid] < x: l = mid + 1
        else:            r = mid - 1
    return -1
```

<div class="brutal-card mt-4">
<p><u>Lưu ý 1:</u>
   Không phải lúc nào đề bài cũng cho trước <u> khoảng tìm kiếm </u>
</p>
  <p><u>Lưu ý 2:</u> Phải cập nhật <code>l = mid + 1</code> và <code>r = mid - 1</code> để <strong>không lặp vô tận</strong>!</p >
</div>

---

# 3.3. MINH HỌA

<p class="mt-4">Tìm <code>x=27</code> trên mảng đã sắp xếp sau: <code>a = [2, 5, 8, 12, 16, 23, 27, 38, 56, 72]</code></p>

<div class="brutal-trace">
  <div v-click="1" class="brutal-step">
    B1 (L=0,R=9→M=4)
    <span class="brutal-arr">
      <span class="brutal-cell">2</span><span class="brutal-cell">5</span><span class="brutal-cell">8</span><span class="brutal-cell">12</span><span class="brutal-cell brutal-cell-lime">16</span><span class="brutal-cell">23</span><span class="brutal-cell">27</span><span class="brutal-cell">38</span><span class="brutal-cell">56</span><span class="brutal-cell">72</span>
    </span>
    16 &lt; 27 → L=5
  </div>
  <div v-click="2" class="brutal-step">
    B2 (L=5,R=9→M={{ $clicks >= 3 ? '7' : '?' }})
    <span class="brutal-arr">
      <span class="brutal-cell brutal-cell-dim">2</span><span class="brutal-cell brutal-cell-dim">5</span><span class="brutal-cell brutal-cell-dim">8</span><span class="brutal-cell brutal-cell-dim">12</span><span class="brutal-cell brutal-cell-dim">16</span><span class="brutal-cell">23</span><span class="brutal-cell">27</span><span class="brutal-cell" :class="{ 'brutal-cell-lime': $clicks >= 3 }">38</span><span class="brutal-cell">56</span><span class="brutal-cell">72</span>
    </span>
    <span v-click="3">38 &gt; 27 → R=6</span>
  </div>
  <div v-click="4" class="brutal-step">
    B3 (L=5,R=6→M=5)
    <span class="brutal-arr">
      <span class="brutal-cell brutal-cell-dim">2</span><span class="brutal-cell brutal-cell-dim">5</span><span class="brutal-cell brutal-cell-dim">8</span><span class="brutal-cell brutal-cell-dim">12</span><span class="brutal-cell brutal-cell-dim">16</span><span class="brutal-cell brutal-cell-lime">23</span><span class="brutal-cell">27</span><span class="brutal-cell brutal-cell-dim">38</span><span class="brutal-cell brutal-cell-dim">56</span><span class="brutal-cell brutal-cell-dim">72</span>
    </span>
    23 &lt; 27 → L=6
  </div>
  <div v-click="5" class="brutal-step">
    B4 (L=6,R=6→M=6)
    <span class="brutal-arr">
      <span class="brutal-cell brutal-cell-dim">2</span><span class="brutal-cell brutal-cell-dim">5</span><span class="brutal-cell brutal-cell-dim">8</span><span class="brutal-cell brutal-cell-dim">12</span><span class="brutal-cell brutal-cell-dim">16</span><span class="brutal-cell brutal-cell-dim">23</span><span class="brutal-cell brutal-cell-lime">27</span><span class="brutal-cell brutal-cell-dim">38</span><span class="brutal-cell brutal-cell-dim">56</span><span class="brutal-cell brutal-cell-dim">72</span>
    </span>
    27 == 27 → TÌM THẤY!
  </div>
  <div v-click="6" class="brutal-step mt-2">
    Kết luận: Tốn <u>4 bước</u> thay vì 7 bước! Vị trí tìm thấy: <code>index = 6</code>.
  </div>
</div>

---

# 4. BÀI TẬP 1

<div class="brutal-card">
  <p><strong>Bài toán:</strong> Cho mảng <code>N ≤ 10⁵</code> số nguyên <strong>đã sắp xếp tăng dần</strong> (có thể trùng nhau). Tìm <u>vị trí xuất hiện ĐẦU TIÊN</u> của <code>X</code> (nếu không có in <code>-1</code>).</p>
  <p><strong>Ví dụ:</strong> <code>a = [1, 2, 2, 2, 5, 8]</code>, <code>X = 2</code> → Vị trí đầu tiên là <u><code>index = 1</code></u>.</p>
</div>

<div class="brutal-trace mt-8">
  <div v-click class="brutal-step">Bước 1 (Tương tác): Nếu gặp <code>a[mid] == X</code> mà return ngay thì sao? → Có thể bỏ sót phần tử bằng X ở bên trái!</div>
  <div v-click class="brutal-step">Bước 2 (Cách xử lý): Khi <code>a[mid] == X</code> → Lưu <code>ans = mid</code>, rồi ép <code>r = mid - 1</code> để tìm tiếp bên trái!</div>
</div>

---

# 5. BÀI TẬP 2

<div class="brutal-card">
  <p><strong>Thử thách Chặt gỗ:</strong></p>
  <p>Có <code>N ≤ 10⁵</code> cây gỗ cao được cho dưới dạng mảng như sau: <code>h = [20, 15, 10, 17]</code>. Cần thu về ít nhất <code>M = 7</code> mét gỗ khi đặt lưỡi cưa ở độ cao <code>H</code>. Tìm <u>H lớn nhất thỏa mãn điều kiện</u>!</p>
</div>

<div class="brutal-trace mt-8">
  <div v-click class="brutal-step">Gợi ý: Nếu cưa ở H = 15 → thu (20-15) + 0 + 0 + (17-15) = 7m ≥ 7 → Hợp lệ!</div>
  <div v-click class="brutal-step">Chữa bài: Nhị phân <code>H ∈ [0, max(h)]</code> nếu check(mid) True → ans = mid, l = mid + 1!</div>
</div>

---

# 6. TỔNG KẾT

<div class="brutal-card ">
  <ul>
    <li><u>Ghi nhớ 1:</u> Điều kiện tiên quyết của Binary Search là dữ liệu <u>có thứ tự / đơn điệu</u>.</li>
    <li><u>Ghi nhớ 2:</u> Độ phức tạp <code>O(log N)</code> — chạy tức thì với <code>N = 10⁹</code>.</li>
    <li><u>Ghi nhớ 3:</u> Khi tìm vị trí biên hoặc <strong>nhị phân trên đáp án</strong> → lưu <code>ans = mid</code> rồi tiếp tục thu hẹp khoảng tìm kiếm.</li>
  </ul>
</div>

---

# 6.1 BÀI TẬP VỀ NHÀ

<div class="brutal-card mt-8">
  <strong>BTVN 1: </strong>Tìm căn bậc hai: <a href = 'https://leetcode.com/problems/sqrtx/'>https://leetcode.com/problems/sqrtx/</a>
</div>
<div class="brutal-card mt-8">
  <strong>BTVN 2: </strong>Tìm kiếm trên mảng xoay: <a href = 'https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/'>https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/</a>
</div>
<div class="brutal-card mt-8">
  <strong>BTVN 3: </strong>Khỉ ăn chuối: <a href = 'https://leetcode.com/problems/koko-eating-bananas/'>https://leetcode.com/problems/koko-eating-bananas/</a>
</div>
