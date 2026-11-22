# Chuyên Đề 4: Xâu Ký Tự & Cấu Trúc Dữ Liệu Dict / Set (Buổi 9 – 11)

> **Mục tiêu chuyên đề**: Thành thạo xử lý xâu bằng Python (điểm mạnh của Python) và sử dụng bảng băm (`dict`, `set`, `collections.Counter`) để giảm độ phức tạp xuống $O(N)$ trung bình.

---

## Buổi 9: Xử Lý Xâu Nâng Cao & Xâu Đối Xứng

### 1. Kiến thức trọng tâm
- Bất biến của `str` trong Python (immutable): thao tác sửa phải chuyển sang `list(s)` hoặc xây dựng kết quả bằng `list` + `"".join()`.
- Bảng mã ASCII: `ord('a') == 97`, `ord('A') == 65`, `chr(x)`.
- Các phương thức cực hữu ích: `.strip()`, `.split()`, `.lower()`, `.isdigit()`, slicing `s[::-1]`.
- Kỹ thuật mở rộng từ tâm (Expand Around Center) tìm xâu con đối xứng dài nhất trong $O(N^2)$.

### 2. Ví dụ minh họa: Rút gọn / Chuẩn hóa xâu & Đếm xâu con đối xứng
```python
def count_palindromes(s: str) -> int:
    n = len(s)
    ans = 0
    for center in range(2 * n - 1):
        l = center // 2
        r = l + center % 2
        while l >= 0 and r < n and s[l] == s[r]:
            ans += 1
            l -= 1
            r += 1
    return ans
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Chuẩn hóa họ tên, đếm số từ, nén xâu cơ bản (`aaabb` $\rightarrow$ `a3b2`).
2. **[Khá]** Tìm số tự nhiên lớn nhất tạo được bằng cách xóa đúng $K$ chữ số từ xâu số $S$ ($|S| \le 10^5$) — dùng **Stack** ($O(N)$).
3. **[Nâng cao]** Tìm xâu con đối xứng dài nhất trong xâu độ dài $N \le 2000$.

---

## Buổi 10: Bảng Băm (`dict`, `set`, `Counter`) & Đếm Tần Suất

### 1. Kiến thức trọng tâm
- `set` và `dict` trong Python có tra cứu/thêm/xóa trung bình $O(1)$.
- `collections.Counter` và `collections.defaultdict`: công cụ đắc lực cho bài toán đếm tần suất, kiểm tra Anagram (xâu hoán vị).
- Ứng dụng: Loại trùng, tìm phần tử xuất hiện nhiều nhất, kiểm tra 2 dãy có giống nhau về tập hợp không.

### 2. Ví dụ minh họa: Nhóm các từ Anagram
```python
from collections import defaultdict

def group_anagrams(words: list[str]):
    groups = defaultdict(list)
    for w in words:
        key = "".join(sorted(w))
        groups[key].append(w)
    return list(groups.values())
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Đếm số phần tử phân biệt trong mảng $N \le 10^5$; tìm ký tự xuất hiện nhiều nhất.
2. **[Khá]** Kiểm tra hai xâu có phải Anagram của nhau không; tìm xâu con liên tiếp dài nhất không có ký tự lặp lại.
3. **[Nâng cao]** Cho $N \le 10^5$ số nguyên. Đếm số đoạn con liên tiếp có tổng bằng $K$ (mảng có cả số âm — dùng `Prefix Sum + dict`).

---

## Buổi 11: Tổng Hợp Bài Toán Xâu + Bảng Băm & Luyện Tập

### 1. Kiến thức trọng tâm
- Kết hợp Sliding Window + `Counter` (tìm vị trí xuất hiện mọi hoán vị của xâu $P$ trong xâu $S$).
- Xử lý số lớn dạng xâu (tổng, hiệu, chia lấy dư cho số nguyên nhỏ).

### 2. Ví dụ minh họa: Chia lấy dư số siêu lớn dạng xâu cho $M$
```python
def mod_big_string(s: str, m: int) -> int:
    rem = 0
    for ch in s:
        rem = (rem * 10 + (ord(ch) - 48)) % m
    return rem
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Kiểm tra số nguyên $N$ (lên tới $1000$ chữ số) có chia hết cho $3, 9, 11$ hoặc $M$ không.
2. **[Khá]** Tìm xâu con nhỏ nhất của $S$ chứa tất cả các ký tự của xâu $T$ (Minimum Window Substring).
3. **[Nâng cao]** Đếm số cặp chỉ số $(i < j)$ sao cho $a_i + a_j$ là lũy thừa của 2.

### 4. Bẫy hay gặp
- Dùng `x in list` thay vì `x in set` làm độ phức tạp tăng từ $O(1)$ lên $O(N)$.
- Chuyển xâu $10^5$ chữ số thành `int(s)` rồi thực hiện phép `%`: trong Python 3.11+ có giới hạn `int_max_str_digits` (mặc định 4300 chữ số) sẽ gây `ValueError`! Cần duyệt từng ký tự hoặc gọi `sys.set_int_max_str_digits(0)`.
