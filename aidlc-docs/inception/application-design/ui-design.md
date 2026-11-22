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
  --brutal-bg: #F4F1EA;
  --brutal-ink: #0D0D0D;
  --brutal-yellow: #FFE500;
  --brutal-cyan: #00E5FF;
  --brutal-lime: #C4FF00;
  --brutal-red: #FF3B30;
  --brutal-pink: #FF6AC1;
  --brutal-white: #FFFFFF;
  --brutal-border: 3px solid #0D0D0D;
  --brutal-shadow: 5px 5px 0px #0D0D0D;
}
```

---

## 3. Surface-by-Surface Component Specs
1. **Cover Slide**: Cyber Yellow `#FFE500` grid background, white boxed `h1`, `.brutal-badge` topic tag.
2. **Content Slide**: `.brutal-card` (white / yellow / cyan / lime / pink), `.brutal-grid-2` 2-column layout, `.brutal-warn` red-bordered trap alert.
