# Project context — 2026-12-30

## Goal

Tech Buzzs portfolio is a static product portfolio: show 18 project entries with previews, searchable/filterable navigation, theme-aware presentation, and same-origin interactive demo snapshots.

## Repository and hosting

- Repository: https://github.com/techbuzzs/tech-buzzs-portfolio
- Working checkout: codex/tech-buzzs-portfolio under the local E:\Work workspace on a Windows laptop.
- Current source version checked against origin/main: b860f6e281ddaa211041b600445864eba2feb577.
- A GitHub Actions workflow deploys dist to GitHub Pages on pushes to main and by manual dispatch.
- vercel.json also configures dist as a static output. .openai/hosting.json records static hosting project ID appgprj_6ab94ad93e948191b34414e6194908bb.
- The repository does not identify a canonical production URL or confirm which host currently serves it. The README live links are for portfolio entries, not proof of this site's own URL.
- Runtime: static HTML, CSS, and JavaScript; local development uses Node.js 22 or newer.

## Standing design, copy, and policy locks

- Keep the project gallery and embedded demos on the same origin so downloads, file selection, and theme synchronization work.
- Theme supports system, light, and dark preferences; the selected preference is browser-local.
- Keep concept landing pages distinct from working services. Booking, signup, and checkout demos must not imply a real transaction.
- Keep contribution and commit history truthful. Do not change commit dates or authors to imply work happened at another time.
- Preserve the README limitation that PDF text extraction is heuristic and scanned documents need OCR.

## User preferences captured here

- Keep the portfolio presentable and its contribution history accurate.
- Prefer a sparse-looking contribution footprint through real work over invented historical activity.

## Unknowns

- Canonical production URL and active deployment provider.
- Whether the portfolio owner wants the existing inferred maintenance registry status retained.
- No live smoke check was run against a public deployment during this archive.