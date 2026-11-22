# Chuyên Đề 10: Tổng Ôn, Chiến Thuật Làm Bài & Luyện Đề (Buổi 27 – 28)

> **Mục tiêu chuyên đề**: Rèn tâm lý phòng thi, chiến thuật chia thời gian 150 phút và kỹ năng "ăn điểm tối đa theo subtask" bằng Python.

---

## Buổi 27: Chiến Thuật Phòng Thi & Kỹ Năng Lấy Điểm Subtask

### 1. Cấu trúc đề thi chuyên Tin cấp tỉnh điển hình (150 phút, 4–5 bài)
- **Bài 1 (Số học / Mô phỏng cơ bản — 5–6 điểm)**: Bắt buộc làm đúng 100% trong 20–25 phút đầu.
- **Bài 2 (Xâu / Mảng / Sắp xếp / Prefix Sum — 5 điểm)**: Chú ý $N \le 10^5$ phải tối ưu $O(N)$ hoặc $O(N \log N)$.
- **Bài 3 (Tìm kiếm nhị phân / Tham lam / Two Pointers — 5 điểm)**: Nếu chưa ra thuật tối ưu, viết ngay **Subtask 1** (vét cạn $O(N^2)$ hoặc $O(2^N)$) để lấy 30–50% điểm!
- **Bài 4 (Quy hoạch động / Đồ thị — 4–5 điểm)**: Phân tích trạng thái từ nhỏ đến lớn.

### 2. Checklist chống mất điểm oan (Python)
1. Đúng tên file `.INP` / `.OUT` chưa? (Kiểm tra chính tả từng chữ cái!).
2. Đã dùng `sys.stdin.read().split()` cho test lớn chưa?
3. Đã xử lý `N = 0`, `N = 1`, mảng toàn số âm, hoặc không có đáp án (`-1`) chưa?
4. Nếu dùng đệ quy: đã có `sys.setrecursionlimit(10**6)` chưa?
5. Sinh test nhỏ ngẫu nhiên để đối chiếu code tối ưu với code trâu (Stress Testing).

---

## Buổi 28: Thi Thử Đề Tổng Hợp (120 Phút) & Chữa Chi Tiết

### Đề thi thử mẫu (Cấu trúc 4 bài chuẩn Sở GD)
- **Bài 1 — Số nguyên tố đối xứng (Số học)**: Đếm số lượng số vừa là số nguyên tố vừa là số đối xứng trong đoạn $[L, R]$ ($1 \le L \le R \le 10^6$).
- **Bài 2 — Đoạn con cân bằng (Prefix Sum + Dict)**: Cho dãy $N \le 10^5$ chỉ gồm `0` và `1`. Tìm độ dài đoạn con liên tiếp dài nhất có số lượng `0` bằng số lượng `1`. *(Gợi ý: đổi `0` thành `-1`, tìm đoạn tổng bằng `0`)*
- **Bài 3 — Vận chuyển hàng hóa (Binary Search on Answer)**: Có $N \le 10^5$ kiện hàng khối lượng $w_i$. Cần chuyển hết trong tối đa $D$ ngày theo đúng thứ tự. Tìm tải trọng tàu nhỏ nhất.
- **Bài 4 — Robot nhặt xu (DP trên lưới / Đồ thị)**: Lưới $M \times N$ ($M, N \le 1000$) có các ô chứa xu và ô vật cản `#`. Tìm tổng xu lớn nhất đi từ $(1,1)$ tới $(M,N)$.

### Kế hoạch chữa bài
- 90 phút đầu: Học sinh làm bài nghiêm túc trên máy (tính giờ, chấm test).
- 30 phút cuối: Giáo viên chữa từng bài, phân tích lỗi TLE/WA phổ biến và dặn dò trước kỳ thi.
