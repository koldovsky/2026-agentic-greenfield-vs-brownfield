# Agentic Engineering: Greenfield vs Brownfield

Slidev deck for the talk by Vyacheslav Koldovskyy (~75 min keynote, Ukrainian).

> В чому відмінність розробки з AI агентами для нових та існуючих
> проєктів — як оптимізувати швидкість, якість і витрати; як змінюються
> процеси та команди.

## Commands

```bash
npm install
npm run dev          # dev server with HMR
npm run build        # production build → dist/
npm run export       # PDF export (per-slide)
npm run qr           # regenerate public/slides-qr.svg
```

## Layout

- `slides.md` — entry deck. Each `---` is a slide.
- `pages/act{1..6}-*/` — slide modules included via `src:` from `slides.md`.
- `layouts/`, `components/`, `public/`, `scripts/` — Slidev plumbing.
- `docs/concept-source.md` — pointer to the source-of-truth talk concept doc.
- `docs/memory/` — activeContext + progress for cross-session handoff.

See [AGENTS.md](./AGENTS.md) for authoring conventions and guardrails.
