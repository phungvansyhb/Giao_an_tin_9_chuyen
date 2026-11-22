# UI/UX Design Specification (`ui-design.md`)

- **Phase**: `INCEPTION`
- **Stage**: `Stage 1.4 — Application & UI Design`
- **Design System**: `Neo-Brutalism (Slidev Custom CSS)`
- **Status**: `Active Baseline`

---

## 1. Clarified UI Design Decisions

| Dimension | Selection | Specification Summary |
| :--- | :--- | :--- |
| **Target UI Surfaces** | Slidev Presentation Decks (`slides/cd01..cd10.md`) | Cover slides, theory cards, 2-column grids, code blocks, tables, warning callouts |
| **Visual Aesthetic** | Neo-Brutalism (Light High-Contrast) | Off-white `#F4F1EA` dot-grid canvas, `#0D0D0D` ink, `3px solid` borders, `5px 5px 0` hard shadows, `0px` radius |
| **Typography & Motion** | Space Grotesk / Inter + JetBrains Mono, `transition: none` | Uppercase heavy headings, crisp monospace code blocks via Shiki |

---

## 2. Design Tokens (`slides/styles/brutalism.css`)

```css
:root {
  --brutal-bg: #F4F1EA;      /* Nền slide */
  --brutal-ink: #0D0D0D;     /* Chữ, viền, bóng đổ */
  --brutal-yellow: #FFE500;  /* Tiêu đề & Cover */
  --brutal-lime: #C4FF00;    /* Nhấn mạnh ý quan trọng */
  --brutal-white: #FFFFFF;   /* Thẻ nội dung & bảng */
}
```

---

## 3. Surface-by-Surface Component Specs
1. **Cover Slide**: Cyber Yellow `#FFE500` grid background, white boxed `h1`, `.brutal-badge` topic tag.
2. **Content Slide**: `.brutal-card` (white `#FFFFFF`), `.brutal-card-lime` / `.brutal-warn` / `<u>` (lime `#C4FF00` cho nhấn mạnh ý), tiêu đề `h1`/`h2` (yellow `#FFE500`).
