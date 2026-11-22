# Operations Phase: Release & Packaging (`release-and-packaging.md`)

- **Phase**: `OPERATIONS`
- **Target Environments / Platforms**: `Web / Local Slidev Dev Server & Static SPA Build`

---

## 1. Build & Verification Pipeline
```bash
npx slidev build slides/cd01-nen-tang-python.md --out dist/cd01
```
Outputs production static SPA artifacts into `dist/`.

## 2. Release & Deployment Matrix

| Target / Environment | Artifact / Config | Verification & Release Steps |
| :--- | :--- | :--- |
| **Local Classroom / Dev** | `slides/cd*.md` + `package.json` | Run `npm run dev:cd01` (through `dev:cd10`) and verify Neo-Brutalism styling |
| **Static Web Hosting** | `dist/` | Run `npx slidev build slides/cdXX-*.md --out dist/cdXX` and serve static files |
