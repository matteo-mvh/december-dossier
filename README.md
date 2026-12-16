# The December Dossier

A self-contained mobile-first website. No dependencies or build step.

## GitHub Pages

Create a public repository named `december-dossier` and upload `index.html` to its root. In Settings → Pages, select Deploy from a branch, `main`, `/ (root)`, then Save.

The website uses Copenhagen time (UTC+1 in December 2026). Introduction: December 16. Daily puzzles: December 18–24, at midnight. Final briefing: December 25 at 21:00. No gift reveal is included in the website.

To test every puzzle before launch, change `const PREVIEW_MODE = false;` to `true` in `index.html`. Set it back to `false` before sharing. Preview and live progress are separate. Notes and progress are stored in the browser, not a server. Time locks are client-side and not tamper-proof.
