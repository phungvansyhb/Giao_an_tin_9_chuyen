# Chuyên Đề 1: Nền Tảng Python Thi Chuyên & Độ Phức Tạp Thuật Toán (Buổi 1 – 2)

> **Mục tiêu chuyên đề**: Đồng bộ nền tảng Python cho học sinh có xuất phát điểm khác nhau; rèn kỹ năng đọc/ghi file chuẩn kỳ thi tỉnh, Fast I/O và biết ước lượng độ phức tạp $O(\cdot)$ để tránh lỗi TLE (Quá thời gian).

---

## Buổi 1: Ôn Tập Python Thực Chiến & Kỹ Thuật Nhập/Xuất (I/O)

### 1. Mục tiêu
- Nắm vững kiểu dữ liệu (`int` độ chính xác tùy ý, `float`, `str`, `list`, `tuple`), cấu trúc rẽ nhánh, vòng lặp, hàm.
- Thành thạo kỹ thuật **Fast I/O** và đọc/ghi file `.INP` / `.OUT`.

### 2. Kiến thức trọng tâm
- **Đọc dữ liệu nhanh (Fast I/O)**: `input()` chậm khi đọc hàng trăm nghìn dòng. Dùng `sys.stdin.read().split()` đọc toàn bộ token vào bộ nhớ một lần.
- **Đọc/ghi file theo chuẩn đề thi Sở GD**:
  ```python
  import sys
  sys.stdin = open("BAI1.INP", "r")
  sys.stdout = open("BAI1.OUT", "w")
  ```
- **Lưu ý số nguyên lớn**: Python không bị tràn số `int` (`long long` như C++), nhưng phép tính với số quá lớn (hàng nghìn chữ số) vẫn tốn $O(\text{số chữ số})$.

### 3. Ví dụ minh họa: Tổng dãy số đọc từ file
**Đề bài**: Cho tệp `SUM.INP` dòng đầu là $N$ ($1 \le N \le 10^5$), các dòng tiếp theo chứa $N$ số nguyên (có thể nằm trên nhiều dòng). Ghi tổng ra `SUM.OUT`.

```python
import sys

def solve():
    # Chuyển hướng I/O nếu thi bằng file:
    # sys.stdin = open("SUM.INP", "r")
    # sys.stdout = open("SUM.OUT", "w")
    data = sys.stdin.read().split()
    if not data:
        return
    n = int(data[0])
    arr = map(int, data[1:n+1])
    print(sum(arr))

if __name__ == "__main__":
    solve()
```

### 4. Bài tập phân hóa
1. **[Cơ bản]** Tính tổng các số chẵn và đếm số lượng số âm trong mảng $N$ phần tử ($N \le 10^4$).
2. **[Khá]** Đọc ma trận $M \times N$ từ file `MATRIX.INP` ($M, N \le 500$), tìm hàng có tổng lớn nhất (in chỉ số hàng và tổng).
3. **[Nâng cao]** Cho $N \le 10^5$ số nguyên dương. Tìm giá trị lớn nhất của $|a_i - a_j|$ mà không dùng 2 vòng lặp lồng nhau.

### 5. Bẫy hay gặp
- Quên xử lý trường hợp dữ liệu input bị xuống dòng bất thường (dùng `sys.stdin.read().split()` giải quyết triệt để).
- Dùng `list.insert(0, x)` hoặc `list.pop(0)` trong vòng lặp gây $O(N^2)$ ngầm.

---

## Buổi 2: Đánh Giá Độ Phức Tạp Thuật Toán & Tối Ưu Trong Python

### 1. Mục tiêu
- Hiểu ký hiệu Big-O: $O(1), O(\log N), O(\sqrt{N}), O(N), O(N \log N), O(N^2), O(2^N)$.
- Biết quy đổi giới hạn $N$ của đề bài sang độ phức tạp cho phép **riêng cho Python** (~$2 \cdot 10^6$ phép tính/giây).

### 2. Bảng tra cứu nhanh giới hạn $N$ (Giới hạn 1 giây - Python)
| Giới hạn $N$ | Độ phức tạp an toàn | Thuật toán tương ứng |
|---|---|---|
| $N \le 20$ | $O(2^N)$ hoặc $O(N!)$ ($N \le 10$) | Quay lui, vét cạn |
| $N \le 500$ | $O(N^2)$ | 2 vòng lặp lồng nhau, DP 2D |
| $N \le 5\,000$ | $O(N^2)$ (viết gọn) hoặc $O(N \log N)$ | Cẩn thận hằng số Python! |
| $N \le 10^5$ | $O(N \log N)$ hoặc $O(N)$ | Sort, Tìm kiếm nhị phân, DP 1D, BFS/DFS |
| $N \le 10^6$ | $O(N)$ | Duyệt 1 vòng, Fast I/O bắt buộc |
| $N \le 10^{12}$ | $O(\sqrt{N})$ hoặc $O(\log N)$ | Số học, Tìm kiếm nhị phân |

### 3. Ví dụ minh họa: Đếm cặp có tổng bằng $K$
So sánh 2 cách tiếp cận với $N = 10^5$:
- Cách 1 ($O(N^2)$): 2 vòng `for` $\rightarrow$ $10^{10}$ phép tính $\rightarrow$ **TLE**.
- Cách 2 ($O(N)$): Dùng `dict` lưu tần suất các phần tử đã gặp.

```python
import sys

def solve():
    data = sys.stdin.read().split()
    n, k = int(data[0]), int(data[1])
    a = list(map(int, data[2:2+n]))
    cnt = {}
    ans = 0
    for x in a:
        ans += cnt.get(k - x, 0)
        cnt[x] = cnt.get(x, 0) + 1
    print(ans)

if __name__ == "__main__":
    solve()
```

### 4. Bài tập phân hóa
1. **[Cơ bản]** Xác định độ phức tạp của 5 đoạn code mẫu cho trước.
2. **[Khá]** Tính tổng $S = 1 + 2 + \dots + N$ với $N \le 10^{15}$ trong $O(1)$.
3. **[Nâng cao]** Cho mảng $N \le 10^5$ số nguyên. Đếm số bộ ba $(i < j < k)$ sao cho $a_i + a_j + a_k = 0$ (hoặc chia hết cho 3) trong $O(N)$ với bài toán chia hết cho 3.

### 5. Bẫy hay gặp
- Nghĩ $N = 10^4$ chạy $O(N^2)$ được như C++: trong Python $10^8$ vòng lặp mất ~5–8 giây $\rightarrow$ **TLE chắc chắn**.
- Dùng phép cộng chuỗi `s += ch` trong vòng lặp $10^5$ lần (nên dùng `list` rồi `"".join(res)`).
