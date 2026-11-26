# Bộ Giáo Án & Slidev Brutalism: Ôn Thi Chuyên Tin Lớp 9 Vào 10 (Python)

Bộ tài liệu và bài giảng tương tác dành cho giáo viên/học sinh ôn thi vào lớp 10 **THPT Chuyên Tin học** (mức độ chuẩn các trường THPT chuyên cấp tỉnh/thành phố), sử dụng ngôn ngữ **Python**.

## Cấu trúc thư mục

```text
giao-an-chuyen-tin-python/
├── README.md
├── package.json
├── giao-an/                          # Giáo án Markdown chi tiết (4 buổi đệm + 28 buổi chuyên)
│   ├── 00-tong-quan-lo-trinh.md      # Khung chương trình & phương pháp sư phạm
│   ├── 00b-tien-nen-tang-python.md   # Chuyên đề 0 (4 buổi đệm cho HS chưa vững căn bản)
│   ├── tien-nen-tang/                # 4 Google Colab Notebook PRIMM (Buổi 0.1 – 0.4)
│   ├── test-dau-vao/                 # Đề test đầu vào 4 bài (Google Colab HS & GV)
│   ├── 01-nen-tang-python-va-do-phuc-tap.md
│   ├── 02-so-hoc-va-toan-hoc.md
│   ├── 03-mang-prefix-sum-hai-con-tro.md
│   ├── 04-xau-ky-tu-va-dict-set.md
│   ├── 05-sap-xep-va-tim-kiem-nhi-phan.md
│   ├── 06-thuat-toan-tham-lam.md
│   ├── 07-de-quy-quay-lui-va-sinh.md
│   ├── 08-quy-hoach-dong.md
│   ├── 09-do-thi-bfs-dfs.md
│   └── 10-tong-on-va-luyen-de.md
└── slides/                           # Slidev phong cách Neo-Brutalism
    ├── styles/brutalism.css
    ├── cd00-b1-bien-kieu-du-lieu.md  # Chuyên đề 0: Buổi 0.1 – 0.4
    ├── cd00-b2-re-nhanh-if-else.md
    ├── cd00-b3-vong-lap-for-while.md
    ├── cd00-b4-list-chuoi-ham.md
    ├── cd01-nen-tang-python.md
    ├── cd02-so-hoc.md
    ├── cd03-mang-prefix-sum.md
    ├── cd04-xau-dict-set.md
    ├── cd05-sap-xep-tim-kiem.md
    ├── cd06-tham-lam.md
    ├── cd07-de-quy-quay-lui.md
    ├── cd08-quy-hoach-dong.md
    ├── cd09-do-thi-bfs-dfs.md
    └── cd10-tong-on-luyen-de.md
```

## Cách chạy Slidev

```bash
npm install
npm run dev:cd00-b1  # Chạy slide Chuyên đề 0 Buổi 0.1 (tương tự b2, b3, b4)
npm run dev:cd01     # Chạy slide Chuyên đề 1 (tương tự dev:cd02 ... dev:cd10)
```
