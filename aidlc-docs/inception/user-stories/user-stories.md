# User Stories (`user-stories.md`)

- **Phase**: `INCEPTION`
- **Stage**: `User Stories`
- **Traceability**: Mapped to [`requirements.md`](../requirements/requirements.md)

---

## `US-01`: Giảng dạy theo giáo án chi tiết (`FR-01`)
**As a** giáo viên ôn thi chuyên Tin lớp 9 vào 10,
**I want** giáo án từng buổi có sẵn lý thuyết, code Python chuẩn, bài tập phân hóa và lưu ý bẫy,
**So that** tôi có thể giảng dạy ngay cho nhóm học sinh có trình độ đầu vào không đồng đều.

### Acceptance Criteria
- **Given** giáo viên mở thư mục `giao-an/`,
- **When** chọn một chuyên đề bất kỳ (`01` đến `10`),
- **Then** thấy đầy đủ lộ trình từng buổi, ví dụ minh họa chạy đúng và bài tập phân 3 mức (Cơ bản / Khá / Nâng cao).

---

## `US-02`: Trình chiếu Slidev Neo-Brutalism trên lớp (`FR-02`)
**As a** giáo viên,
**I want** chạy từng bộ slide Slidev theo chuyên đề với phong cách Brutalism tương phản cao,
**So that** học sinh dễ theo dõi code Python và công thức thuật toán trên máy chiếu.

### Acceptance Criteria
- **Given** đã cài đặt `npm install`,
- **When** chạy `npm run dev:cd01` (đến `dev:cd10`),
- **Then** Slidev mở trình duyệt hiển thị slide đúng layout Brutalism không lỗi CSS/Markdown.
