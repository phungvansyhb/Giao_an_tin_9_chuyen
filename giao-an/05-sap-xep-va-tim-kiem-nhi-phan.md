# Chuyên Đề 5: Sắp Xếp & Tìm Kiếm Nhị Phân (Buổi 12 – 14)

> **Mục tiêu chuyên đề**: Làm chủ `sort` với tiêu chí tùy biến và kỹ thuật **Tìm kiếm nhị phân trên đáp án (Binary Search on Answer)** — dạng bài xuất hiện thường xuyên nhất ở câu 3–4 đề chuyên Tin.

---

## Buổi 12: Sắp Xếp Tùy Biến (`key`) & Ứng Dụng

### 1. Kiến thức trọng tâm
- Timsort trong Python (`list.sort()`, `sorted()`) có độ phức tạp $O(N \log N)$ và **ổn định (stable)**.
- Sắp xếp theo nhiều tiêu chí dùng `tuple` trong `key=lambda x: (...)`.
- Mẹo sắp xếp chuỗi số để ghép thành số lớn nhất (dùng `functools.cmp_to_key`).

### 2. Ví dụ minh họa: Sắp xếp ghép số lớn nhất
```python
from functools import cmp_to_key

def largest_number(nums: list[int]) -> str:
    strs = list(map(str, nums))
    def cmp(a, b):
        if a + b > b + a: return -1
        if a + b < b + a: return 1
        return 0
    strs.sort(key=cmp_to_key(cmp))
    res = "".join(strs)
    return "0" if res[0] == "0" else res
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Sắp xếp danh sách thí sinh theo điểm giảm dần, nếu bằng điểm thì theo tên tăng dần.
2. **[Khá]** Ghép $N$ số nguyên không âm thành số lớn nhất có thể.
3. **[Nâng cao]** Cho $N$ đoạn $[L_i, R_i]$. Gộp các đoạn giao nhau và tính tổng độ dài phủ được.

---

## Buổi 13: Tìm Kiếm Nhị Phân & Thư Viện `bisect`

### 1. Kiến thức trọng tâm
- Tìm kiếm nhị phân chuẩn: tìm vị trí đầu tiên $\ge x$ (`lower_bound` = `bisect_left`), vị trí đầu tiên $> x$ (`upper_bound` = `bisect_right`) trong $O(\log N)$.
- Đếm số lần xuất hiện của $x$ trong mảng đã sắp xếp: `bisect_right(a, x) - bisect_left(a, x)`.

### 2. Ví dụ minh họa: Tự cài đặt Binary Search tìm phần tử đầu tiên $\ge x$
```python
def lower_bound(a: list[int], x: int) -> int:
    l, r = 0, len(a)
    while l < r:
        mid = (l + r) // 2
        if a[mid] >= x:
            r = mid
        else:
            l = mid + 1
    return l
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Cho mảng $N \le 10^5$ và $Q$ truy vấn kiểm tra $x$ có xuất hiện không, đếm số phần tử nằm trong $[L, R]$.
2. **[Khá]** Tìm cặp $(i < j)$ có $a_i + a_j \le K$ nhiều nhất.
3. **[Nâng cao]** Đếm số tam giác tạo được từ $N \le 2000$ thanh độ dài cho trước ($a + b > c$).

---

## Buổi 14: Tìm Kiếm Nhị Phân Trên Đáp Án (Binary Search on Answer)

### 1. Kiến thức trọng tâm
- **Dấu hiệu nhận biết**: Đề hỏi *"Tìm giá trị nhỏ nhất của lớn nhất"* hoặc *"Tìm giá trị lớn nhất của nhỏ nhất"*, hàm kiểm tra `check(mid)` có tính **đơn điệu** (`False, False, ..., True, True`).
- Khuôn mẫu (Template):
  1. Xác định khoảng $[L, R]$ chứa đáp án.
  2. Viết hàm `check(mid)` trong $O(N)$ hoặc $O(N \log N)$.
  3. Nhị phân thu hẹp $[L, R]$ trong $O(\log(\text{Range}))$.

### 2. Ví dụ minh họa: Chặt gỗ (EKO) / Chia mảng thành $K$ đoạn sao cho tổng đoạn lớn nhất nhỏ nhất
```python
def can_split(a: list[int], k: int, max_sum: int) -> bool:
    parts = 1
    cur = 0
    for x in a:
        if x > max_sum:
            return False
        if cur + x > max_sum:
            parts += 1
            cur = x
        else:
            cur += x
    return parts <= k

def solve_split(a: list[int], k: int) -> int:
    l, r = max(a), sum(a)
    ans = r
    while l <= r:
        mid = (l + r) // 2
        if can_split(a, k, mid):
            ans = mid
            r = mid - 1
        else:
            l = mid + 1
    return ans
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Chặt cây lấy ít nhất $M$ mét gỗ (cưa ở độ cao $H$).
2. **[Khá]** Xếp $N$ con bò vào $C$ chuồng sao cho khoảng cách nhỏ nhất giữa 2 con bất kỳ là lớn nhất (Aggressive Cows).
3. **[Nâng cao]** Chia dãy $N \le 10^5$ thành $\le K$ đoạn có tổng lớn nhất nhỏ nhất.

### 4. Bẫy hay gặp
- Vòng lặp `while l <= r` bị lặp vô tận khi cập nhật sai `l = mid` hoặc `r = mid`.
- Chọn cận `l` hoặc `r` ban đầu quá hẹp (quên `r = max(a)` hoặc `10**18`).
