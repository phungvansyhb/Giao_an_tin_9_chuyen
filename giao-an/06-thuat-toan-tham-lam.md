# Chuyên Đề 6: Thuật Toán Tham Lam (Buổi 15 – 16)

> **Mục tiêu chuyên đề**: Rèn tư duy chọn phương án tối ưu cục bộ tại mỗi bước và biết cách chứng minh (hoặc phản chứng) để tránh bẫy tham lam sai.

---

## Buổi 15: Tham Lam Kinh Điển (Xếp Lịch, Ghép Cặp, Chọn Đoạn)

### 1. Kiến thức trọng tâm
- **Nguyên lý**: Ở mỗi bước chọn lựa chọn tốt nhất ngay tại thời điểm hiện tại.
- **Bài toán kinh điển**:
  - **Chọn nhiều cuộc họp nhất không giao nhau** (Activity Selection): Sắp xếp tăng dần theo **thời gian kết thúc** `end`, tham lam chọn cuộc họp kết thúc sớm nhất có `start >= last_end`.
  - **Bơm xăng / Đổi tiền tham lam**: Lưu ý khi nào đổi tiền tham lam đúng (hệ tiền chuẩn) và khi nào sai (cần Quy hoạch động).

### 2. Ví dụ minh họa: Xếp lịch phòng họp
```python
def max_meetings(intervals: list[tuple[int, int]]) -> int:
    intervals.sort(key=lambda x: x[1])  # Sắp xếp theo thời gian kết thúc
    cnt = 0
    last_end = -10**18
    for start, end in intervals:
        if start >= last_end:
            cnt += 1
            last_end = end
    return cnt
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Mua tối đa số đồ vật với ngân sách $S$; xếp lịch phòng họp.
2. **[Khá]** Cho $N$ học sinh nam và $M$ học sinh nữ với chiều cao cho trước. Ghép tối đa số cặp sao cho $|h_{nam} - h_{nu}| \le K$.
3. **[Nâng cao]** Phủ đoạn $[0, L]$ bằng ít đoạn $[a_i, b_i]$ nhất có thể.

---

## Buổi 16: Tham Lam Kết Hợp Hàng Đợi Ưu Tiên (`heapq`)

### 1. Kiến thức trọng tâm
- Thư viện `heapq` trong Python mặc định là **Min-Heap** ($O(\log N)$ cho `heappush` và `heappop`).
- Muốn dùng **Max-Heap**: đẩy giá trị âm `-x` vào heap.
- Ứng dụng: Nối dây chi phí nhỏ nhất (Huffman), bài toán lập lịch có thời hạn (Job Scheduling with Deadlines).

### 2. Ví dụ minh họa: Nối $N$ sợi dây chi phí nhỏ nhất
```python
import heapq

def min_connect_cost(ropes: list[int]) -> int:
    heapq.heapify(ropes)
    total_cost = 0
    while len(ropes) > 1:
        a = heapq.heappop(ropes)
        b = heapq.heappop(ropes)
        cost = a + b
        total_cost += cost
        heapq.heappush(ropes, cost)
    return total_cost
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Nối $N$ thanh kim loại với chi phí bằng tổng độ dài 2 thanh nối.
2. **[Khá]** Có $N$ công việc, mỗi việc có thời hạn $d_i$ và lợi nhuận $p_i$ (mỗi việc làm mất 1 đơn vị thời gian). Tìm tổng lợi nhuận lớn nhất.
3. **[Nâng cao]** Bài toán số phòng họp tối thiểu cần thiết để tổ chức toàn bộ $N$ cuộc họp (Sweep line / Min-heap).

### 4. Bẫy hay gặp
- Xếp lịch theo thời gian **bắt đầu** hoặc **độ dài ngắn nhất** thay vì **thời gian kết thúc** (dễ lấy phản ví dụ).
- Quên `heapq` trong Python là Min-Heap khi cần lấy phần tử lớn nhất.
