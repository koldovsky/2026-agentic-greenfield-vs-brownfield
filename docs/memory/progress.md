# Progress

## Phase 0 — Reading & understanding (DONE, 2026-05-28)

- Read `HANDOFF.md` end-to-end.
- Read source concept doc (50 slides, 6 acts).
- Skimmed DOU `AGENTS.md`, `slides.md`, example slide module,
  `.cursor/rules/slide.mdc`, `global-top.vue`, layouts, scripts.
- Skimmed fwdays `AGENTS.md`, day3 theory page (BMAD/SDD pattern).
- Confirmed 4 open decisions with user (all recommended defaults).

## Phase 1 — Scaffold (IN PROGRESS)

- [x] `package.json` with Slidev 52.15.1 pinned.
- [x] Folder skeleton (`layouts/`, `scripts/`, `components/`, `public/`,
      `docs/memory/`, `.cursor/`, six `pages/actN-*/`).
- [x] Copied from DOU: 5 layout `.vue` + `layoutHelper.ts`, `gen-qr.mjs`,
      `.cursor/rules/slide.mdc`, 3 `.cursor/skills/*/SKILL.md`,
      `netlify.toml`, `vercel.json`, `public/pm-logo.jpg`,
      `public/vyacheslav-koldovskyy.png`.
- [x] `global-top.vue` — stripped to PM logo + page counter (no event logo).
- [x] `style.css` (minimal).
- [x] `slides.md` with cover slide + 6 act `src:` imports.
- [x] 6 act placeholder section dividers (`pages/actN-*/00-placeholder.md`).
- [x] `AGENTS.md`, `CLAUDE.md`, `README.md`, `.gitignore`.
- [x] `docs/concept-source.md`, `docs/memory/activeContext.md`,
      `docs/memory/progress.md`.
- [x] `npm install` — clean, 676 packages.
- [x] `npm run build` — `✓ built in 2.01s`, no errors.
- [x] `npm run dev` smoke test — serves on http://localhost:3033/,
      conditional-styles resolves cleanly.
- [x] **Vite override**: pinned to `8.0.11` via `overrides` in
      `package.json` after diagnosing that vite 8.0.12+ regresses
      Windows path handling in `import.meta.glob`. Slidev CLI itself
      pinned exactly to `52.15.1` to keep the bundled vite range tight.
- [x] Harmless dev noise: `@fix-webm-duration/fix` console warning is
      an upstream packaging quirk; affects only in-app recording.
      Documented in AGENTS.md.

## Phase 2 — Slide content (DONE, 2026-05-28)

User authorized all-the-way run, no per-act stops. Each act
verified via `npm run build` before moving to the next.

- [x] Phase 2.1 — Act 1 (slides 1–8) — Setup
- [x] Phase 2.2 — Act 2 (slides 9–20) — Greenfield
- [x] Phase 2.3 — Act 3 (slides 21–32) — Brownfield
- [x] Phase 2.4 — Act 4 (slides 33–40) — Synthesis (slide 33 = centerpiece)
- [x] Phase 2.5 — Act 5 (slides 41–46) — Teams & processes
- [x] Phase 2.6 — Act 6 (slides 47–50) — Closing + QR

Total: **49 per-slide files + 1 inline cover in slides.md = exactly 50 slides** matching the concept doc.

## Phase 3 — Polish (DONE)

- [x] Final `npm run build` — `✓ built in 2.66s`, clean.
- [x] PDF export: `npm install -D playwright-chromium` then
      `npm run export` → `slides-export.pdf` (6.0 MB, valid PDF-1.7).
- [x] QR generated for placeholder URL
      `koldovsky.github.io/2026-agentic-greenfield-vs-brownfield/`.
      Regenerate via `SLIDES_URL=<actual> npm run qr` once branded.
- [x] Each slide has speaker notes in HTML comments.
- [x] Language: Ukrainian primary, English terms in parens.
- [x] Slide 33 (components matrix) — single-table layout, the centerpiece.

## Blockers

- None.

## Deferred until decided

- Target event / brand (affects cover, closing, event logo, GH Pages).
- GH Pages repo name + QR target URL.
- Optional Phase 4 — GH Pages deploy workflow.
