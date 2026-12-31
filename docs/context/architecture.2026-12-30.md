# Architecture snapshot — 2026-12-30

## Runtime and delivery

- Static site files live under dist; vercel.json sets outputDirectory to dist and enables clean URLs.
- .github/workflows/deploy-pages.yml uploads dist and deploys GitHub Pages on main pushes or manual dispatch. It uses the official Pages configure/upload/deploy actions.
- .openai/hosting.json describes static hosting and records project ID appgprj_6ab94ad93e948191b34414e6194908bb.
- Vercel configuration and GitHub Pages automation coexist. The active production provider and canonical URL are unconfirmed.
- Local preview: npm run dev, a minimal Node HTTP server on port 5173 serving dist.

## Services, data, and limits

- No application server, API, database, object storage, or container definitions are present in the inspected project.
- The checked-in dist tree contains the homepage, catalogue, preview images, and embedded demo snapshots. The browser stores theme preference and local game best scores in localStorage.
- No scheduled jobs or recurring timers are configured. The Pages workflow is event-driven; game intervals are temporary browser UI timers.
- package.json declares no third-party dependencies. The validator checks unique slugs, HTTPS project URLs, GitHub source URLs, light/dark preview assets, demo assets, the PDF worker, and skill metadata.
- No service quotas are documented. Browser memory and device capability are the practical limits for client-side file/image/PDF utilities; scanned-document OCR is not included.

## Scaling path

The current app is static and can use the configured CDN-backed static host without adding application capacity. If real accounts, transactions, shared game scores, or server-side processing are introduced, design a separate backend and data/privacy model first; none exists today. Keep large processing in browser workers or a separately designed service rather than adding unbounded work to page loads.