---
theme: default
title: "CĐ 10: Tổng Ôn & Luyện Đề"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 10 • BUỔI 27–28</div>

# TỔNG ÔN, CHIẾN THUẬT & LUYỆN ĐỀ

<div class="brutal-card">
  Chiến thuật 150 phút • <u>Ăn điểm Subtask</u> • Đề thi thử tổng hợp
</div>

---

# 1. WARM-UP: CHÀO HỎI & TÂM LÝ PHÒNG THI

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào các chiến binh! Chúng ta đã đi tới <u>2 buổi cuối cùng</u> trước kỳ thi!</li>
    <li><strong>Chia sẻ nhanh:</strong> Điều gì khiến các em lo lắng nhất khi bước vào phòng thi?</li>
  </ul>
</div>

---

# 2. LEAD-IN: TẠI SAO BẠN GIỎI VẪN RỚT, BẠN VỪA VẪN ĐẬU?

<div class="brutal-card brutal-card-cyan">
  <p>Trong phòng thi 150 phút, thắng thua nằm ở <u>chiến thuật phân bổ thời gian</u>:</p>
  <p>Không bỏ sót điểm dễ ở Bài 1–2 và biết <strong>lấy điểm Subtask</strong> ở Bài 3–4!</p>
</div>

---

# 3. PRESENTATION (Ý 1): CHIẾN THUẬT 150 PHÚT

| Bài thi | Dạng thường gặp | Thời gian | Mục tiêu |
|---|---|---|---|
| **Bài 1** | Số học / Mô phỏng | 20–25 phút | <u>100% điểm</u> |
| **Bài 2** | Xâu / Mảng / Sort | 30–35 phút | <u>100% điểm</u> |
| **Bài 3** | Nhị phân / Tham lam | 40–45 phút | Subtask → Tối ưu |
| **Bài 4** | DP / Đồ thị | 40–45 phút | Subtask → Tối ưu |

---

# 3. PRESENTATION (Ý 2): CHECKLIST CHỐNG MẤT ĐIỂM OAN

<div class="brutal-card brutal-card-lime">
  <ol>
    <li><u>Tên file I/O:</u> Đúng chính tả <code>BAI1.INP</code> / <code>BAI1.OUT</code> chưa?</li>
    <li><u>Fast I/O:</u> Đã dùng <code>sys.stdin.read().split()</code> chưa?</li>
    <li><u>Biên đặc biệt:</u> Đã test <code>N = 0, 1</code>, số âm, đáp án <code>-1</code> chưa?</li>
    <li><u>Đệ quy:</u> Đã có <code>sys.setrecursionlimit(10**6)</code> chưa?</li>
  </ol>
</div>

---

# 4. PRACTISE: PHÂN TÍCH ĐỀ MẪU CÙNG GIÁO VIÊN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Ví dụ Bài 2 (Đoạn con cân bằng):</strong> Cho dãy nhị phân <code>N ≤ 10⁵</code>. Tìm đoạn dài nhất có số <code>0</code> = số <code>1</code>.</p>
  <p><strong>Gợi ý tương tác:</strong> Đổi <code>0 → -1</code>, bài toán trở thành tìm đoạn dài nhất có <u>tổng bằng 0</u> (Prefix Sum + <code>dict</code>)!</p>
</div>

---

# 5. PRODUCTION: THI THỬ ĐỀ TỔNG HỢP (BUỔI 28)

<div class="brutal-card brutal-card-pink">
  <p><strong>Học sinh tự làm 4 bài (90 phút) → Giáo viên chấm &amp; chữa (30 phút):</strong></p>
  <ol>
    <li><strong>Bài 1:</strong> Đếm số nguyên tố đối xứng trong <code>[L, R]</code> (<code>R ≤ 10⁶</code>).</li>
    <li><strong>Bài 2:</strong> Đoạn con cân bằng (<code>N ≤ 10⁵</code>).</li>
    <li><strong>Bài 3:</strong> Vận chuyển hàng hóa trong <code>≤ D</code> ngày (BS on Answer).</li>
    <li><strong>Bài 4:</strong> Robot nhặt xu trên lưới <code>M × N ≤ 1000</code> (DP lưới).</li>
  </ol>
</div>

---

# 6. WRAP-UP: TỔNG KẾT KHÓA HỌC & LỜI CHÚC

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Ghi nhớ cuối cùng:</u> Đọc kỹ đề → Ước lượng <code>O(N)</code> → Viết sạch → Tự sinh test nhỏ kiểm tra!</li>
    <li>Chúc các em bình tĩnh, tự tin và <strong>đạt kết quả cao nhất</strong> trong kỳ thi Chuyên Tin!</li>
  </ul>
</div>
