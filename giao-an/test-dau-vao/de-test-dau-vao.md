# Đề Kiểm Tra Đánh Giá Trình Độ Đầu Vào — Ôn Thi Chuyên Tin Lớp 9 Vào 10 (Python)

- **Hình thức**: Làm bài trực tiếp trên **Google Colab** (Python 3).
- **Thời gian làm bài**: **60 – 90 phút** (khuyến nghị 75 phút làm bài + 15 phút giáo viên chấm và trao đổi trực tiếp).
- **Cấu trúc**: 4 bài lập trình, mỗi bài **5.0 điểm** (**Tổng: 20.0 điểm**), phân tầng độ khó tăng dần theo lộ trình 10 chuyên đề trong [`00-tong-quan-lo-trinh.md`](../00-tong-quan-lo-trinh.md).
- **Tệp Google Colab đi kèm**:
  - Dành cho học sinh: [`de-test-dau-vao-hoc-sinh.ipynb`](de-test-dau-vao-hoc-sinh.ipynb)
  - Dành cho giáo viên (hướng dẫn xây dựng thuật toán từng bước + đáp án + bộ chấm tự động): [`cham-bai-va-dap-an-gv.ipynb`](cham-bai-va-dap-an-gv.ipynb)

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

## 3. Hướng dẫn chữa bài & Xây dựng thuật toán từng bước

Phần này giúp giáo viên dẫn dắt học sinh **tự xây dựng thuật toán từ cách làm đơn giản nhất đến lời giải tối ưu** ngay trong buổi đầu (tránh đưa đáp án quá vắn tắt khiến học sinh không hiểu vì sao nghĩ ra được).

---

### 3.1. Xây dựng thuật toán Bài 1: Thống kê điểm thi

1. **Bẫy thường gặp của học sinh**:
   - Sắp xếp giảm dần rồi lấy `scores[1]` $\rightarrow$ **SAI** với `[90, 90, 80]` (trả về `90` thay vì `80`) và lỗi `IndexError` khi danh sách chỉ có 1 phần tử `[70]`.
2. **Cách 1 — Tư duy tách bước trực quan ($O(N)$)**:
   - Lượt 1: Đếm `count_pass` và tìm `max_score`.
   - Lượt 2: Duyệt lại mảng, chỉ xét các điểm **nhỏ hơn hẳn** `max_score` để tìm `second_max` (khởi tạo `second_max = -1`).
3. **Cách 2 — Nâng cấp thành 1 vòng lặp duy nhất ($O(N)$ thời gian, $O(1)$ bộ nhớ)**:
   - Duy trì 2 biến `max_score = -1` và `second_max = -1`.
   - Khi gặp điểm `x`:
     - Nếu `x > max_score`: điểm lớn nhất cũ trở thành lớn thứ hai (`second_max = max_score`), rồi cập nhật `max_score = x`.
     - Ngược lại, nếu `x < max_score` **và** `x > second_max`: cập nhật `second_max = x` *(chú ý điều kiện `x < max_score` để bỏ qua điểm trùng với `max_score`)*.

---

### 3.2. Xây dựng thuật toán Bài 2: Số tam ước

#### Bước 1: Cách làm ngây thơ — Vét cạn theo định nghĩa (Subtask 1: $R \le 10^3$)
- Duyệt từng số $x$ từ $L$ đến $R$.
- Với mỗi $x$, duyệt $d$ từ $1$ đến $x$: nếu $x \bmod d = 0$ thì tăng biến đếm ước. Cuối cùng kiểm tra số ước có bằng `3` hay không.
- **Phân tích nút thắt**: Số phép toán $\approx R^2$. Với $R = 10^5$ mất $10^{10}$ phép toán $\rightarrow$ **TLE**.

#### Bước 2: Cải tiến lần 1 — Đếm ước theo cặp đến $\sqrt{x}$ (Subtask 2: $R \le 10^5$)
- **Nhận xét**: Nếu $d$ là ước của $x$ thì $x / d$ cũng là ước của $x$. Ta chỉ cần duyệt $d$ từ $1$ đến $\lfloor \sqrt{x} \rfloor$:
  - Nếu $d \cdot d = x$: chỉ cộng `1` ước (tránh đếm trùng).
  - Ngược lại: cộng `2` ước ($d$ và $x / d$).
- **Phân tích nút thắt**: Độ phức tạp $O((R - L)\sqrt{R})$. Qua được $R \le 10^5$, nhưng với $R = 10^{12}$ thì chỉ riêng vòng lặp `for x in range(L, R + 1)` đã có $10^{12}$ bước $\rightarrow$ **không thể duyệt từng số $x$ được nữa!**

#### Bước 3: Bước nhảy Toán học — Phát hiện quy luật $X = p^2$ (Chìa khóa Subtask 3: $R \le 10^{12}$)
- **Câu hỏi gợi mở trên lớp**: *"Hãy liệt kê 6 số tam ước đầu tiên: `4, 9, 25, 49, 121, 169`. Em thấy chúng có điểm chung gì?"*
  - Học sinh sẽ thấy: $4 = 2^2,\ 9 = 3^2,\ 25 = 5^2,\ 49 = 7^2,\ 121 = 11^2,\ 169 = 13^2$.
- **Chứng minh chặt chẽ**:
  1. Mọi số $X > 1$ luôn có ít nhất 2 ước là $1$ và $X$. Để $X$ có **đúng 3 ước**, $X$ chỉ được có thêm **đúng 1 ước** $p$ với $1 < p < X$.
  2. Vì $p$ là ước của $X$ nên $X / p$ cũng là ước của $X$ và $1 < X / p < X$. Để không xuất hiện ước thứ 4, bắt buộc $p = X / p \iff X = p^2$.
  3. Nếu $p$ không phải số nguyên tố (tức $p$ có ước $d$ với $1 < d < p$) thì $d$ cũng là ước của $X = p^2$ $\rightarrow$ $X$ có ít nhất 4 ước $\{1, d, p, p^2\}$ (vô lý!).
  4. **Kết luận**: $X$ có đúng 3 ước nguyên dương $\iff X = p^2$ với **$p$ là số nguyên tố**.

#### Bước 4: Quy đổi miền giá trị & Xây dựng Sàng Eratosthenes
- Ta cần đếm số nguyên tố $p$ sao cho:
  $$L \le p^2 \le R \iff \lceil \sqrt{L} \rceil \le p \le \lfloor \sqrt{R} \rfloor$$
- Do $R \le 10^{12}$ nên $\text{hi} = \lfloor \sqrt{R} \rfloor \le 10^6$ — quy mô bài toán giảm từ $10^{12}$ xuống chỉ còn **$10^6$**!
- **Lưu ý tính cận nguyên chính xác**: Dùng `math.isqrt` thay vì `math.sqrt` để tránh sai số số thực dấu phẩy động:
  - `lo = math.isqrt(L)`; nếu `lo * lo < L` thì `lo += 1`.
  - `hi = math.isqrt(R)`.
- **Dựng Sàng Eratosthenes tường minh đến `hi`**:
  1. Tạo mảng `is_prime = [True] * (hi + 1)`, đánh dấu `is_prime[0] = is_prime[1] = False`.
  2. Duyệt $p$ từ $2$ đến $\lfloor \sqrt{\text{hi}} \rfloor$: nếu `is_prime[p]` là `True`, duyệt các bội của $p$ bắt đầu từ $p^2$ (`p*p, p*p + p, ... <= hi`) và đánh dấu `False`. *(Giải thích: các bội nhỏ hơn $p^2$ như $2p, 3p, \dots, (p-1)p$ đã bị các số nguyên tố nhỏ hơn $p$ gạch từ trước rồi.)*
  3. Cuối cùng, đếm các giá trị $p \in [\max(2, \text{lo}), \text{hi}]$ mà `is_prime[p] == True`.
- **Độ phức tạp**: $O(\sqrt{R} \log \log \sqrt{R})$ — chạy chưa đến `0.15 giây` trong Python với $R = 10^{12}$.

---

### 3.3. Xây dựng thuật toán Bài 3: Đoạn con chia hết cho $K$

#### Bước 1: Cách làm ngây thơ 3 vòng lặp ($O(N^3)$) và 2 vòng lặp ($O(N^2)$ — Subtask 1)
- **Cách 1a ($O(N^3)$)**: Duyệt cặp `(l, r)` rồi viết thêm vòng lặp thứ 3 tính tổng từ `l` đến `r`.
- **Cách 1b ($O(N^2)$)**: Cố định điểm đầu `l`, cho điểm cuối `r` chạy từ `l` đến `N - 1` và cộng dồn `tong += arr[r]`. Nếu `tong % K == 0` thì tăng đáp án.
- **Phân tích nút thắt**: Với $N = 500$, $O(N^2) \approx 1.25 \cdot 10^5$ phép toán (qua Subtask 1). Nhưng với $N = 10^5$, cần $\approx 5 \cdot 10^9$ phép toán $\rightarrow$ **TLE**.

#### Bước 2: Bước nhảy 1 — Biểu diễn tổng đoạn bằng Mảng cộng dồn (Prefix Sum)
- Tạo mảng cộng dồn $P$ gồm $N + 1$ phần tử:
  - $P[0] = 0$
  - $P[i] = \text{arr}[0] + \text{arr}[1] + \dots + \text{arr}[i - 1]$ (tổng $i$ phần tử đầu tiên).
- Khi đó, tổng đoạn con liên tiếp từ chỉ số `l` đến `r` luôn viết được thành **hiệu của đúng 2 phần tử**:
  $$S(l, r) = P[r + 1] - P[l] \quad (0 \le l < r + 1 \le N)$$

#### Bước 3: Bước nhảy 2 — Biến đổi Đồng dư + Đếm tần suất (Chìa khóa $O(N)$)
- Điều kiện chia hết cho $K$ trở thành:
  $$(P[j] - P[i]) \vdots K \iff P[j] \bmod K = P[i] \bmod K \quad (0 \le i < j \le N)$$
- **Ý nghĩa trực quan**: Hai tổng tiền tố có hiệu chia hết cho $K$ **khi và chỉ khi** chúng có **cùng số dư** khi chia cho $K$!
- **Tối ưu cách đếm**: Khi đang đứng ở vị trí $j$ với số dư $r = P[j] \bmod K$, thay vì quay ngược lại duyệt mọi $i < j$ để đếm có bao nhiêu $P[i]$ có cùng số dư $r$, ta lưu sẵn một từ điển `dem_du[r]` cho biết **số dư `r` đã xuất hiện bao nhiêu lần trước đó**.
  - Cộng thẳng `dem_du[r]` vào đáp án (`ans += dem_du.get(r, 0)`).
  - Sau đó tăng `dem_du[r]` thêm `1`.
- **Giải thích bẫy quan trọng nhất (`dem_du = {0: 1}`)**:
  - Trước khi duyệt mảng, ta đã có $P[0] = 0$ mang số dư `0`. Nếu quên khởi tạo `{0: 1}`, ta sẽ **bỏ sót toàn bộ các đoạn con bắt đầu ngay từ đầu mảng** `arr[0..r]` có tổng chia hết cho $K$!
- **Lưu ý số âm trong Python**: Với $K > 0$, toán tử `%` trong Python luôn trả về số dư thuộc $[0, K - 1]$ kể cả khi số bị chia âm (ví dụ `(-2) % 5 == 3`), không cần cộng thêm $K$ như C++.

#### Bước 4: Minh họa chạy tay trên `arr = [4, 5, 0, -2, -3, 1], K = 5`

| Bước | Phần tử `x` | Tổng tiền tố `P` | Số dư `r = P % 5` | Số lần `r` đã gặp trước đó | `ans` tích lũy | `dem_du` sau bước |
|---|---|---|---|---|---|---|
| Khởi tạo | — | `0` ($P_0$) | `0` | — | `0` | `{0: 1}` |
| 1 | `4` | `4` | `4` | `0` | `0` | `{0: 1, 4: 1}` |
| 2 | `5` | `9` | `4` | `1` *(đoạn `[5]`)* | `1` | `{0: 1, 4: 2}` |
| 3 | `0` | `9` | `4` | `2` *(đoạn `[5,0]`, `[0]`)* | `3` | `{0: 1, 4: 3}` |
| 4 | `-2` | `7` | `2` | `0` | `3` | `{0: 1, 4: 3, 2: 1}` |
| 5 | `-3` | `4` | `4` | `3` *(thêm 3 đoạn)* | `6` | `{0: 1, 4: 4, 2: 1}` |
| 6 | `1` | `5` | `0` | `1` *(đoạn cả mảng nhờ $P_0$)* | **`7`** | `{0: 2, 4: 4, 2: 1}` |

- **Độ phức tạp**: $O(N)$ thời gian, $O(\min(N, K))$ bộ nhớ.

---

### 3.4. Xây dựng thuật toán Bài 4: Thu thập đá quý

#### Bước 1: Thử và bác bỏ các ý tưởng Tham lam (Greedy Trap)
Trước khi nói tới Quy hoạch động, giáo viên nên hỏi học sinh: *"Em có nghĩ cách chọn tham lam nào không?"* và dùng phản ví dụ để học sinh tự thấy vì sao tham lam sai:
- **Tham lam 1** (*Tính tổng các hang vị trí chẵn và tổng vị trí lẻ, lấy lớn hơn*):
  - Phản ví dụ: `gems = [10, 1, 1, 10]` $\rightarrow$ chẵn = `11`, lẻ = `11`, nhưng đáp án đúng là `10 + 10 = 20` (bỏ qua **2** hang liên tiếp ở giữa!).
- **Tham lam 2** (*Luôn chọn hang điểm lớn nhất còn lại, rồi loại 2 hang kề nó*):
  - Phản ví dụ: `gems = [5, 6, 5]` $\rightarrow$ chọn `6` chỉ được `6`, nhưng bỏ `6` chọn hai bên được `5 + 5 = 10`!

#### Bước 2: Tư duy Đệ quy / Quay lui — Phân tích lựa chọn (Subtask 1: $N \le 20$)
- Gọi `solve(i)` là **tổng năng lượng lớn nhất thu được khi chỉ xét các hang từ `0` đến `i`**.
- Đứng trước hang `i`, ta chỉ có **đúng 2 lựa chọn loại trừ nhau**:
  1. **BỎ hang `i`**: kết quả tốt nhất là kết quả khi xét đến hang `i - 1` $\rightarrow$ `solve(i - 1)`.
  2. **CHỌN hang `i`**: vì không được chọn hang `i - 1`, nên trước đó chỉ được chọn tối đa đến hang `i - 2` $\rightarrow$ `solve(i - 2) + gems[i]`.
- Công thức truy hồi:
  $$\text{solve}(i) = \max\big(\text{solve}(i - 1),\ \text{solve}(i - 2) + \text{gems}[i]\big)$$
- Trường hợp cơ sở: Nếu $i < 0$ (hết hang để xét) $\rightarrow$ trả về `0` *(đồng thời đảm bảo nếu mọi hang đều âm thì đáp án vẫn là `0` — không chọn hang nào)*.
- **Phân tích nút thắt**: Mỗi lần gọi `solve(i)` tách thành 2 nhánh `solve(i-1)` và `solve(i-2)` $\rightarrow$ độ phức tạp $O(2^N)$, tính lặp lại cùng một bài toán con vô số lần $\rightarrow$ chỉ qua Subtask 1 ($N \le 20$).

#### Bước 3: Bước nhảy sang Quy hoạch động bằng mảng `dp` (Subtask 2: $N \le 10^5$)
- **Ý tưởng**: Thay vì đệ quy tính lại từ trên xuống, ta lập bảng `dp` có $N + 1$ ô và tính dần từ trái sang phải (mỗi bài toán con chỉ tính **đúng 1 lần**!).
- **Định nghĩa trạng thái**:
  - `dp[k]` = tổng năng lượng lớn nhất khi xét **$k$ hang đầu tiên** (`gems[0 .. k-1]`).
- **Cơ sở**:
  - `dp[0] = 0` *(0 hang $\rightarrow$ không chọn gì)*.
  - `dp[1] = max(0, gems[0])` *(1 hang đầu: nếu dương thì lấy, nếu âm thì bỏ để giữ `0`)*.
- **Công thức chuyển trạng thái** (với $k$ từ $2$ đến $N$, đang xét hang `gems[k - 1]`):
  $$\text{dp}[k] = \max\big(\underbrace{\text{dp}[k - 1]}_{\text{bỏ hang } k-1},\ \underbrace{\text{dp}[k - 2] + \text{gems}[k - 1]}_{\text{chọn hang } k-1}\big)$$
- **Đáp án**: `dp[N]`.

#### Bước 4: Minh họa chạy tay bảng `dp` trên `gems = [-2, 10, -5, 8, -1, 7]`

| `k` | Hang đang xét `gems[k-1]` | Bỏ hang: `dp[k-1]` | Chọn hang: `dp[k-2] + gems[k-1]` | `dp[k] = max(...)` | Quyết định tối ưu |
|---|---|---|---|---|---|
| `0` | — | — | — | **`0`** | Không có hang |
| `1` | `-2` | `0` | `-2` | **`0`** | Bỏ `-2` |
| `2` | `10` | `0` | `0 + 10 = 10` | **`10`** | Chọn `10` |
| `3` | `-5` | `10` | `0 + (-5) = -5` | **`10`** | Bỏ `-5` |
| `4` | `8` | `10` | `10 + 8 = 18` | **`18`** | Chọn `8` (`10 + 8`) |
| `5` | `-1` | `18` | `10 + (-1) = 9` | **`18`** | Bỏ `-1` |
| `6` | `7` | `18` | `18 + 7 = 25` | **`25`** | Chọn `7` (`10 + 8 + 7`) |

#### Bước 5: Tối ưu bộ nhớ (tùy chọn cho học sinh khá — $O(N) \to O(1)$)
- Quan sát công thức: để tính `dp[k]`, ta chỉ cần đúng 2 ô liền trước là `dp[k-1]` và `dp[k-2]`. Do đó sau khi học sinh đã hiểu rõ mảng `dp`, có thể giới thiệu cách nén thành 2 biến `prev2, prev1`.

---

## 4. Hướng dẫn phân loại trình độ đầu vào & Điều chỉnh lộ trình 28 buổi

Sau khi chấm điểm trên Google Colab, giáo viên đối chiếu điểm số và **hành vi làm bài** của học sinh theo bảng sau:

| Mức trình độ | Điểm tổng (/20) | Dấu hiệu nhận biết | Chiến lược điều chỉnh lộ trình 28 buổi |
|---|---|---|---|
| **Mức 1 — Mới bắt đầu / Hổng cơ bản** | `0 – 5.5` | Lúng túng cú pháp Python, sai trường hợp biên Bài 1, chưa biết viết vòng lặp lồng để lấy điểm Subtask 1 Bài 2–3. | Dành thêm 2–3 buổi củng cố **CĐ 1** (cú pháp, `list`, hàm, tư duy vét cạn trước khi tối ưu). Chưa vội học CĐ 8–9 sớm. |
| **Mức 2 — Có nền tảng lập trình, chưa có tư duy chuyên** | `6.0 – 11.5` | Làm tốt Bài 1, ăn được Subtask 1–2 Bài 2 và Subtask 1 Bài 3 bằng vét cạn $O(N^2)$, chưa tối ưu được $N = 10^5$ hay $R = 10^{12}$. | **Đúng chuẩn lộ trình 28 buổi**: dạy nhanh CĐ 1 (1 buổi), tập trung sâu vào **CĐ 2 (Số học), CĐ 3 (Prefix Sum), CĐ 4 (`dict`/`set`), CĐ 5 (Binary Search)** để chuyển từ tư duy vét cạn sang tối ưu độ phức tạp. |
| **Mức 3 — Khá, đã tiếp xúc thuật toán** | `12.0 – 16.0` | Làm trọn Bài 1–2–3 (hoặc biết Sàng/Prefix Sum + ăn Subtask 1 Bài 4 bằng Quay lui), bắt đầu vướng ở Quy hoạch động. | Rút gọn CĐ 1–4 (chỉ ôn mẹo Python Fast I/O & edge cases), dồn thời gian vào **CĐ 5 (BS on Answer), CĐ 6 (Tham lam), CĐ 7 (Quay lui), CĐ 8 (DP) và CĐ 9 (BFS/DFS)**. |
| **Mức 4 — Tốt / Nhắm mục tiêu Top chuyên** | `16.5 – 20.0` | Giải tối ưu cả 4 bài trong < 60 phút, code gọn sạch, xử lý tốt số âm & biên lớn. | Bỏ qua phần cơ bản CĐ 1–4, chuyển thẳng sang bài tập nâng cao của **CĐ 5–9** và tăng số lượng đề thi thật của Sở GD (Hà Nội, TP.HCM, ĐHKHTN, PTNK) ở **CĐ 10**. |

---

## 5. Lưu ý tổ chức test trên Google Colab (Buổi 1)

1. **Tắt hỗ trợ AI trên Colab (quan trọng!)**: Trước khi làm bài, nhắc học sinh vào `Tools` $\rightarrow$ `Settings` $\rightarrow$ `AI Assistance` $\rightarrow$ bật **Hide generative AI features** để đánh giá đúng thực lực.
2. **Chia sẻ file cho học sinh**:
   - Upload file [`de-test-dau-vao-hoc-sinh.ipynb`](de-test-dau-vao-hoc-sinh.ipynb) lên Google Drive của giáo viên $\rightarrow$ mở bằng Google Colab $\rightarrow$ chia sẻ quyền **Người xem (Viewer)**.
   - Học sinh mở link $\rightarrow$ `File` $\rightarrow$ `Save a copy in Drive` để làm trên bản sao của mình.
3. **Cách chấm nhanh cuối buổi**:
   - Học sinh gửi link Colab (hoặc copy 4 hàm `bai1`, `bai2`, `bai3`, `bai4`) cho giáo viên.
   - Giáo viên dán 4 hàm đó vào ô tương ứng trong [`cham-bai-va-dap-an-gv.ipynb`](cham-bai-va-dap-an-gv.ipynb) và bấm `Runtime` $\rightarrow$ `Run all` để tự động chấm điểm từng Subtask, đo thời gian chạy và xuất báo cáo xếp loại ngay tại chỗ!
