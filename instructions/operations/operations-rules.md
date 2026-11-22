# Operations Phase Rules (`instructions/operations/operations-rules.md`)

## Purpose
The **Operations Phase** governs production packaging, deployment readiness, release verification, and ongoing maintenance of **giao-an-chuyen-tin-python**.

---

## Stage 1: Build, Packaging & Deployment Verification
- Verify production Slidev build output (`dist/`) contains all required static assets and passes smoke checks.
- Ensure target deployment/distribution steps documented in [`aidlc-docs/operations/release-and-packaging.md`](../../aidlc-docs/operations/release-and-packaging.md) are verified.

## Stage 2: Continuous Feedback Loop
- Any bug report, curriculum adjustment, or new Slidev deck request triggers a new scoped Unit (e.g., `UNIT-0N`) or maintenance cycle recorded in `aidlc-docs/construction/plans/construction-plan.md`, `aidlc-docs/aidlc-state.md`, and `aidlc-docs/audit.md`.
