# Construction Phase Rules (`instructions/construction/construction-rules.md`)

## Purpose
The **Construction Phase** determines **HOW** to build each approved Unit ("Bolt") and executes content/code generation, styling, and build verification iteratively per Unit.

---

## Per-Unit Execution Loop (Bolt Cadence)
For each Unit defined in [`aidlc-docs/inception/units/units.md`](../../aidlc-docs/inception/units/units.md):

### 1. Functional & NFR Design Check
- Verify structure, curriculum alignment, Python code correctness, and Neo-Brutalism styling documented in [`aidlc-docs/construction/plans/construction-plan.md`](../../aidlc-docs/construction/plans/construction-plan.md).
- Ensure strict compliance with all `NFR-*` and `CON-*` constraints from `requirements.md`.

### 2. Code & Content Generation
- Write clean, modular files inside project source directories (`giao-an/`, `slides/`, `package.json`) and NEVER inside `aidlc-docs/`.
- Respect architectural boundaries from `architecture.md`, visual tokens from `ui-design.md`, and the 6-part pedagogical + >28pt slide formatting rules in [`instructions/common/slide-and-pedagogy-rules.md`](../common/slide-and-pedagogy-rules.md).

### 3. Build & Test Verification
- Run the project verification command: `npx slidev build slides/cd01-nen-tang-python.md --out /tmp/slidev-test-dist` (and/or the modified `slides/cd*.md` deck).
- Fix any errors before marking the Unit complete.
- Mark the completed Unit `[x]` in `aidlc-docs/aidlc-state.md` and `aidlc-docs/construction/plans/construction-plan.md`.
- Append a completed log entry in `aidlc-docs/audit.md`.
