# Application Architecture & Technical Design (`architecture.md`)

- **Phase**: `INCEPTION`
- **Stage**: `Application Design`

---

## 1. High-Level System Architecture

```mermaid
flowchart TD
  Curriculum["giao-an/*.md (28-Session Lesson Plans)"]
  SlideDecks["slides/cd01..cd10.md (Slidev Decks)"]
  ThemeCSS["slides/styles/brutalism.css & slides/style.css"]
  SlidevCLI["@slidev/cli (Vite + UnoCSS + Shiki)"]

  Curriculum -. "Curriculum Source" .-> SlideDecks
  ThemeCSS --> SlideDecks
  SlideDecks --> SlidevCLI
```

---

## 2. Component Boundaries & Data Contracts

### 2.1 Module Map
- **`giao-an/`**: Tài liệu giáo án Markdown tổng quan (`00-tong-quan-lo-trinh.md`) và 10 file chuyên đề (`01`–`10`).
- **`slides/`**: 10 bộ slide Slidev độc lập (`cd01`–`cd10`) tự động nạp `slides/style.css` $\rightarrow$ `slides/styles/brutalism.css`.
- **`package.json`**: Quản lý `@slidev/cli`, `@slidev/theme-default` và các script `dev:cd01`...`dev:cd10`.
