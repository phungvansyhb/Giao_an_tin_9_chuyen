# Requirements Analysis (`requirements.md`)

- **Phase**: `INCEPTION`
- **Stage**: `Requirements Analysis`
- **Analysis Depth**: `Comprehensive`
- **Status**: `Draft — Pending User Clarification`

---

## 1. Functional Requirements (`FR-*`)

| ID | Title | Description | Priority |
| :--- | :--- | :--- | :--- |
| **`FR-01`** | **Giáo án 28 buổi chuẩn chuyên Tin 10 (Python)** | Hệ thống giáo án Markdown chi tiết theo 10 chuyên đề (28 buổi), gồm mục tiêu, lý thuyết, code Python chuẩn, bài tập phân hóa và bẫy hay gặp. | Must Have |
| **`FR-02`** | **10 bộ Slidev phong cách Neo-Brutalism** | Mỗi chuyên đề có 1 file Slidev riêng (`slides/cd01-*.md` ... `slides/cd10-*.md`) dùng chung theme `slides/styles/brutalism.css`. | Must Have |

---

## 2. Non-Functional Requirements (`NFR-*`)

- **`NFR-01` (Performance & Python Constraints)**: Mọi ví dụ code Python trong giáo án phải tối ưu độ phức tạp và I/O (`sys.stdin.read().split()`, `bytearray` cho sàng nguyên tố, `deque` cho BFS).
- **`NFR-02` (Visual Consistency)**: Toàn bộ slide tuân thủ Neo-Brutalism (viền đen dày `3px`, bóng đổ cứng, tương phản cao, syntax highlighting Shiki).
- **`NFR-03` (Portability)**: Mọi đường dẫn trong tài liệu dùng đường dẫn tương đối trong repository.

---

## 3. Technical Constraints (`CON-*`) & Prerequisites (`PRE-*`)

- **`CON-01`**: Slidev v51 (`@slidev/cli`) + `@slidev/theme-default` + Node.js 22+.
- **`PRE-01`**: Cài đặt dependencies qua `npm install` tại thư mục gốc dự án.

---

## 4. Exclusions (`EX-*`) & Success Criteria (`SC-*`)

- **`EX-01`**: Chưa bao gồm hệ thống chấm bài tự động (Online Judge) trong phạm vi repo hiện tại.
- **`SC-01`**: Tất cả 10 bộ slide build thành công với `npx slidev build` không lỗi cú pháp hay CSS.

---

## 5. Clarified Decisions Log

| Question / Topic | Selected Option | Impacted Requirements |
| :--- | :--- | :--- |
| Mức độ & Ngôn ngữ | Chuyên Tin cấp tỉnh/TP, Python 3, 28 buổi | `FR-01`, `NFR-01` |
| Trình bày Slide | Nhiều file Slidev riêng theo chuyên đề, phong cách Brutalism | `FR-02`, `NFR-02` |
