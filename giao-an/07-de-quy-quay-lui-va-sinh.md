# Chuyên Đề 7: Đệ Quy, Quay Lui & Sinh Cấu Hình (Buổi 17 – 19)

> **Mục tiêu chuyên đề**: Giải quyết trọn vẹn các bài toán vét cạn thông minh ($N \le 20$) và lấy điểm subtask 1–2 của các bài khó.

---

## Buổi 17: Tư Duy Đệ Quy & Sinh Nhị Phân / Tổ Hợp

### 1. Kiến thức trọng tâm
- Hai thành phần của đệ quy: **Điều kiện dừng (Base case)** + **Bước chuyển trạng thái (Recursive step)**.
- Sinh dãy nhị phân độ dài $N$ ($O(2^N)$), sinh tổ hợp chập $K$ của $N$ ($O(C_N^K)$).
- Lưu ý trong Python: Luôn đặt `sys.setrecursionlimit(10**6)` nếu độ sâu đệ quy lớn hơn 1000.

### 2. Ví dụ minh họa: Sinh dãy nhị phân độ dài $N$
```python
def gen_binary(n: int):
    x = [0] * n
    def backtrack(i: int):
        if i == n:
            print("".join(map(str, x)))
            return
        for bit in (0, 1):
            x[i] = bit
            backtrack(i + 1)
    backtrack(0)
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** In tất cả dãy nhị phân độ dài $N$; in tất cả tổ hợp chập $K$ của $\{1..N\}$.
2. **[Khá]** Chia $N$ quả táo ($N \le 20$) thành 2 nhóm sao cho chênh lệch tổng khối lượng nhỏ nhất.
3. **[Nâng cao]** Đếm số cách đặt dấu `+` hoặc `-` trước $N \le 20$ số để tổng bằng $S$.

---

## Buổi 18: Quay Lui Sinh Hoán Vị & Bài Toán Lưới (N-Queens, Đi Tuần)

### 1. Kiến thức trọng tâm
- Quay lui với mảng đánh dấu `used[v]` để sinh hoán vị hoặc tìm đường đi không lặp đỉnh.
- Kỹ thuật **đánh dấu đường chéo** trong bài toán $N$ quân hậu: `diag1[r - c]`, `diag2[r + c]`.

### 2. Ví dụ minh họa: Đếm số cách xếp $N$ quân hậu
```python
def total_n_queens(n: int) -> int:
    col = [False] * n
    d1 = [False] * (2 * n)
    d2 = [False] * (2 * n)
    ans = 0
    def backtrack(r: int):
        nonlocal ans
        if r == n:
            ans += 1
            return
        for c in range(n):
            if not col[c] and not d1[r - c + n] and not d2[r + c]:
                col[c] = d1[r - c + n] = d2[r + c] = True
                backtrack(r + 1)
                col[c] = d1[r - c + n] = d2[r + c] = False
    backtrack(0)
    return ans
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Liệt kê tất cả hoán vị của $N$ ($N \le 8$).
2. **[Khá]** Tìm tất cả đường đi từ $(1, 1)$ đến $(N, N)$ trong mê cung có vật cản (chỉ đi xuống/phải hoặc 4 hướng).
3. **[Nâng cao]** Phân tích số $N$ thành tổng các số nguyên dương ($N \le 30$).

---

## Buổi 19: Nhánh Cận (Branch & Bound) Cơ Bản

### 1. Kiến thức trọng tâm
- Tư duy cắt tỉa (Pruning): Nếu giá trị hiện tại + ước lượng phần còn lại **tệ hơn** kết quả tốt nhất `best` đã tìm được $\rightarrow$ `return` ngay!
- Bài toán Người du lịch (TSP) bản nhỏ ($N \le 12$): dùng cận dưới `cur_cost + (n - count) * min_edge`.

### 2. Bài tập phân hóa
1. **[Cơ bản]** Tìm tập con có tổng bằng $S$ (cắt tỉa khi `cur_sum > S` với số dương).
2. **[Khá]** Bài toán chọn đồ vật (Cái túi $N \le 20$) tối ưu bằng nhánh cận.
3. **[Nâng cao]** Bài toán Người du lịch (TSP) với $N \le 12$.

### 3. Bẫy hay gặp
- Quên trả lại trạng thái (`used[v] = False`) sau khi gọi đệ quy quay lui.
- Dùng `list.copy()` hoặc truyền bản sao mảng quá nhiều lần trong nhánh đệ quy làm chậm chương trình.
