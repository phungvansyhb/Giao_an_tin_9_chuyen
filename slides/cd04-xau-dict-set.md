---
theme: default
title: "CĐ 04: Xâu Ký Tự & Dict / Set"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 04 • BUỔI 9–11</div>

# XÂU KÝ TỰ & DICT / SET

<div class="brutal-card">
  Xử lý xâu Python • Tra cứu <code>O(1)</code> với <u><code>dict</code>, <code>set</code>, <code>Counter</code></u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & KHỞI ĐỘNG

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào các em! Hôm nay chúng ta học vũ khí mạnh nhất của Python: <u>Xâu & Bảng băm</u>.</li>
    <li><strong>Đố vui:</strong> Làm thế nào kiểm tra xâu <code>s</code> có đối xứng chỉ trong <u>1 dòng</u> Python?</li>
  </ul>
</div>

---

# 2. LEAD-IN: TÌM KIẾM TRONG 10⁵ PHẦN TỬ

<div class="brutal-card brutal-card-cyan">
  <p><strong>So sánh tốc độ:</strong></p>
  <ul>
    <li><code>x in my_list</code> → Duyệt tuần tự <u><code>O(N)</code></u> (Chậm!).</li>
    <li><code>x in my_set</code> hoặc <code>my_dict</code> → Bảng băm <u><code>O(1)</code></u> (Siêu nhanh!).</li>
  </ul>
</div>

---

# 3. PRESENTATION (Ý 1): XÂU BẤT BIẾN & ĐỐI XỨNG

<div class="brutal-card">
  <p><code>str</code> trong Python là <u>bất biến</u>. Khi ghép nhiều ký tự, dùng <code>list</code> rồi <code>"".join()</code>.</p>
  <p><strong>Ví dụ đếm xâu con đối xứng</strong> (<code>"aba"</code> → <code>"a","b","a","aba"</code> = 4):</p>
</div>

```python
def count_palindromes(s: str) -> int:
    n, ans = len(s), 0
    for c in range(2 * n - 1):
        l = c // 2; r = l + c % 2
        while l >= 0 and r < n and s[l] == s[r]:
            ans += 1; l -= 1; r += 1
    return ans
```

---

# 3. PRESENTATION (Ý 2): DICT & COLLECTIONS.COUNTER

<div class="brutal-card brutal-card-lime">
  <p><code>Counter(s)</code> đếm số lần xuất hiện mọi ký tự trong <code>O(N)</code>.</p>
  <p><strong>Ví dụ:</strong> Kiểm tra 2 từ có phải <u>Anagram</u> (hoán vị của nhau, VD: <code>"listen"</code> & <code>"silent"</code>):</p>
</div>

```python
from collections import Counter

def is_anagram(s1: str, s2: str) -> bool:
    return Counter(s1) == Counter(s2)
```

---

# 3. PRESENTATION (Ý 3): SỐ SIÊU LỚN DẠNG XÂU

<div class="brutal-warn">
  <u>BẪY PYTHON 3.11+:</u> <code>int(s)</code> với xâu dài &gt; 4300 chữ số sẽ bị lỗi <code>ValueError</code>!
</div>

```python
# Ví dụ: Tính S % M với S dài 10^5 chữ số mà KHÔNG dùng int(s)
def mod_big_string(s: str, m: int) -> int:
    rem = 0
    for ch in s:
        rem = (rem * 10 + (ord(ch) - 48)) % m
    return rem
```

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Bài toán:</strong> Cho mảng <code>N ≤ 10⁵</code> (có cả số âm). Đếm số đoạn con có <u>tổng bằng K</u>.</p>
  <ol>
    <li>Bước 1: Tính tổng tiền tố <code>pref</code> khi duyệt từng phần tử.</li>
    <li>Bước 2: Dùng <code>cnt = {0: 1}</code> đếm số lần <code>pref - K</code> đã xuất hiện!</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-pink">
  <p><strong>Thử thách (15 phút tự làm):</strong></p>
  <p>Cho số nguyên dạng xâu <code>S</code> (<code>|S| ≤ 10⁵</code>). Xóa đúng <code>K</code> chữ số để được <u>số lớn nhất</u>.</p>
  <p><em>Ví dụ:</em> <code>S = "1432219", K = 3</code> → Kết quả: <code>"4329"</code> (không giữ thứ tự? Có giữ thứ tự ban đầu!).</p>
</div>

<p>👉 Giáo viên gợi ý dùng <u>Stack</u> (<code>O(N)</code>) và chữa code chi tiết.</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Luôn dùng <code>set</code>/<code>dict</code> thay <code>list</code> khi cần tra cứu nhanh.</li>
    <li><u>Tóm tắt 2:</u> Không ép <code>int(s)</code> với số hàng vạn chữ số.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Nhóm các từ Anagram; Tìm xâu con dài nhất không chứa ký tự lặp lại.
</div>
