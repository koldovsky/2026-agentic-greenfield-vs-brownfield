# Verification-first піраміда

```mermaid {scale: 0.75}
flowchart BT
  L1["Typecheck + lint (oxlint, &lt;1s)"]
  L2["Unit tests (pure functions, ms)"]
  L3["Integration tests (real DB, seconds)"]
  L4["E2E tests (Playwright, sec–min)"]
  L5["Real behavior proof<br/>(screen recording, 1–3 min)"]
  L1 --> L2 --> L3 --> L4 --> L5
```

<div class="mt-4 text-base opacity-90 text-center">

Кожен рівень ловить інший клас bug-ів. AI йде знизу догори.

</div>

<!--
Швидкий feedback унизу — інвестуй у нього щоразу. Real behavior proof
(screen recording з реальним user-flow) — це фінальний gate, до якого
не доходять mock-тести. Цитата з OpenClaw CONTRIBUTING.md: «AI-generated
tests, mocks, lint, typechecks, and CI output are supplemental only».
-->
