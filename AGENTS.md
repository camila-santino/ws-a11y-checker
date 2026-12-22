# AGENTS.md — Google Workspace Accessibility Checker

Instructions for AI coding agents (Antigravity, Gemini, etc.) working in this repository.

## Project overview

Multi-host Google Workspace Add-on (Docs, Slides, Sheets, Forms, Gmail) that audits content against **WCAG 2.1 AA** and offers 1-click fixes.

| Layer | Path | Stack |
| :-- | :-- | :-- |
| Backend | `backend/src/` | TypeScript → Google Apps Script, bundled by esbuild into `dist/Code.js` |
| Frontend | `ui/src/` | Angular 18, **zoneless** change detection, Material Design 3 |
| Bundle | `scripts/` | `build-backend.js`, `build-bundle.js` (single `dist/sidebar.html`) |
| Manifest | `appsscript.json` | Least-privilege OAuth scopes |
| Tests | `tests/` | Jest + ts-jest, GAS mocks in `tests/GasMocks.ts` |

## Commands

```bash
npm install && (cd ui && npm install)   # dependencies (root + ui)
npm test                                # Jest unit tests (must pass before any PR)
npm run build                           # backend + ui + bundle
npm run push                            # build + clasp push (needs `clasp login`; never run without user approval)
```

## Rules

- **Run `npm test` after every change** to `backend/`, `ui/` or `tests/`.
- **Never run `npm run push` / `clasp push`** or change `appsscript.json` OAuth scopes without explicit approval. Keep scopes least-privilege.
- **Apps Script runtime**: backend code runs in V8 Apps Script — no Node APIs, no `fetch` (use `UrlFetchApp`), no ES modules at runtime.
- **Zoneless Angular**: do not add `zone.js`-dependent patterns; use signals / explicit change detection. The sidebar runs inside a sandboxed GAS iframe.
- **i18n**: every user-facing string goes through the i18n catalogs (`ui/src/app/services/translations/*.ts`, `backend/src/utils/i18n.ts`). Adding a key requires adding it to **all** locales (`I18nCatalogParity.test.ts` enforces parity). Keep RTL locales (`ar`, `fa`, `iw`, `ur`) working.
- **Accessibility first**: this is an a11y product — UI changes must be keyboard-operable, have visible focus, proper labels/roles and ≥ 4.5:1 contrast.
- **WCAG checks** live in `backend/src/checks/` — one rule per file, registered in `CheckRunner.ts`, each with a matching test.
- No secrets, tokens or script IDs committed (`.clasp.json` is local-only).

## Browser support

Sidebar targets current Chrome-based Workspace clients. **Browser Support:** Baseline Widely available features without fallbacks; Newly available features only with feature detection and graceful degradation.

## Commit style

Conventional Commits (`feat(scope): …`, `fix(scope): …`, `test: …`, `docs: …`).
