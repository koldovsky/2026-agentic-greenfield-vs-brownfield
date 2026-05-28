# AGENTS.md

This repository is a **Slidev** presentation deck for the talk:

> **Agentic Engineering: Greenfield vs Brownfield**
> Автор: В'ячеслав Колдовський, ~75 min keynote/webinar.

The deck is the deliverable; supporting docs live in `docs/`.
Source of truth for slide content: `docs/concept-source.md` (pointer
to the canonical talk concept doc outside this repo).

## Environment & commands

- **Node**: 22+ (Node 20 also works).
- **Package manager**: npm.

```bash
npm install          # one-time
npm run dev          # dev server with HMR
npm run build        # production build → dist/
npm run export       # PDF export (per-slide)
npm run qr           # regenerate public/slides-qr.svg
```

## Repository layout (high-signal)

- `slides.md` — entry deck. Each `---`-delimited block is one slide;
  `src:` imports pull in per-act modules from `pages/`.
- `pages/act{1..6}-*/` — slide modules per act:
  - `act1-setup/` (slides 1–8) — hook, definitions, why AI behaves differently
  - `act2-greenfield/` (slides 9–20) — inference-speed engineering flow
  - `act3-brownfield/` (slides 21–32) — context engineering flow
  - `act4-synthesis/` (slides 33–40) — components matrix + orchestration
  - `act5-teams/` (slides 41–46) — team/process changes, ROI
  - `act6-closing/` (slides 47–50) — decision rubric, resources, Q&A
- `layouts/` — `default`, `image-left`, `image-left-bg-color`, `image`,
  `center` (+ `layoutHelper.ts`).
- `global-top.vue` — fixed chrome (page counter + Programming Mentor
  logo). Event-specific logo TBD pending brand decision.
- `public/` — static assets referenced as `/file.ext`.
- `scripts/gen-qr.mjs` — regenerates `public/slides-qr.svg`.
- `docs/concept-source.md` — pointer to the canonical slide-by-slide concept.
- `docs/memory/{activeContext,progress}.md` — cross-session handoff.
- `.cursor/rules/slide.mdc` + `.cursor/skills/` — authoring conventions
  and ritual checklists.

## Authoring conventions (deck content)

- **Language**: Ukrainian primary. English term in parentheses on first
  mention: "обмежений контекст (bounded context)".
- **Density**: 5–7 bullets max per slide; long lists use `<v-clicks>` or
  split. Code snippets ≤ 20 lines.
- **Frontmatter discipline**: every non-trivial slide has its own
  `---`-delimited YAML. Keep `layout:` and `background:` in the SAME
  block. `zoom:` MUST be inside YAML, never in slide body.
- **Speaker notes**: put long explanations and citations in HTML comments
  at the END of each slide. Every slide gets a speaker note.
- **Visuals**: prefer Mermaid over new raster images. Reference public
  assets with leading `/` (e.g. `image: /vyacheslav-koldovskyy.png`).

See `.cursor/rules/slide.mdc` and `.cursor/skills/new-slide/SKILL.md`
for the full ritual.

## Key decisions (locked-in)

- Talk length: **75 min**, ~50 slides as designed in concept doc.
- Slide 33 (components matrix): **single matrix layout**, the centerpiece.
- Symphony / Minions / BMAD: **1 slide each** (slides 37–39).
- Branding: **neutral Programming Mentor** until target event is decided.
  Event-specific cover/closing/logo/QR/GH Pages URL deferred.
- Live demos: **none** in the deck; speaker notes assume recording.

## Guardrails

- **NEVER** add secrets, API tokens, or NDA-protected business details.
- **ASK FIRST** before deleting `slides.md`, `docs/`, or doing large
  cross-deck refactors.
- **ASK FIRST** before adding/removing slides beyond the 50 in the concept,
  changing the language convention, or restructuring the 6-act arc.
- After non-trivial changes, run `npm run build` and fix any rendering or
  parser errors. See `.cursor/skills/slidev-build-verify`.
- **Windows + Git Bash safety**: never use `2>nul` or `>nul` (creates a
  literal `nul` file that breaks tooling). Use `2>/dev/null` /
  `>/dev/null` instead. `nul` is in `.gitignore` as a safety net.

## Known dependency pins

- `package.json` overrides `vite` to `8.0.11`. Vite 8.0.12+ regressed
  Windows path handling in `import.meta.glob`, breaking Slidev's
  `/@slidev/conditional-styles` virtual module on this OS. Do not remove
  the override unless verified clean on Windows.
- `@slidev/cli` is pinned exactly to `52.15.1` (no caret) for the same
  reason — a future patch may bundle the broken vite range.
- Console noise on dev: `@fix-webm-duration/fix` emits a
  `does not provide an export named 'fixWebmDuration'` warning. This is
  an upstream packaging issue affecting only the in-app screen-recording
  feature; deck rendering, build, and PDF export are unaffected.

## Memory bank (cross-session handoff)

- `docs/memory/activeContext.md` — what's in progress now.
- `docs/memory/progress.md` — what's done, what's next, blockers,
  open questions.

Update at the end of each session, especially before stopping mid-task.
