# Operator runbook — 2026-12-30

## Local setup and checks

1. Use Node.js 22 or newer from the repository root.
2. Run npm ci to reproduce the lockfile install (there are no declared third-party packages).
3. Run npm run build. This validates the checked-in catalogue and required static assets; there is no separate test script.
4. For a local smoke check, run npm run dev, open http://localhost:5173/, then stop with Ctrl+C.

## Deploy and rollback

- GitHub Pages deploys dist after a push to main; GitHub Actions also offers manual dispatch. Confirm the workflow completed and inspect the configured Pages URL in repository settings.
- Vercel is also configured to publish dist; verify that this repository is linked to the intended Vercel project and identify the canonical domain before making a production claim.
- Roll back a Pages release by reverting the bad commit on main, pushing the revert, and checking the Pages workflow. For Vercel, use the provider dashboard's prior successful deployment only after confirming Vercel is the active host.
- The app is static, so no production process restart is needed. Local preview exits with Ctrl+C.

## Demo refresh and content changes

- Edit catalogue entries and their preview assets in dist/catalog.js and dist/previews/; retain both light and dark preview files for every project.
- To refresh embedded snapshots, first build each demo project in its sibling workspace so its dist exists, then run npm run sync-demos here. The script copies snapshots into dist/demos; review git diff afterward. If a source snapshot is missing, it can fail after earlier demos were already copied, so inspect and either complete the refresh or restore the partial changes.
- Run npm run build after edits. Commit only the intended source/static files.

## Secrets, backup, and restore

- No application secret is required by the checked-in static app. If a provider integration uses secrets, rotate only the configured variable names through provider settings or an approved CLI, for example ENV_VAR_NAME; never paste values into source, logs, or this runbook.
- .pat/upstash.txt is explicitly ignored. Do not read, stage, or copy it into the archive.
- Git history and the remote repository are the backup for checked-in site files. Clone/fetch the repository and check out a known commit to restore source. There is no server-side application data to restore; browser-local theme and game scores are device-local.