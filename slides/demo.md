---
theme: default
title: "Demo Giảng Dạy 30 Phút: Binary Search (Python)"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">DEMO GIẢNG DẠY • 30 PHÚT • CHUYÊN TIN 9 → 10</div>

# TÌM KIẾM NHỊ PHÂN (BINARY SEARCH)

<div class="brutal-card">
  Tìm kiếm siêu tốc <u><code>O(log N)</code></u> bằng Python 3
</div>

---

# 1. WARM-UP: CHÀO HỎI & LÀM QUEN (2 PHÚT)

<div class="brutal-card">
  <ul>
    <li>Xin chào các em học sinh lớp 9 ôn thi <u>Chuyên Tin vào 10</u>!</li>
    <li><strong>Giới thiệu người dạy:</strong> Thầy/Cô sẽ đồng hành cùng lớp trong buổi học <strong>30 phút</strong> hôm nay.</li>
    <li><strong>Mục tiêu buổi học:</strong> Làm chủ thuật toán <u>Tìm kiếm nhị phân</u> &amp; biết áp dụng giải đề thi chuyên.</li>
  </ul>
</div>

---

# 2. LEAD-IN: TRÒ CHƠI ĐOÁN SỐ (3 PHÚT)

<div class="brutal-card brutal-card-lime">
  <p><strong>Thử thách:</strong> Thầy/Cô nghĩ trong đầu 1 số bí mật từ <code>1</code> đến <code>1,000,000</code>.</p>
  <p>Mỗi lần đoán, thầy/cô chỉ trả lời: <strong>"Lớn hơn"</strong>, <strong>"Nhỏ hơn"</strong> hoặc <strong>"Đúng rồi"</strong>.</p>
</div>

<div class="brutal-trace">
  <div v-click class="brutal-step">Cách 1 (Đoán lần lượt 1, 2, 3...): Tệ nhất mất 1,000,000 lần!</div>
  <div v-click class="brutal-step brutal-step-lime">Cách 2 (Luôn đoán SỐ Ở GIỮA): Tối đa chỉ mất ĐÚNG 20 LẦN!</div>
</div>

---

# 3.1. BẢN CHẤT BINARY SEARCH

<div class="brutal-card">
  <p><u>Nguyên lý:</u> So sánh với phần tử ở giữa <code>mid</code> để <strong>loại bỏ ngay một nửa</strong> mảng sau mỗi bước.</p>
  <p><u>Điều kiện tiên quyết:</u> Dữ liệu bắt buộc phải <strong>ĐÃ SẮP XẾP</strong> (tăng dần hoặc giảm dần)!</p>
</div>

| Kích thước `N` | Tìm tuần tự `O(N)` | Tìm nhị phân `O(log N)` |
|---|---|---|
| `1,000` | 1,000 bước | **10 bước** |
| `1,000,000` | 1,000,000 bước | **20 bước** |
| `1,000,000,000` | 1 tỷ bước (TLE!) | **30 bước (AC!)** |

---

# 3.1. MINH HỌA: TÌM X = 23

<p>Mảng đã sắp xếp: <code>a = [2, 5, 8, 12, 16, 23, 38, 56]</code> — Bấm xem từng bước:</p>

<div class="brutal-trace">
  <div v-click class="brutal-step">
    B1 (L=0, R=7 → M=3):
    <span class="brutal-arr">
      <span class="brutal-cell">2</span><span class="brutal-cell">5</span><span class="brutal-cell">8</span><span class="brutal-cell brutal-cell-lime">12</span><span class="brutal-cell">16</span><span class="brutal-cell">23</span><span class="brutal-cell">38</span><span class="brutal-cell">56</span>
    </span>
    12 &lt; 23 → L = 4
  </div>
  <div v-click class="brutal-step">
    B2 (L=4, R=7 → M=5):
    <span class="brutal-arr">
      <span class="brutal-cell brutal-cell-dim">2</span><span class="brutal-cell brutal-cell-dim">5</span><span class="brutal-cell brutal-cell-dim">8</span><span class="brutal-cell brutal-cell-dim">12</span><span class="brutal-cell">16</span><span class="brutal-cell brutal-cell-lime">23</span><span class="brutal-cell">38</span><span class="brutal-cell">56</span>
    </span>
    23 == 23 → TÌM THẤY!
  </div>
  <div v-click class="brutal-step brutal-step-lime">
    Kết luận: Chỉ tốn 2 bước thay vì 6 bước! Vị trí tìm thấy: index = 5.
  </div>
</div>

---

# 3.2. CODE PYTHON CHUẨN

<div class="brutal-card">
  <p><u>Lưu ý bẫy:</u> Phải cập nhật <code>l = mid + 1</code> và <code>r = mid - 1</code> để <strong>không lặp vô tận</strong>!</p>
</div>

```python {1-9|2|3-4|5-6|7-8|all}
def binary_search(a: list[int], x: int) -> int:
    l, r = 0, len(a) - 1
    while l <= r:
        mid = (l + r) // 2
        if a[mid] == x:
            return mid
        elif a[mid] < x: l = mid + 1
        else:            r = mid - 1
    return -1
```

---

# 3.3. NHỊ PHÂN TRÊN ĐÁP ÁN

<div class="brutal-card brutal-card-lime">
  <p><u>Dấu hiệu đề thi chuyên:</u> Hỏi <em>"Tìm giá trị NHỎ NHẤT của LỚN NHẤT"</em> (hoặc ngược lại).</p>
  <p>Ta <strong>nhị phân trực tiếp kết quả <code>mid</code></strong> và viết hàm <code>check(mid)</code> kiểm tra tính hợp lệ!</p>
</div>

<div class="brutal-trace">
  <div v-click class="brutal-step">Ví dụ: Đáp án nằm trong [0, 10⁹], hàm check(mid) trả về: False, False, ..., True, True</div>
  <div v-click class="brutal-step brutal-step-lime">Nếu check(mid) == True → Lưu ans = mid, thử nhỏ hơn: r = mid - 1!</div>
</div>

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN (6 PHÚT)

<div class="brutal-card">
  <p><strong>Bài toán:</strong> Cho mảng <code>N ≤ 10⁵</code> số nguyên <strong>đã sắp xếp tăng dần</strong> (có thể trùng nhau). Tìm <u>vị trí xuất hiện ĐẦU TIÊN</u> của <code>X</code> (nếu không có in <code>-1</code>).</p>
  <p><strong>Ví dụ:</strong> <code>a = [1, 2, 2, 2, 5, 8]</code>, <code>X = 2</code> → Vị trí đầu tiên là <u><code>index = 1</code></u>.</p>
</div>

<div class="brutal-trace">
  <div v-click class="brutal-step">Bước 1 (Tương tác): Nếu gặp a[mid] == X mà return ngay thì sao? → Có thể bỏ sót phần tử bằng X ở bên trái!</div>
  <div v-click class="brutal-step brutal-step-lime">Bước 2 (Cách xử lý): Khi a[mid] == X → Lưu ans = mid, rồi ép r = mid - 1 để tìm tiếp bên trái!</div>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN (6 PHÚT)

<div class="brutal-card brutal-card-lime">
  <p><strong>Thử thách (Chặt gỗ EKO — 4 phút suy nghĩ + 2 phút chữa):</strong></p>
  <p>Có <code>N ≤ 10⁵</code> cây cao <code>h = [20, 15, 10, 17]</code>. Cần thu ít nhất <code>M = 7</code> mét gỗ khi đặt lưỡi cưa ở độ cao <code>H</code>. Tìm <u><code>H</code> lớn nhất</u>!</p>
</div>

<div class="brutal-trace">
  <div v-click class="brutal-step">Gợi ý: Nếu cưa ở H = 15 → thu (20-15) + 0 + 0 + (17-15) = 7m ≥ 7 → Hợp lệ!</div>
  <div v-click class="brutal-step brutal-step-lime">Chữa bài: Nhị phân H ∈ [0, max(h)]; nếu check(mid) True → ans = mid, l = mid + 1!</div>
</div>

---

# 6. WRAP-UP: TÓM TẮT & BTVN (3 PHÚT)

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Ghi nhớ 1:</u> Điều kiện tiên quyết của Binary Search là dữ liệu <strong>có thứ tự / đơn điệu</strong>.</li>
    <li><u>Ghi nhớ 2:</u> Độ phức tạp <code>O(log N)</code> — chạy tức thì với <code>N = 10⁹</code>.</li>
    <li><u>Ghi nhớ 3:</u> Khi tìm vị trí biên hoặc <strong>nhị phân trên đáp án</strong> → lưu <code>ans = mid</code> rồi tiếp tục thu hẹp khoảng tìm kiếm.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> [Cơ bản] Đếm số phần tử <code>≤ X</code> • [Khá] Code hoàn chỉnh bài Chặt gỗ EKO • [Nâng cao] Xếp bò vào chuồng (Aggressive Cows).
</div>
