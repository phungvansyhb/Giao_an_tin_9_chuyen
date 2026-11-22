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
  <strong>MỤC TIÊU:</strong> Tối đa hóa điểm số trong 150 phút • Kỹ thuật ăn điểm Subtask • Checklist chống mất điểm oan
</div>

---

# 1. CHIẾN THUẬT PHÂN BỔ THỜI GIAN (150 PHÚT)

| Bài thi | Dạng thường gặp | Thời gian | Mục tiêu |
|---|---|---|---|
| **Bài 1** | Số học / Mô phỏng cơ bản | 20–25 phút | **100% điểm** (làm chắc tay) |
| **Bài 2** | Xâu / Mảng / Prefix Sum / Sort | 30–35 phút | **100% điểm** (chú ý `O(N log N)`) |
| **Bài 3** | Nhị phân / Tham lam / 2 Con trỏ | 40–45 phút | Tối ưu hoặc lấy **Subtask 1–2** |
| **Bài 4** | Quy hoạch động / Đồ thị | 40–45 phút | Subtask vét cạn trước, DP sau |

<div class="brutal-card brutal-card-lime">
  <strong>NGUYÊN TẮC VÀNG:</strong> Không kẹt quá 20 phút ở 1 ý tưởng! Viết code trâu <code>O(N²)</code>/<code>O(2ⁿ)</code> để ăn chắc điểm Subtask trước khi tối ưu.
</div>

---

# 2. CHECKLIST 5 ĐIỂM CHỐNG MẤT ĐIỂM OAN (PYTHON)

<div class="brutal-card brutal-card-yellow">
  <ol>
    <li><strong>Tên file I/O:</strong> Đúng chính tả <code>BAI1.INP</code> / <code>BAI1.OUT</code> từng chữ cái chưa?</li>
    <li><strong>Fast I/O:</strong> Đã dùng <code>sys.stdin.read().split()</code> cho test <code>N ≥ 10⁴</code> chưa?</li>
    <li><strong>Biên đặc biệt:</strong> Đã test thử <code>N = 0</code>, <code>N = 1</code>, số âm, hoặc không có đáp án (<code>-1</code>) chưa?</li>
    <li><strong>Đệ quy:</strong> Đã thêm <code>sys.setrecursionlimit(10**6)</code> chưa?</li>
    <li><strong>Stress Test:</strong> Tự sinh test nhỏ đối chiếu code tối ưu với code trâu!</li>
  </ol>
</div>

---

# 3. ĐỀ THI THỬ TỔNG HỢP (BUỔI 28 — 120 PHÚT)

<div class="brutal-grid-2">
<div class="brutal-card">
  <h3>BÀI 1: NGUYÊN TỐ ĐỐI XỨNG</h3>
  <p>Đếm số vừa nguyên tố vừa đối xứng trong <code>[L, R]</code> (<code>R ≤ 10⁶</code>).</p>
  <h3>BÀI 2: ĐOẠN CON CÂN BẰNG</h3>
  <p>Dãy nhị phân <code>N ≤ 10⁵</code>. Tìm đoạn dài nhất có số <code>0</code> = số <code>1</code>.</p>
</div>
<div class="brutal-card brutal-card-cyan">
  <h3>BÀI 3: VẬN CHUYỂN HÀNG</h3>
  <p>Chia <code>N ≤ 10⁵</code> kiện hàng vào <code>≤ D</code> ngày. Tìm tải trọng nhỏ nhất.</p>
  <h3>BÀI 4: ROBOT NHẶT XU</h3>
  <p>Lưới <code>M × N ≤ 1000</code> có vật cản <code>#</code>. Tìm tổng xu lớn nhất từ <code>(1,1) → (M,N)</code>.</p>
</div>
</div>
