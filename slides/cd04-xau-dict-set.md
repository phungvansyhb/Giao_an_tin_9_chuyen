---
theme: default
title: "CĐ 04: Xâu Ký Tự & Dict / Set"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 04 • BUỔI 9–11</div>

# XÂU KÝ TỰ & BẢNG BĂM (DICT / SET)

<div class="brutal-card">
  <strong>LỢI THẾ PYTHON:</strong> Xử lý xâu linh hoạt • Tra cứu <code>dict</code>/<code>set</code> trung bình <code>O(1)</code> • <code>collections.Counter</code>
</div>

---

# 1. XỬ LÝ XÂU & XÂU ĐỐI XỨNG

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>QUY TẮC VÀNG</h3>
  <ul>
    <li><code>str</code> là bất biến (immutable).</li>
    <li>Kiểm tra đối xứng nhanh: <code>s == s[::-1]</code>.</li>
    <li>Mã ASCII: <code>ord('a') = 97</code>, <code>ord('A') = 65</code>.</li>
  </ul>
</div>
<div class="brutal-card brutal-card-yellow">
  <h3>MỞ RỘNG TỪ TÂM</h3>
  <p>Đếm toàn bộ xâu con đối xứng trong <code>O(N²)</code> (cả tâm lẻ và tâm chẵn).</p>
</div>
</div>

```python
def count_palindromes(s: str) -> int:
    n, ans = len(s), 0
    for center in range(2 * n - 1):
        l = center // 2
        r = l + center % 2
        while l >= 0 and r < n and s[l] == s[r]:
            ans += 1; l -= 1; r += 1
    return ans
```

---

# 2. BẢNG BĂM: DICT, SET & COUNTER

<div class="brutal-grid-2">
<div class="brutal-card brutal-card-cyan">
  <h3>TẠI SAO DÙNG SET / DICT?</h3>
  <ul>
    <li><code>x in list</code> → <strong>O(N)</strong></li>
    <li><code>x in set</code> / <code>dict</code> → <strong>O(1)</strong> trung bình!</li>
  </ul>
</div>
<div class="brutal-card brutal-card-lime">
  <h3>COLLECTIONS.COUNTER</h3>
  <p>Đếm tần suất trong 1 dòng:</p>
  <p><code>c = Counter(s)</code></p>
</div>
</div>

```python
# Đếm số đoạn con liên tiếp có tổng bằng K (có cả số âm!)
def subarray_sum_k(a: list[int], k: int) -> int:
    cnt = {0: 1}
    pref = ans = 0
    for x in a:
        pref += x
        ans += cnt.get(pref - k, 0)
        cnt[pref] = cnt.get(pref, 0) + 1
    return ans
```

---

# 3. SỐ SIÊU LỚN DẠNG XÂU & BẪY PYTHON 3.11+

<div class="brutal-warn">
  BẪY: <code>int(s)</code> với xâu dài &gt; 4300 chữ số sẽ báo lỗi <code>ValueError</code> ở Python 3.11+!
  <br/>→ Duyệt từng ký tự hoặc dùng <code>sys.set_int_max_str_digits(0)</code>.
</div>

```python
# Tính S % M với S là xâu số dài 10^5 chữ số
def mod_big_string(s: str, m: int) -> int:
    rem = 0
    for ch in s:
        rem = (rem * 10 + (ord(ch) - 48)) % m
    return rem
```

---

# 4. BÀI TẬP THỰC HÀNH

<div class="brutal-card">
  <ol>
    <li><strong>[Cơ bản]</strong> Đếm số phần tử phân biệt trong mảng <code>N ≤ 10⁵</code>; nén xâu <code>aaabb → a3b2</code>.</li>
    <li><strong>[Khá]</strong> Nhóm các từ Anagram; tìm xâu con dài nhất không có ký tự lặp lại.</li>
    <li><strong>[Khá]</strong> Xóa đúng <code>K</code> chữ số để tạo số lớn nhất (Stack <code>O(N)</code>).</li>
    <li><strong>[Nâng cao]</strong> Đếm số đoạn con có tổng bằng <code>K</code> (mảng có số âm).</li>
  </ol>
</div>
