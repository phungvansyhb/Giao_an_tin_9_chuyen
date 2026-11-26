# Đề Kiểm Tra Đánh Giá Trình Độ Đầu Vào — Ôn Thi Chuyên Tin Lớp 9 Vào 10 (Python)

- **Hình thức**: Làm bài trực tiếp trên **Google Colab** (Python 3).
- **Thời gian làm bài**: **60 – 90 phút** (khuyến nghị 75 phút làm bài + 15 phút giáo viên chấm và trao đổi trực tiếp).
- **Cấu trúc**: 4 bài lập trình, mỗi bài **5.0 điểm** (**Tổng: 20.0 điểm**), phân tầng độ khó tăng dần theo lộ trình 10 chuyên đề trong [`00-tong-quan-lo-trinh.md`](../00-tong-quan-lo-trinh.md).
- **Tệp Google Colab đi kèm**:
  - Dành cho học sinh: [`de-test-dau-vao-hoc-sinh.ipynb`](de-test-dau-vao-hoc-sinh.ipynb)
  - Dành cho giáo viên (đáp án + bộ test chấm tự động có đo thời gian): [`cham-bai-va-dap-an-gv.ipynb`](cham-bai-va-dap-an-gv.ipynb)

---

## 1. Ma trận đánh giá năng lực 4 bài

| Bài | Tên bài | Mức độ | Chuyên đề đo lường | Kỹ năng & Bẫy kiểm tra | Phân bổ điểm (Subtask) |
|---|---|---|---|---|---|
| **Bài 1** | Thống kê điểm thi (`bai1`) | Cơ bản | CĐ 1: Python cơ bản & xử lý biên | Vòng lặp, `list`, tìm lớn thứ 2 **phân biệt**, xử lý biên `-1` | Subtask 1 ($N \le 10^3$, điểm khác nhau): **3.0đ**<br>Subtask 2 ($N \le 10^5$, có trùng lặp): **2.0đ** |
| **Bài 2** | Số tam ước (`bai2`) | Trung bình | CĐ 2: Số học & Sàng nguyên tố | Phân tích $X = p^2$, Sàng Eratosthenes đến $\sqrt{R} \le 10^6$, dùng `math.isqrt` | Subtask 1 ($R \le 10^3$): **1.5đ**<br>Subtask 2 ($R \le 10^5$): **1.5đ**<br>Subtask 3 ($R \le 10^{12}$): **2.0đ** |
| **Bài 3** | Đoạn con chia hết cho $K$ (`bai3`) | Khá | CĐ 3 & CĐ 4: Prefix Sum + `dict` | Mảng cộng dồn, đồng dư số âm trong Python, tối ưu $O(N^2) \to O(N)$ | Subtask 1 ($N \le 500$): **2.0đ**<br>Subtask 2 ($N \le 10^5$): **3.0đ** |
| **Bài 4** | Thu thập đá quý (`bai4`) | Nâng cao | CĐ 7 & CĐ 8: Quay lui $\to$ Quy hoạch động | Tránh bẫy tham lam, xử lý giá trị âm, chuyển từ Quay lui $O(2^N)$ sang DP $O(N)$ | Subtask 1 ($N \le 20$): **2.0đ**<br>Subtask 2 ($N \le 10^5$): **3.0đ** |

---

## 2. Nội dung chi tiết 4 bài

### Bài 1: Thống kê điểm thi (5.0 điểm)

**Đề bài**:
Cho một danh sách `scores` gồm $N$ số nguyên ($1 \le N \le 10^5$, $0 \le \text{scores}[i] \le 100$) biểu diễn điểm kiểm tra của $N$ học sinh.

Hãy hoàn thành hàm `bai1(scores)` trả về một `tuple` gồm 3 số nguyên `(count_pass, max_score, second_max)`:
1. `count_pass`: số lượng học sinh đạt từ `50` điểm trở lên (`>= 50`).
2. `max_score`: điểm cao nhất trong danh sách.
3. `second_max`: điểm **cao thứ hai phân biệt** (giá trị lớn nhất nhưng **nhỏ hơn hẳn** `max_score`). Nếu không tồn tại (mọi phần tử trong `scores` đều bằng nhau), trả về `-1`.

**Ví dụ**:
| Input (`scores`) | Output | Giải thích |
|---|---|---|
| `[45, 90, 80, 90, 50]` | `(4, 90, 80)` | Có 4 điểm $\ge 50$; lớn nhất là 90; lớn thứ hai phân biệt là 80 |
| `[70, 70, 70]` | `(3, 70, -1)` | Tất cả đều là 70 nên không có điểm cao thứ hai phân biệt |
| `[10, 20, 30]` | `(0, 30, 20)` | Không có học sinh nào đạt $\ge 50$ |

**Ràng buộc & Subtask**:
- **Subtask 1 (3.0 điểm)**: $1 \le N \le 1\,000$, các phần tử trong `scores` đôi một khác nhau.
- **Subtask 2 (2.0 điểm)**: $1 \le N \le 10^5$, có thể có nhiều phần tử trùng giá trị.

---

### Bài 2: Số tam ước (5.0 điểm)

**Đề bài**:
Một số nguyên dương $X$ được gọi là **số tam ước** nếu $X$ có **đúng 3 ước nguyên dương phân biệt**.
- Ví dụ: $4$ có các ước $\{1, 2, 4\}$ (là số tam ước); $9$ có các ước $\{1, 3, 9\}$ (là số tam ước); $6$ có các ước $\{1, 2, 3, 6\}$ (không phải).

Cho hai số nguyên dương $L, R$ ($1 \le L \le R \le 10^{12}$). Hãy hoàn thành hàm `bai2(L, R)` trả về số lượng **số tam ước** nằm trong đoạn $[L, R]$ (tính cả $L$ và $R$).

**Ví dụ**:
| Input (`L, R`) | Output | Giải thích |
|---|---|---|
| `L = 1, R = 10` | `2` | Các số tam ước là `4`, `9` |
| `L = 10, R = 50` | `2` | Các số tam ước là `25`, `49` |
| `L = 1, R = 3` | `0` | Không có số nào có đúng 3 ước |

**Ràng buộc & Subtask**:
- **Subtask 1 (1.5 điểm)**: $1 \le L \le R \le 10^3$.
- **Subtask 2 (1.5 điểm)**: $1 \le L \le R \le 10^5$.
- **Subtask 3 (2.0 điểm)**: $1 \le L \le R \le 10^{12}$ (giới hạn thời gian: 1 giây/test).

---

### Bài 3: Đoạn con chia hết cho $K$ (5.0 điểm)

**Đề bài**:
Cho danh sách `arr` gồm $N$ số nguyên ($1 \le N \le 10^5$, $-10^9 \le \text{arr}[i] \le 10^9$) và một số nguyên dương $K$ ($1 \le K \le 10^5$).

Hãy hoàn thành hàm `bai3(arr, K)` đếm số lượng **đoạn con liên tiếp** (gồm ít nhất 1 phần tử) của `arr` có tổng các phần tử **chia hết cho $K$**.

**Ví dụ**:
| Input (`arr, K`) | Output | Giải thích |
|---|---|---|
| `arr = [4, 5, 0, -2, -3, 1], K = 5` | `7` | Các đoạn: `[5]`, `[5,0]`, `[0]`, `[5,0,-2,-3]`, `[0,-2,-3]`, `[-2,-3]`, `[4,5,0,-2,-3,1]` |
| `arr = [1, 2, 3], K = 3` | `3` | Các đoạn: `[1, 2]`, `[3]`, `[1, 2, 3]` |
| `arr = [5], K = 9` | `0` | Không có đoạn con nào có tổng chia hết cho 9 |

**Ràng buộc & Subtask**:
- **Subtask 1 (2.0 điểm)**: $1 \le N \le 500$.
- **Subtask 2 (3.0 điểm)**: $1 \le N \le 10^5$ (giới hạn thời gian: 1 giây/test).

---

### Bài 4: Thu thập đá quý (5.0 điểm)

**Đề bài**:
Có $N$ hang động xếp thẳng hàng, đánh số từ $0$ đến $N - 1$. Hang thứ $i$ chứa viên đá quý mang giá trị năng lượng `gems[i]` ($-10^9 \le \text{gems}[i] \le 10^9$; giá trị âm nghĩa là hang có bẫy làm mất năng lượng).

Bạn được quyền chọn vào một số hang bất kỳ (có thể **không chọn hang nào**, khi đó tổng năng lượng bằng `0`) với điều kiện **không được chọn hai hang đứng kề nhau**.

Hãy hoàn thành hàm `bai4(gems)` trả về **tổng năng lượng lớn nhất** có thể thu được.

**Ví dụ**:
| Input (`gems`) | Output | Giải thích |
|---|---|---|
| `[5, 6, 5]` | `10` | Chọn hang 0 và hang 2: $5 + 5 = 10$ (lưu ý: chọn 6 trước sẽ chỉ được 6) |
| `[10, 1, 1, 10]` | `20` | Chọn hang 0 và hang 3: $10 + 10 = 20$ |
| `[-5, -2, -10]` | `0` | Không chọn hang nào |
| `[-2, 10, -5, 8, -1, 7]` | `25` | Chọn hang 1, 3, 5: $10 + 8 + 7 = 25$ |

**Ràng buộc & Subtask**:
- **Subtask 1 (2.0 điểm)**: $1 \le N \le 20$.
- **Subtask 2 (3.0 điểm)**: $1 \le N \le 10^5$ (giới hạn thời gian: 1 giây/test).

---

## 3. Hướng dẫn phân loại trình độ đầu vào & Điều chỉnh lộ trình 28 buổi

Sau khi chấm điểm trên Google Colab, giáo viên đối chiếu điểm số và **hành vi làm bài** của học sinh theo bảng sau:

| Mức trình độ | Điểm tổng (/20) | Dấu hiệu nhận biết | Chiến lược điều chỉnh lộ trình 28 buổi |
|---|---|---|---|
| **Mức 1 — Mới bắt đầu / Hổng cơ bản** | `0 – 5.5` | Lúng túng cú pháp Python, sai trường hợp biên Bài 1, chưa biết viết vòng lặp lồng để lấy điểm Subtask 1 Bài 2–3. | Dành thêm 2–3 buổi củng cố **CĐ 1** (cú pháp, `list`, hàm, tư duy vét cạn trước khi tối ưu). Chưa vội học CĐ 8–9 sớm. |
| **Mức 2 — Có nền tảng lập trình, chưa có tư duy chuyên** | `6.0 – 11.5` | Làm tốt Bài 1, ăn được Subtask 1–2 Bài 2 và Subtask 1 Bài 3 bằng vét cạn $O(N^2)$, chưa tối ưu được $N = 10^5$ hay $R = 10^{12}$. | **Đúng chuẩn lộ trình 28 buổi**: dạy nhanh CĐ 1 (1 buổi), tập trung sâu vào **CĐ 2 (Số học), CĐ 3 (Prefix Sum), CĐ 4 (`dict`/`set`), CĐ 5 (Binary Search)** để chuyển từ tư duy vét cạn sang tối ưu độ phức tạp. |
| **Mức 3 — Khá, đã tiếp xúc thuật toán** | `12.0 – 16.0` | Làm trọn Bài 1–2–3 (hoặc biết Sàng/Prefix Sum + ăn Subtask 1 Bài 4 bằng Quay lui), bắt đầu vướng ở Quy hoạch động. | Rút gọn CĐ 1–4 (chỉ ôn mẹo Python Fast I/O & edge cases), dồn thời gian vào **CĐ 5 (BS on Answer), CĐ 6 (Tham lam), CĐ 7 (Quay lui), CĐ 8 (DP) và CĐ 9 (BFS/DFS)**. |
| **Mức 4 — Tốt / Nhắm mục tiêu Top chuyên** | `16.5 – 20.0` | Giải tối ưu cả 4 bài trong < 60 phút, code gọn sạch, xử lý tốt số âm & biên lớn. | Bỏ qua phần cơ bản CĐ 1–4, chuyển thẳng sang bài tập nâng cao của **CĐ 5–9** và tăng số lượng đề thi thật của Sở GD (Hà Nội, TP.HCM, ĐHKHTN, PTNK) ở **CĐ 10**. |

---

## 4. Lưu ý tổ chức test trên Google Colab (Buổi 1)

1. **Tắt hỗ trợ AI trên Colab (quan trọng!)**: Trước khi làm bài, nhắc học sinh vào `Tools` $\rightarrow$ `Settings` $\rightarrow$ `AI Assistance` $\rightarrow$ tắt `Show AI-powered inline completions` và `Hide generative AI features` (chọn bật ẩn AI) để đánh giá đúng thực lực.
2. **Chia sẻ file cho học sinh**:
   - Upload file [`de-test-dau-vao-hoc-sinh.ipynb`](de-test-dau-vao-hoc-sinh.ipynb) lên Google Drive của giáo viên $\rightarrow$ mở bằng Google Colab $\rightarrow$ chia sẻ quyền **Người xem (Viewer)**.
   - Học sinh mở link $\rightarrow$ `File` $\rightarrow$ `Save a copy in Drive` để làm trên bản sao của mình.
3. **Cách chấm nhanh cuối buổi**:
   - Học sinh gửi link Colab (hoặc copy 4 hàm `bai1`, `bai2`, `bai3`, `bai4`) cho giáo viên.
   - Giáo viên dán 4 hàm đó vào ô tương ứng trong [`cham-bai-va-dap-an-gv.ipynb`](cham-bai-va-dap-an-gv.ipynb) và bấm `Runtime` $\rightarrow$ `Run all` để tự động chấm điểm từng Subtask, đo thời gian chạy và xuất báo cáo xếp loại ngay tại chỗ!
