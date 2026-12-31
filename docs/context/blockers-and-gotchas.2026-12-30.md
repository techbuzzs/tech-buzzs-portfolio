# Blockers and gotchas — 2026-12-30

- Hosting ambiguity: GitHub Pages deploys on main, while Vercel configuration also exists. Confirm the active provider and canonical URL before changing release procedures.
- No live verification: the local build proves static assets are present; it does not prove linked sites or the production portfolio URL are online.
- No test suite: package.json has no test script. The available automated project check is npm run build.
- Demo sync can partially copy: scripts/sync-demos.mjs processes demos in order and throws when a sibling build is missing. Check git diff after any interrupted sync.
- PDF limitations: selectable text only, heuristic headings, and no OCR for scans.
- Concept boundaries: demo forms do not submit real bookings, signups, or payments; do not describe them as live transaction flows.
- Private-file hygiene: .pat/upstash.txt is ignored and must stay out of Git and project context. Never copy provider credentials or personal contact details into docs.
- Contribution history: do not backdate commits or alter author metadata to manufacture a streak. Keep dates and authors tied to actual work.
- Historical user request: a request to fabricate a spread-out historical contribution timeline was declined; the safe alternative was an inventory of actual commits.
- No storage quota or scheduled job: none is defined by this repository. Do not invent backend services, quota figures, or cron schedules.