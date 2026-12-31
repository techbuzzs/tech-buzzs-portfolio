# Pending work — 2026-12-30

## Priority 1 — owner confirmation

- Identify the canonical production URL and whether GitHub Pages or Vercel is the production source of truth.
- Confirm the portfolio's intended status in the central project registry; its maintenance status remains described there as inferred and owner-unconfirmed.

## Priority 2 — optional product/maintenance work

- Add a repeatable smoke check if maintainers want coverage beyond the current static asset validator.
- Recheck README project URLs when those source projects change; this repository build does not test external availability.
- Consider OCR only if scanned-PDF extraction becomes a product requirement; it is not currently implemented.

## Current nits

- package.json has a build validator but no dedicated test command.
- There is no ARCHITECTURE.md or ROADMAP.md; this dated context archive fills those handoff roles.
- sync-demos expects sibling project builds to exist and may leave partial snapshot updates when one is missing.