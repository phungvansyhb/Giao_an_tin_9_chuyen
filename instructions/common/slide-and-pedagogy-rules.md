# Quy Tắc Soạn Giáo Án & Slide Giảng Dạy (`slide-and-pedagogy-rules.md`)

Tài liệu này quy định chuẩn sư phạm và hình thức trình bày bắt buộc cho toàn bộ giáo án (`giao-an/*.md`) và slide Slidev (`slides/cd*.md`).

---

## 1. Quy Tắc Hình Thức Slide (Neo-Brutalism + Dễ Đọc Trên Máy Chiếu)
1. **Cỡ chữ lớn (tương ứng > 28pt trên PowerPoint)**:
   - Nội dung chính, gạch đầu dòng và thẻ nội dung dùng cỡ chữ lớn (`>= 1.4rem` trong Slidev, tương đương `> 28pt` khi trình chiếu).
   - Tránh nhồi nhét chữ nhỏ; giữ mỗi gạch đầu dòng ngắn gọn, súc tích.
2. **Mỗi slide một ý chính rành mạch**:
   - Một slide chỉ giải quyết **đúng 1 khái niệm / 1 kỹ thuật / 1 ví dụ**. Nếu nội dung dài, tách thành nhiều slide liên tiếp.
3. **Nhiều ví dụ minh họa**:
   - Mỗi khái niệm thuật toán phải đi kèm ví dụ cụ thể (input/output mẫu, bảng chạy tay hoặc code Python ngắn gọn).
4. **Gạch chân các ý quan trọng**:
   - Dùng thẻ `<u>...</u>` (hoặc class `.brutal-u`) để gạch chân nổi bật từ khóa, điều kiện biên, công thức và bẫy hay gặp.
5. **Bảng màu chuẩn (5 biến màu cố định)**:
   - Chỉ sử dụng đúng 5 biến màu: `--brutal-bg: #F4F1EA` (nền), `--brutal-ink: #0D0D0D` (chữ/viền/bóng), `--brutal-yellow: #FFE500` (tiêu đề), `--brutal-lime: #C4FF00` (nhấn mạnh ý), `--brutal-white: #FFFFFF` (thẻ nội dung).
6. **Animation minh họa cách thuật toán chạy**:
   - Các slide trình bày thuật toán (đặc biệt ở phần **3. Presentation**) phải có **animation từng bước** bằng Slidev `v-click` / highlight từng dòng code (`{1|2|...}`) mô phỏng quá trình biến đổi biến, con trỏ, mảng qua từng bước chạy.

---

## 2. Cấu Trúc Nội Dung Bài Giảng 6 Phần Bắt Buộc

Mỗi buổi học / bộ slide giảng dạy phải tuân thủ đúng trình tự 6 phần sau:

1. **Warm-up**: Chào hỏi, giới thiệu người dạy, tạo không khí thoải mái đầu buổi.
2. **Lead-in**: Gợi mở chủ đề thông qua bài toán thực tế, câu hỏi tình huống hoặc liên kết từ kiến thức cũ.
3. **Presentation**: Trình bày nội dung chủ đề (chia nhỏ **mỗi slide 1 ý chính**, có **nhiều ví dụ** và **gạch chân** ý trọng tâm). Đánh số tiêu đề dạng `3.1.`, `3.2.`, `3.3.`... (và `3.x. MINH HỌA:` cho slide animation đi kèm), **không** viết dạng `3. Presentation (Ý 1)`.
4. **Practise**: Bài tập có hướng dẫn, tương tác trực tiếp giữa giáo viên và học sinh (gợi ý từng bước, viết code mẫu cùng lớp).
5. **Production**: Bài tập để học sinh **tự suy luận** và làm độc lập $\rightarrow$ giáo viên chữa bài, phân tích lỗi sai.
6. **Wrap-up**: Tóm tắt nội dung cốt lõi của bài học + giao **BTVN** (phân hóa Cơ bản – Khá – Nâng cao).
