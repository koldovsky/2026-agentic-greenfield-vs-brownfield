# Handoff for Claude Code — Talk: Agentic Engineering Greenfield vs Brownfield

> **Owner:** Vyacheslav Koldovskyy (koldovsky@gmail.com)
> **Project type:** Slidev deck for a keynote/webinar talk
> **Status when this handoff was written:** empty folder, concept approved, ready to scaffold
> **Date:** 2026-05-28

---

## 1. What you are building

A **Slidev** presentation deck (~50 slides, ~60–90 min) for a keynote talk:

> **Agentic Engineering: Greenfield vs Brownfield**
> В чому відмінність розробки з AI агентами для нових та існуючих проєктів — як оптимізувати швидкість, якість і витрати; як змінюються процеси та команди.

**Audience:** Senior engineers, tech leads, architects (Intermediate / Advanced рівня з AI-tooling).
**Language:** Ukrainian, з English-термінами в дужках на першу згадку.
**Final deliverables:**
1. Slidev project that runs with `npm run dev` and builds with `npm run build`.
2. Optional GitHub Pages deploy (mirror the DOU project's `build:gh-pages` script).
3. PDF export via `npm run export`.

---

## 2. The single most important reference

The talk is fully designed slide-by-slide in:

```
C:\Users\koldo\claude-course-prep-skill\workshop-intelliarts\talk-concept\agentic-engineering-greenfield-vs-brownfield.md
```

That document has 50 slides with title, layout suggestion, content bullets, mermaid diagrams, and speaker notes for each. **Read it first, end-to-end, before writing any code.** Treat it as the source of truth for slide content. If anything in the concept conflicts with these instructions, ask the user.

---

## 3. Source projects you must study before scaffolding

The user has two previous Slidev decks built with the conventions we want to match. Open them and read at least `AGENTS.md`, `slides.md`, `package.json`, `.cursor/rules/slide.mdc`, and one example slide from `pages/`:

### 3.1 Greenfield reference — DOU workshop
```
C:\Projects\dou\2026-dou-day-workshop\
```
- `AGENTS.md` — the conventions document you should mirror (read first)
- `slides.md` — entry deck structure
- `pages/theory/01-inference-speed.md`, `pages/practice/01-greenfield-process.md` — example slide modules with mermaid, tables, v-clicks
- `package.json` — Slidev 52, theme-default + theme-seriph, build/dev/export/qr scripts
- `global-top.vue` — fixed-position logo/counter chrome (we won't copy as-is; see §6)
- `layouts/` — custom Vue layouts (`default`, `image-left`, `image-left-bg-color`, `image`, `center`)
- `.cursor/rules/slide.mdc` and `.cursor/skills/{new-slide,slidev-build-verify,visuals-mermaid}/SKILL.md` — slide-writing conventions
- `scripts/gen-qr.mjs` — QR generator for closing slide
- `docs/` — research and product docs

**Greenfield-сторона talk-у (акт 2, слайди 9–20) спирається на матеріал цього проєкту.**

### 3.2 Brownfield reference — fwdays course
```
C:\Projects\pm\2026-fwdays-agentic-large-brownfield\
```
- `AGENTS.md` — same Slidev conventions
- `slides.md` — 3-day structure with `src:` includes
- `pages/day1/01-theory.md`, `pages/day1/02-practice.md`, `pages/day3/01-theory.md` — content patterns for Memory Bank, code archaeology, SDD, BMAD
- `docs/PRD.md` — full course PRD (audience, objectives, prerequisites)
- `workshop/excalidraw-fork/README.md` — Excalidraw practice setup

**Brownfield-сторона talk-у (акт 3, слайди 21–32) спирається на матеріал цього курсу.**

### 3.3 Additional context — Intelliarts workshop concept
```
C:\Users\koldo\claude-course-prep-skill\workshop-intelliarts\workshop-concept-intelliarts.md
```
The talk is a derivative of WS1 from this concept (Modern AI SDLC: greenfield vs brownfield). Use it for: multi-agent orchestration (Symphony / Minions / BMAD), context engineering layers, decision rubric, ROI talking points.

---

## 4. Approved open questions (user has confirmed these decisions)

These were listed at the bottom of the concept doc. **Confirm them with the user once before starting Phase 2** (slide content authoring):

1. **Total length** — default to ~50 slides for 75 min. If the user gives you 60 or 90 min, compress/extend act 5 ("Команди і процеси") accordingly.
2. **Live demos** — default: no live demos in the deck itself. If the user wants them, add 1–2 slides as "demo placeholders" with explicit speaker notes.
3. **Slide 33 (Components matrix)** — make it the central, most polished slide. Consider a 2-column layout (greenfield-side vs brownfield-side) with visual emphasis on shared components.
4. **Brand / event** — ask the user what event this talk is for. The cover (slide 1) and closing (slide 50) depend on it. Until confirmed, use a neutral cover with «Programming Mentor» branding.
5. **Recording** — assume yes (so include speaker notes everywhere).
6. **Symphony / Minions / BMAD depth** — default: 1 slide each (slides 37–39). If audience is orchestration-heavy, expand to 2–3 slides each.

**Other questions you may need to ask while authoring:**
- Does the user have a logo / brand asset for the event? If not, use Programming Mentor logo (in DOU `public/pm-logo.jpg`).
- Should slide language be 100% Ukrainian, or English fallback for some technical terms?
- Final URL for the deck — if deploying to GH Pages, what repo name?

---

## 5. Technical setup

### Stack — pin to fwdays/DOU baseline

```json
{
  "name": "2026-agentic-greenfield-vs-brownfield",
  "type": "module",
  "private": true,
  "scripts": {
    "build": "slidev build",
    "build:gh-pages": "slidev build --base /2026-agentic-greenfield-vs-brownfield/",
    "dev": "slidev --open",
    "export": "slidev export --per-slide --format pdf",
    "qr": "node scripts/gen-qr.mjs"
  },
  "dependencies": {
    "@slidev/cli": "^52.15.1",
    "@slidev/theme-default": "latest",
    "@slidev/theme-seriph": "latest",
    "vue": "^3.5.33"
  },
  "devDependencies": {
    "qrcode": "^1.5.4"
  }
}
```

- **Node:** 22+ (Node 20 works).
- **Package manager:** npm.
- **First-run setup:** `npm install`, then `npm run dev` opens the deck in the browser with HMR.

### Folder structure to create

```
2026-agentic-greenfield-vs-brownfield/
├── slides.md                # entry deck with frontmatter + src: imports
├── package.json
├── netlify.toml             # optional, copy from DOU pattern
├── vercel.json              # optional, copy from DOU pattern
├── global-top.vue           # fixed chrome (page counter; logo TBD per event)
├── style.css                # minimal
├── pages/
│   ├── act1-setup/
│   │   ├── 01-cover.md
│   │   ├── 02-about-me.md
│   │   ├── 03-current-state.md
│   │   ├── 04-bottleneck-shift.md
│   │   ├── 05-myth.md
│   │   ├── 06-definitions.md
│   │   ├── 07-why-different.md
│   │   └── 08-map.md
│   ├── act2-greenfield/
│   │   ├── 09-section-divider.md
│   │   ├── 10-mental-model.md
│   │   ├── ...
│   │   └── 20-meta-list.md
│   ├── act3-brownfield/
│   │   ├── 21-section-divider.md
│   │   ├── ...
│   │   └── 32-strangler-fig.md
│   ├── act4-synthesis/
│   │   ├── 33-components-matrix.md
│   │   ├── ...
│   │   └── 40-decision-rubric.md
│   ├── act5-teams/
│   │   ├── 41-engineer-role.md
│   │   ├── ...
│   │   └── 46-anti-patterns.md
│   └── act6-closing/
│       ├── 47-final-rubric.md
│       ├── 48-takeaways.md
│       ├── 49-resources.md
│       └── 50-thank-you.md
├── layouts/                 # copy from DOU as starting point
│   ├── default.vue
│   ├── image-left.vue
│   ├── image-left-bg-color.vue
│   ├── image.vue
│   ├── center.vue
│   └── layoutHelper.ts
├── components/              # if needed for visualizations
├── public/                  # speaker photo, logos, QR
├── scripts/
│   └── gen-qr.mjs           # copy from DOU
├── docs/
│   ├── concept-source.md    # symlink or copy of the talk concept
│   └── memory/
│       ├── activeContext.md
│       └── progress.md
├── .cursor/
│   ├── rules/
│   │   └── slide.mdc        # copy from DOU
│   └── skills/
│       ├── new-slide/
│       ├── slidev-build-verify/
│       └── visuals-mermaid/
├── AGENTS.md                # see §7
├── CLAUDE.md                # one-liner: "see AGENTS.md"
├── README.md                # short repo description
└── .gitignore
```

Slide numbering convention: `NN-short-name.md` where `NN` matches the slide number in the concept doc. This makes it trivial to navigate.

---

## 6. Slide authoring conventions

These are non-negotiable. Mirror them from the DOU `.cursor/rules/slide.mdc` exactly:

### Language
- Primary language **Ukrainian**.
- English term in parentheses on first mention: "обмежений контекст (bounded context)", "інкремент (increment)", "специфікація (spec)".
- Code, CLI commands, file names — English.

### Density
- **5–7 bullets max** per slide. If a list is longer — split or wrap with `<v-clicks>`.
- Code snippets ≤ 20 lines per slide. Use `{1|2|3}` for line-by-line reveal on long blocks.
- For dense slides, add `zoom: 0.78` or `0.86` inside YAML frontmatter (NEVER in slide body).

### Frontmatter discipline
- Every non-trivial slide has its own `---`-delimited YAML frontmatter.
- `layout:` and `background:` go in the SAME frontmatter block (a separated `layout:` block loses the parent `background`).
- `zoom:` MUST be inside YAML, never after a speaker note.

### Speaker notes
- Put long explanations and citations into HTML comments at the END of the slide:

```markdown
<!--
Speaker note: emphasize that capability slicing is the unit of agentic work.
Source: https://steipete.me/posts/2025/shipping-at-inference-speed
-->
```

- DO NOT paste raw long URLs onto the slide body — link via markdown.

### Visuals
- **Prefer Mermaid** over new raster images. The concept doc already specifies mermaid diagrams; render them verbatim.
- For tables, use markdown tables. Slidev renders them with sensible defaults.
- Reference public assets with leading `/`: `image: /vyacheslav-koldovskyy.png` resolves to `public/vyacheslav-koldovskyy.png`.

### Available layouts (after copying from DOU)
- `default` — workshop dark background
- `image-left` — image on left half
- `image-left-bg-color` — image-left with overridable `bgColor:`
- `image` — full-bleed image background
- `center` — centered content
- `cover` — Slidev built-in title cover
- `section` — Slidev built-in divider
- `end` — Slidev built-in closing

### Windows + Git Bash safety
- NEVER use `2>nul` or `>nul` — creates a literal `nul` file that breaks tooling.
- Use `2>/dev/null` / `>/dev/null` instead.
- Add `nul` to `.gitignore` as a safety net.

---

## 7. AGENTS.md to put in the new repo

After scaffolding, create `AGENTS.md` at the project root with this content (you can adapt slightly):

```markdown
# AGENTS.md

This repository is a **Slidev** presentation deck for the talk:

> **Agentic Engineering: Greenfield vs Brownfield**
> Автор: В'ячеслав Колдовський, ~60–90 min keynote/webinar.

The deck is the deliverable; supporting docs live in `docs/`.

## Environment & commands

- **Node:** 22+ (20 also works).
- **Package manager:** npm.

```bash
npm install
npm run dev          # dev server with HMR
npm run build        # production build → dist/
npm run export       # PDF export (per-slide)
npm run qr           # regenerate /public/slides-qr.svg
```

## Layout

- `slides.md` — entry deck. Each `---` is a slide.
- `pages/act{1..6}-*/` — slide modules included via `src:` from `slides.md`.
- `components/` — Vue components auto-imported.
- `layouts/` — custom slide layouts.
- `public/` — static assets referenced with leading `/`.
- `docs/concept-source.md` — pointer to the source-of-truth concept document.
- `docs/memory/` — activeContext + progress for cross-session handoff.

## Authoring conventions

(Copy the language / density / frontmatter / notes / visuals rules from §6 of HANDOFF.md.)

## Guardrails

- NEVER add secrets, API tokens, or NDA-protected business details.
- ASK FIRST before deleting `slides.md`, `docs/`, or doing large cross-deck refactors.
- After non-trivial changes, run `npm run build` and fix any rendering or parser errors.
- Windows + Git Bash: never use `2>nul` or `>nul`.
```

---

## 8. Phased plan — do these in order

### Phase 0 — Read everything before touching files (~15 min, no code)

1. Read this HANDOFF.md end-to-end.
2. Read the source concept at `C:\Users\koldo\claude-course-prep-skill\workshop-intelliarts\talk-concept\agentic-engineering-greenfield-vs-brownfield.md` end-to-end.
3. Skim DOU `AGENTS.md`, `slides.md`, `pages/theory/01-inference-speed.md`, `.cursor/rules/slide.mdc`.
4. Skim fwdays `AGENTS.md`, `pages/day1/01-theory.md`, `pages/day3/01-theory.md` (for BMAD section).
5. Write a short summary in `docs/memory/activeContext.md`: what you understood, what you'll do next, any open questions.

**STOP** here. Confirm with user that you have the right understanding before scaffolding.

### Phase 1 — Scaffold the empty project (~20 min)

1. Create `package.json` with the exact dependencies from §5.
2. Run `npm install`.
3. Create folder structure from §5 (empty `pages/act*/` folders, empty `public/`, empty `scripts/`, empty `docs/`).
4. Copy from DOU and adapt:
   - `layouts/` (all 5 files + `layoutHelper.ts`) — keep as-is initially
   - `scripts/gen-qr.mjs` — keep as-is
   - `.cursor/rules/slide.mdc` — keep as-is
   - `.cursor/skills/{new-slide,slidev-build-verify,visuals-mermaid}/SKILL.md` — keep as-is
5. Create `global-top.vue` — a stripped-down version that shows only the page counter (logo TBD until user picks an event/brand).
6. Create skeleton `slides.md` with cover slide + `src:` imports for all 6 acts.
7. Create empty placeholder `pages/act1-setup/01-cover.md` with just frontmatter + title.
8. Create `AGENTS.md`, `CLAUDE.md`, `README.md`, `.gitignore`.
9. Run `npm run dev` to confirm the empty deck builds.
10. Commit as: `Phase 1: scaffold empty Slidev deck`.

**STOP** here. Show the user the running dev server. Get a "go" before authoring content.

### Phase 2 — Author content act-by-act (~3–5 hrs across sessions)

Author one act at a time. After each act:
1. Run `npm run build` to verify.
2. Update `docs/memory/progress.md`.
3. Commit as: `Phase 2.{1..6}: act {N} — {short name}`.

Order:
- **Phase 2.1:** Act 1 (slides 1–8) — Setup
- **Phase 2.2:** Act 2 (slides 9–20) — Greenfield
- **Phase 2.3:** Act 3 (slides 21–32) — Brownfield
- **Phase 2.4:** Act 4 (slides 33–40) — Synthesis (the centerpiece slide 33 deserves extra polish)
- **Phase 2.5:** Act 5 (slides 41–46) — Teams & processes
- **Phase 2.6:** Act 6 (slides 47–50) — Closing + QR

After Phase 2.4, **STOP** and ask the user to review the components matrix (slide 33) — it's the most important slide and benefits from a human eye.

### Phase 3 — Polish (~1–2 hrs)

1. Run `npm run build` and fix any rendering/parser issues.
2. Run `npm run export` and check the PDF — fix slides that overflow.
3. Generate QR code with `npm run qr` (pointing to the GH Pages URL once chosen).
4. Add the user's speaker photo (`/public/vyacheslav-koldovskyy.png` — copy from DOU).
5. Final pass: speaker notes on every slide, consistent language, no dangling TODOs.
6. Commit as: `Phase 3: polish, QR, final pass`.

### Phase 4 — Optional: GitHub Pages deploy

If the user confirms a repo name:
1. Add a `.github/workflows/deploy.yml` mirroring the DOU one.
2. Push to GitHub.
3. Verify deploy via the GH Pages URL.

---

## 9. Definition of Done

- [ ] `npm install && npm run dev` works on a fresh clone
- [ ] `npm run build` produces a clean `dist/` with no errors or warnings
- [ ] `npm run export` produces a PDF with no overflowing slides
- [ ] All 50 slides are present, in order, mapped to the concept doc
- [ ] Every slide has a speaker note in an HTML comment
- [ ] Mermaid diagrams render correctly in both dev and PDF
- [ ] Components matrix (slide 33) is visually polished and approved by user
- [ ] AGENTS.md, CLAUDE.md, README.md exist and are accurate
- [ ] No `nul` file in repo; `.gitignore` covers it
- [ ] `docs/memory/progress.md` shows the final state

---

## 10. Guardrails (apply throughout)

- **NEVER** add secrets, API tokens, NDA-protected client details, real client names. The talk is about generic patterns based on public materials (DOU + fwdays) and anonymized prior experience.
- **ASK FIRST** before:
  - Renaming or restructuring acts (the 6-act structure was approved by the user)
  - Adding/removing slides beyond the 50 in the concept
  - Changing the language convention (Ukrainian primary)
  - Adding heavyweight dependencies beyond the pinned Slidev stack
  - Touching files outside this repo
- **After non-trivial edits**, run `npm run build` and fix errors before declaring a step done.
- **Windows + Git Bash:** never use `2>nul` / `>nul`.
- **Single voice:** match the tone of the DOU and fwdays decks — engineer-to-engineer, concrete, no marketing fluff.

---

## 11. Memory bank pattern (recommended)

Keep cross-session state in:

- `docs/memory/activeContext.md` — what's in progress now
- `docs/memory/progress.md` — what's done, what's next, blockers, open questions

Update at the end of each session, especially before stopping mid-task.

---

## 12. Decision log for the user (already made)

- ✅ Format: webinar/keynote, 60–90 min
- ✅ Audience: senior engineers / tech leads
- ✅ Slide count: ~50
- ✅ Format: Slidev (mirroring DOU/fwdays setup)
- ✅ Folder: `C:\Projects\talks\2026-agentic-greenfield-vs-brownfield`
- ✅ 6-act structure approved (see concept doc)
- ✅ Components matrix (slide 33) is the centerpiece
- ⏳ TBD: target event / brand (affects cover, logos, closing)
- ⏳ TBD: GH Pages repo name (if deploying)
- ⏳ TBD: live demos in/out (default: out)

---

## 13. Quick start for the operator (if user runs Claude Code interactively)

```bash
cd C:\Projects\talks\2026-agentic-greenfield-vs-brownfield
claude code
```

Then say something like:

> "Read HANDOFF.md end-to-end, then read the concept doc it references, then summarize back to me what you understood and what you'll do in Phase 1 — don't write code yet."

Once the summary is right:

> "Go ahead with Phase 1. Stop and show me the dev server before authoring any content."

---

End of handoff. If anything is ambiguous, ask before guessing.
