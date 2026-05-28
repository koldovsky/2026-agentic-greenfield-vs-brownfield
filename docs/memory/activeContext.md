# Active context

**Phase**: All phases done (1, 2.1–2.6, 3).
**Date**: 2026-05-28.
**Dev server**: stopped (no longer needed).

## State

Deck is complete and shippable:

- 50 slides authored per concept doc (1 cover inline + 49 per-slide files).
- `npm run build` clean.
- `npm run export` → `slides-export.pdf` (6.0 MB, valid).
- QR regen wired to gh-pages URL placeholder.

## What's left (deferred — not blockers)

- Target event / brand decision → updates cover, closing, top-bar logo,
  GH Pages repo name, QR target URL.
- Optional Phase 4: GH Pages deploy workflow.
- Live demo slides (concept doc opt; default no).

## Phase 1 quirks worth remembering

- **Vite 8.0.12+ regression on Windows** broke Slidev's
  `/@slidev/conditional-styles` virtual module. Fixed by pinning
  `vite` to `8.0.11` via `overrides` in `package.json` AND pinning
  `@slidev/cli` exactly to `52.15.1`. Both notes are in AGENTS.md.
- `@fix-webm-duration/fix` emits a harmless console warning about a
  missing `fixWebmDuration` export. Upstream packaging issue, only
  affects in-app screen recording. Ignore.

## What I understood

- Deliverable = Slidev deck (~50 slides, 75 min, Ukrainian primary).
- Source of truth = `docs/concept-source.md` (pointer to external
  concept file with all 50 slides pre-designed).
- Conventions mirror DOU + fwdays decks 1:1 (see `AGENTS.md`,
  `.cursor/rules/slide.mdc`, `.cursor/skills/`).
- 6-act arc: Setup → Greenfield → Brownfield → Synthesis → Teams → Closing.
- Slide 33 (components matrix) is the centerpiece — single matrix layout.

## Locked-in decisions (from user, 2026-05-28)

- Branding: neutral Programming Mentor for now.
- Length: 75 min, 50 slides as designed.
- Slide 33: single matrix.
- Symphony / Minions / BMAD: 1 slide each.

## Next

1. Verify `npm run dev` boots cleanly with the placeholders.
2. Show the running dev server to the user.
3. On "go", proceed to Phase 2.1 (Act 1: slides 1–8).

## Open questions still deferred

- Target event / brand → affects cover, closing, top-bar event logo,
  GH Pages repo name, QR target URL.
- GH Pages deploy → repo name needed if deploying.
- Live demos → default no; ask before adding.
