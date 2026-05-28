---
zoom: 0.9
---

# OpenSpec cycle для одного зрізу

1. **`proposal.md`** — що і навіщо
2. **`design.md`** — ключові технічні рішення
3. **`tasks.md`** — атомарний чек-ліст
4. **`specs/<capability>/spec.md`** — ADDED Requirements (Given / When / Then)
5. Імплементація → юніт-тести → smoke на реальній БД
6. `npm run lint && test && build`
7. `openspec validate --strict` → `archive`
8. Оновлюємо `current-state.md` (handoff)

<div class="mt-4 text-sm opacity-80">

Спецификація пишеться **до** коду. Так само, як TDD робить з тестами — але на рівні поведінки, не unit-перевірок.

</div>

<!--
OpenSpec (github.com/Fission-AI/OpenSpec) — це lightweight SDD-фреймворк.
Кожна стадія — окрема skill, parna slash-команда (/opsx:explore,
/opsx:propose, /opsx:apply, /opsx:archive). Це блокує «scope creep
mid-implementation»: apply не редагує proposal-и, explore не пише код.
-->
