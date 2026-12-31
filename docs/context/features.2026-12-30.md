# Feature inventory — 2026-12-30

## Shipped and build-validated

- Portfolio catalogue with 18 project entries and 20 capability/skill records.
- Search/filter project browsing, grouped skills, light/dark preview assets, and system/light/dark theme selection.
- Nine embedded same-origin demos: six browser utilities and three landing-page concepts, as described by the README and catalog.
- Bubble Burst and Tap Dino browser games. Best scores are stored locally per browser/device.
- Supporting About and Contact pages.
- The build validator passed on this snapshot. It checks catalogue uniqueness, URL schemes/hosts, preview assets, embedded demo files, PDF worker presence, and skill metadata.

## Partial, experimental, or boundary-limited

- PDF extraction handles selectable text and uses heuristic headings. Scanned documents need OCR, which is not included; complex layouts may need manual adjustment.
- Landing pages are original concepts. Booking, signup, and checkout controls do not contact a service or complete real transactions.
- Game scores are local-only, not shared or backed up.
- The README reports 18 deployed projects, but external project availability is not revalidated by this repository build.

## Not implemented or not verified

- No backend, accounts, shared persistence, payment flow, OCR service, automated test suite, or live production smoke check was found/used.
- The current canonical deployment URL/provider is unknown.