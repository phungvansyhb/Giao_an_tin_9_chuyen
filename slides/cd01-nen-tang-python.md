---
theme: default
title: "CĐ 01: Nền Tảng Python & Độ Phức Tạp"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 01 • BUỔI 1–2</div>

# NỀN TẢNG PYTHON & ĐỘ PHỨC TẠP

<div class="brutal-card">
  Ôn thi Chuyên Tin lớp 9 vào 10 • Ngôn ngữ: <u>Python 3</u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & LÀM QUEN

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào mừng các em đến với khóa <u>Ôn thi Chuyên Tin 10 (Python)</u>!</li>
    <li><strong>Giới thiệu người dạy:</strong> Thầy/Cô đồng hành cùng lớp trong 28 buổi.</li>
    <li><strong>Kiểm tra nhanh:</strong> Bạn nào đã từng dùng <code>input()</code> bị <u>TLE (Quá thời gian)</u> chưa?</li>
  </ul>
</div>

---

# 2. LEAD-IN: TẠI SAO CODE ĐÚNG VẪN BỊ 0 ĐIỂM?

<div class="brutal-card brutal-card-cyan">
  <p><strong>Tình huống:</strong> Đề cho <code>N = 10⁵</code> số. Hai bạn đều viết thuật toán đúng, nhưng:</p>
  <ul>
    <li>Bạn A dùng <code>input()</code> + 2 vòng <code>for</code> → <strong>TLE (0 điểm)</strong>.</li>
    <li>Bạn B dùng <code>sys.stdin.read()</code> + 1 vòng <code>for</code> → <strong>AC (100% điểm)</strong>.</li>
  </ul>
</div>

<p>👉 Hôm nay ta học cách <u>đọc dữ liệu siêu tốc</u> và <u>ước lượng độ phức tạp</u>!</p>

---

# 3. PRESENTATION (Ý 1): FAST I/O TRONG PYTHON

<div class="brutal-card">
  <p><u>Không dùng <code>input()</code></u> khi <code>N ≥ 10⁴</code> vì rất chậm và dễ lỗi xuống dòng.</p>
  <p><u>Luôn dùng <code>sys.stdin.read().split()</code></u> để đọc toàn bộ dữ liệu một lần.</p>
</div>

```python
import sys
# Ví dụ: Đọc N và N số tiếp theo (dù nằm trên nhiều dòng)
data = sys.stdin.read().split()
n = int(data[0])
arr = list(map(int, data[1:n+1]))
print(sum(arr))
```

---

# 3. PRESENTATION (Ý 2): ĐỌC / GHI FILE (.INP / .OUT)

<div class="brutal-card brutal-card-lime">
  <p>Nhiều đề thi tỉnh chấm bằng file! Chỉ cần <u>thêm 2 dòng chuyển hướng</u> ở đầu hàm:</p>
</div>

```python
import sys

def solve():
    sys.stdin = open("BAI1.INP", "r")
    sys.stdout = open("BAI1.OUT", "w")
    data = sys.stdin.read().split()
    print(int(data[0]) + int(data[1]))
```

---

# 3. PRESENTATION (Ý 3): GIỚI HẠN N CHO PYTHON (1 GIÂY)

<div class="brutal-warn">
  Python an toàn ở khoảng <u>2 × 10⁶ phép tính / giây</u> (chậm hơn C++).
</div>

| Giới hạn `N` | Độ phức tạp an toàn | Thuật toán |
|---|---|---|
| `N ≤ 20` | `O(2ⁿ)` | Quay lui |
| `N ≤ 500` | `O(N²)` | 2 vòng `for` |
| `N ≤ 10⁵` | `O(N log N)` / `O(N)` | Sort, Nhị phân, Dict |
| `N ≤ 10¹²` | `O(√N)` / `O(log N)` | Số học |

---

# 3. PRESENTATION (VÍ DỤ): ĐẾM CẶP TỔNG BẰNG K

<p><strong>Ví dụ:</strong> Cho mảng <code>[1, 5, 7, -1, 5]</code>, <code>K = 6</code> → Có <u>3 cặp</u>: <code>(1,5), (1,5), (7,-1)</code>.</p>

```python
def count_pairs(a: list[int], k: int) -> int:
    cnt = {}   # Lưu tần suất các số đã gặp -> O(N)
    ans = 0
    for x in a:
        ans += cnt.get(k - x, 0)
        cnt[x] = cnt.get(x, 0) + 1
    return ans
```

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Bài toán:</strong> Đọc file <code>CHANLE.INP</code> gồm <code>N ≤ 10⁵</code> số. Tính <u>tổng các số chẵn</u>.</p>
  <p><strong>Gợi ý tương tác:</strong></p>
  <ol>
    <li>Bước 1: Dùng <code>sys.stdin.read().split()</code> đọc mảng.</li>
    <li>Bước 2: Kiểm tra <code>x % 2 == 0</code> trong <u>1 vòng lặp O(N)</u>.</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-pink">
  <p><strong>Thử thách (15 phút tự làm):</strong></p>
  <p>Cho <code>N ≤ 10⁵</code> số nguyên. Đếm số bộ đôi <code>(i &lt; j)</code> sao cho <u><code>a[i] + a[j]</code> chia hết cho 3</u>.</p>
  <p><em>Gợi ý:</em> Xét số dư khi chia cho 3 (<code>0, 1, 2</code>) thay vì 2 vòng <code>for</code>!</p>
</div>

<p>👉 Giáo viên gọi 2 bạn trình bày ý tưởng và <u>chữa bài trực tiếp</u>.</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Luôn dùng <code>sys.stdin.read().split()</code> khi <code>N ≥ 10⁴</code>.</li>
    <li><u>Tóm tắt 2:</u> Nhìn giới hạn <code>N</code> để chọn độ phức tạp phù hợp cho Python.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Làm 3 bài trong giáo án Buổi 1–2 (Cơ bản: Tổng chẵn/âm; Khá: Tổng <code>1..N</code> O(1); Nâng cao: Bộ ba chia hết cho 3).
</div>
