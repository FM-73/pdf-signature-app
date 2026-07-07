# AGENTS.md

## Cursor Cloud specific instructions

`pdf-signature-app` is a **client-side only** React + Vite single-page app for visible PDF signing. All work (PDF preview via `pdfjs-dist`, signature drawing on a canvas, PDF generation via `pdf-lib`, SHA-256 evidence via Web Crypto) happens in the browser. There is **no backend, database, or auth**, and there are **no automated tests or lint config** in the repo.

### Services

| Service | Command | Notes |
| --- | --- | --- |
| Vite dev server | `npm run dev` (add `-- --host` to expose on the network) | Serves the SPA on port `5173` with HMR. This is the service to run for development. |

- Build: `npm run build` (outputs to `dist/`). Preview a build with `npm run preview`.
- Lint/Test: none configured. Do not claim lint/test passed — there are no scripts for them.

### Gotchas

- The package manager is **npm**. A `package-lock.json` is committed; keep using npm.
- Vite 5 requires Node 18+ (the VM has Node 22, which is fine).
- After signing, the app builds a **new signed PDF blob** and reveals the "PDF speichern" / "PDF senden / teilen" buttons; it does **not** re-stamp the on-screen preview canvas. This is expected behavior, not a bug.
- Testing the sign flow requires a real PDF upload plus canvas mouse interaction, so end-to-end verification needs a browser (computer use), not just curl. Some save/share features (`showSaveFilePicker`, `navigator.share`) depend on browser support and fall back gracefully.
