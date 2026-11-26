# Khung Lộ Trình Tổng Quan: Ôn Thi Chuyên Tin Lớp 9 Vào 10 (Python)

## 1. Thông tin chung
- **Đối tượng**: Học sinh lớp 9 ôn thi vào lớp 10 chuyên Tin học (trình độ đầu vào không đồng đều — có bước ôn nền tảng ngắn gọn trước khi tăng tốc).
- **Mức độ mục tiêu**: Đề thi tuyển sinh chuyên Tin các trường THPT Chuyên cấp tỉnh/thành phố (cân bằng giữa nền tảng thuật toán, kỹ năng cài đặt sạch và tối ưu độ phức tạp).
- **Ngôn ngữ**: Python 3 (lưu ý tối ưu I/O, thư viện chuẩn `math`, `collections`, `bisect`, `heapq`, `sys`).
- **Thời lượng**: **28 buổi** (khoảng 3.5 tháng, 2 buổi/tuần × 120 phút/buổi).

## 2. Cấu trúc chuẩn một buổi học 6 phần (120 phút)
| Phần | Thời gian | Hoạt động | Mục tiêu |
|---|---|---|---|
| **1. Warm-up** | 00' – 05' | Chào hỏi, giới thiệu người dạy | Tạo không khí cởi mở, kết nối lớp học |
| **2. Lead-in** | 05' – 15' | Gợi mở chủ đề qua tình huống / bài toán nhỏ | Kích thích tò mò, liên kết kiến thức cũ |
| **3. Presentation** | 15' – 50' | Nội dung chủ đề (mỗi slide 1 ý chính + nhiều ví dụ) | Hiểu bản chất thuật toán, gạch chân ý trọng tâm |
| **4. Practise** | 50' – 75' | Bài tập có hướng dẫn, tương tác cùng giáo viên | Học sinh nắm cách chuyển ý tưởng thành code Python |
| **5. Production** | 75' – 110' | Bài tập để học sinh tự suy luận $\rightarrow$ Giáo viên chữa | Rèn tư duy độc lập & sửa lỗi TLE/WA tại chỗ |
| **6. Wrap-up** | 110' – 120' | Tóm tắt nội dung bài + Giao BTVN phân hóa | Hệ thống hóa kiến thức & luyện tập ở nhà |

## 3. Lộ trình 28 buổi (10 Chuyên đề)

| Chuyên đề | Số buổi | Nội dung cốt lõi |
|---|---|---|
| **CĐ 0: Tiền nền tảng Python *(tùy chọn đệm)*** | Buổi 0.1 – 0.4 | Dành cho HS chưa vững cú pháp: Biến/kiểu dữ liệu, `if/elif/else` & đọc lỗi, `for/while` & 3 khuôn mẫu vàng, `list`/`str`/`def` ([`00b-tien-nen-tang-python.md`](00b-tien-nen-tang-python.md)) |
| **CĐ 1: Nền tảng Python & Độ phức tạp** | Buổi 1 – 2 | Ôn nhanh cú pháp, Fast I/O, đọc/ghi file `.INP`/`.OUT`, đánh giá $O(N)$ cho Python (~$10^6$–$10^7$ phép/giây) |
| **CĐ 2: Số học & Toán học** | Buổi 3 – 5 | ƯCLN/BCNN, kiểm tra nguyên tố $\sqrt{N}$, Sàng Eratosthenes, phân tích TSNT, đồng dư & lũy thừa nhị phân |
| **CĐ 3: Mảng, Prefix Sum & Hai con trỏ** | Buổi 6 – 8 | Mảng đánh dấu/tần suất, mảng cộng dồn 1D/2D, mảng hiệu, hai con trỏ, cửa sổ trượt |
| **CĐ 4: Xâu ký tự & Dict/Set** | Buổi 9 – 11 | Xử lý xâu nâng cao, chuẩn hóa, đối xứng, bảng băm `dict`/`set`/`Counter`, bài toán đếm cặp |
| **CĐ 5: Sắp xếp & Tìm kiếm nhị phân** | Buổi 12 – 14 | `sort` với `key` tùy biến, `bisect_left`/`bisect_right`, Tìm kiếm nhị phân trên đáp án (BS on Answer) |
| **CĐ 6: Thuật toán Tham lam** | Buổi 15 – 16 | Tư duy chọn tối ưu cục bộ, bài toán xếp lịch, ghép cặp, tham lam kết hợp sắp xếp / `heapq` |
| **CĐ 7: Đệ quy, Quay lui & Sinh** | Buổi 17 – 19 | Thiết lập trạng thái quay lui, sinh nhị phân, hoán vị, tổ hợp, nhánh cận cơ bản & `sys.setrecursionlimit` |
| **CĐ 8: Quy hoạch động (DP)** | Buổi 20 – 23 | Tư duy trạng thái & công thức truy hồi: DP 1D (Fibonacci, bậc thang, đổi tiền), LIS, Knapsack 0/1, DP trên lưới |
| **CĐ 9: Đồ thị cơ bản (BFS/DFS)** | Buổi 24 – 26 | Biểu diễn đồ thị (danh sách kề), DFS/BFS đếm thành phần liên thông, loang trên lưới 2D, đường đi ngắn nhất không trọng số |
| **CĐ 10: Tổng ôn & Luyện đề** | Buổi 27 – 28 | Chiến thuật phân bổ thời gian, lấy điểm từng phần (subtask), giải đề thi thử chuẩn cấu trúc Sở GD |

## 4. Lưu ý đặc thù khi dạy chuyên Tin bằng Python
1. **Hằng số thời gian của Python chậm hơn C++**: Với giới hạn 1 giây, Python an toàn ở khoảng $2 \cdot 10^6$ – $5 \cdot 10^6$ phép tính đơn giản (tối đa $N \le 10^5$ cho $O(N \log N)$, $N \le 10^6$ cho $O(N)$ viết gọn).
2. **Bắt buộc dùng Fast I/O** khi $N \ge 10^4$: `sys.stdin.read().split()` hoặc `sys.stdin.readline()`.
3. **Giới hạn đệ quy mặc định** của Python là `1000`: khi dùng DFS hoặc DP đệ quy nhớ, luôn đặt `sys.setrecursionlimit(10**6)` (hoặc ưu tiên viết vòng lặp / BFS dùng `deque`).
4. **Đọc/ghi file `.INP` / `.OUT`**: Rất nhiều Sở GD cấp tỉnh vẫn chấm bằng file; cần rèn thói quen viết hàm `solve()` độc lập hoặc chuyển hướng `sys.stdin = open(...)`.
