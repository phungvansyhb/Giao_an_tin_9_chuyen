# Construction Phase Plan (`construction-plan.md`)

- **Phase**: `CONSTRUCTION`
- **Cadence**: `Per-Unit (Bolt) Execution`

---

## Unit Checklist & Functional Specifications

### [ ] `UNIT-01`: Core Curriculum & Neo-Brutalism Slidev Baseline
- **Files**: `giao-an/*.md`, `slides/styles/brutalism.css`, `slides/cd01..cd10.md`, `package.json`
- **Key Interfaces / Contracts**:
  - `npm run dev:cd01` ... `npm run dev:cd10`: Launch Slidev dev server per module
  - `slides/style.css`: Imports `./styles/brutalism.css` across all decks
- **Verification Gate**: `npx slidev build slides/cd01-nen-tang-python.md --out /tmp/slidev-test-dist`
