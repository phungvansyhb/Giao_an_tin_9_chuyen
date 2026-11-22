# Implementation Units (`units.md`)

- **Phase**: `INCEPTION`
- **Stage**: `Units Generation`

The implementation is decomposed into cohesive, independently verifiable **Units (Bolts)** executed in dependency order.

---

## `UNIT-01`: Core Curriculum & Neo-Brutalism Slidev Baseline (Existing Brownfield)
- **Scope**:
  - 28-session lesson plan Markdown files (`giao-an/00`–`10`)
  - Neo-Brutalism Slidev theme (`slides/styles/brutalism.css`) & 10 topic decks (`slides/cd01`–`cd10`)
- **Target Files**:
  - `giao-an/*.md`
  - `slides/styles/brutalism.css`, `slides/style.css`, `slides/cd*.md`
  - `package.json`, `README.md`
- **Dependencies**: None (Foundation Unit).
- **Verification Criteria**: `npx slidev build slides/cd01-nen-tang-python.md --out /tmp/slidev-test-dist`
