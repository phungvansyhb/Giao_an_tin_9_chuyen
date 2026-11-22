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
  Vét cạn thông minh (<code>N ≤ 20</code>) • <u>Ăn trọn điểm Subtask 1–2</u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & KHỞI ĐỘNG

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào các em! Hôm nay thầy/cô cùng lớp khám phá nghệ thuật <u>Đệ quy &amp; Quay lui</u>.</li>
    <li><strong>Hỏi nhanh:</strong> Có bao nhiêu dãy nhị phân độ dài 3? (<code>000, 001, ...</code>)</li>
  </ul>
</div>

---

# 2. LEAD-IN: VŨ KHÍ LẤY ĐIỂM SUBTASK

<div class="brutal-card brutal-card-cyan">
  <p>Trong phòng thi, gặp bài khó chưa nghĩ ra DP hay Tham lam:</p>
  <p>👉 Đừng bỏ trắng! Viết <u>Quay lui (<code>N ≤ 20</code>)</u> để lấy ngay <strong>30–50% số điểm</strong>!</p>
</div>

---

# 3. PRESENTATION (Ý 1): KHUÔN MẪU QUAY LUI

<div class="brutal-card">
  <p>Mọi hàm quay lui đều có: <u>Điều kiện dừng</u> + <u>Thử &amp; Trả trạng thái</u>.</p>
  <p><strong>Ví dụ:</strong> Sinh dãy nhị phân độ dài <code>N = 2</code> → <code>00, 01, 10, 11</code>.</p>
</div>

```python
import sys
sys.setrecursionlimit(10**6)  # Luôn đặt tránh lỗi vượt độ sâu 1000!

def gen_binary(n: int):
    x = [0] * n
    def backtrack(i: int):
        if i == n: print("".join(map(str, x))); return
        for bit in (0, 1):
            x[i] = bit
            backtrack(i + 1)
    backtrack(0)
```

---

# 3. PRESENTATION (Ý 2): SINH HOÁN VỊ & N QUÂN HẬU

<div class="brutal-card brutal-card-lime">
  <p>Khi không được lặp phần tử → dùng mảng đánh dấu <code>used[v]</code> và <u>nhớ trả lại <code>False</code></u>!</p>
  <p><strong>Ví dụ N Quân hậu:</strong> Đánh dấu 2 đường chéo bằng <code>r - c</code> và <code>r + c</code>.</p>
</div>

```python
def permute(n: int):
    used, x = [False] * (n + 1), [0] * n
    def bt(i: int):
        if i == n: print(x); return
        for v in range(1, n + 1):
            if not used[v]:
                used[v] = True; x[i] = v
                bt(i + 1)
                used[v] = False   # Trả trạng thái!
    bt(0)
```

---

# 3. PRESENTATION (Ý 3): NHÁNH CẬN (CẮT TỈA)

<div class="brutal-card">
  <p><u>Nguyên tắc:</u> Nếu nhánh đang đi chắc chắn <strong>tệ hơn</strong> kết quả tốt nhất <code>best</code> → <u><code>return</code> ngay!</u></p>
  <p><strong>Ví dụ:</strong> Tìm tập con tổng bằng <code>S</code> (số dương) → nếu <code>cur_sum &gt; S</code> thì cắt luôn!</p>
</div>

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Bài toán:</strong> Chia <code>N ≤ 20</code> quả táo có khối lượng <code>pᵢ</code> thành 2 nhóm sao cho <u>chênh lệch tổng nhỏ nhất</u>.</p>
  <ol>
    <li>Bước 1: Tại quả táo thứ <code>i</code>, chỉ có 2 lựa chọn: vào nhóm 1 hoặc nhóm 2.</li>
    <li>Bước 2: Khi <code>i == N</code>, cập nhật <code>best = min(best, abs(sum1 - sum2))</code>.</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-pink">
  <p><strong>Thử thách (15 phút tự làm):</strong></p>
  <p>Cho <code>N ≤ 20</code> số nguyên. Đếm số cách đặt dấu <code>+</code> hoặc <code>-</code> trước mỗi số để <u>tổng bằng S</u>.</p>
  <p><em>Ví dụ:</em> <code>[1, 1, 1, 1, 1], S = 3</code> → Có <u>5 cách</u>.</p>
</div>

<p>👉 Giáo viên gọi học sinh code trực tiếp và kiểm tra điều kiện dừng.</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Quay lui = Base case + Thử + Đệ quy + Trả trạng thái.</li>
    <li><u>Tóm tắt 2:</u> Luôn thêm <code>sys.setrecursionlimit(10**6)</code> khi dùng đệ quy.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Bài toán <code>N</code> quân hậu; Phân tích số <code>N ≤ 30</code> thành tổng các số nguyên dương.
</div>
