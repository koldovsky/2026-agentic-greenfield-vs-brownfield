---
zoom: 0.82
---

# Components matrix: Greenfield vs Brownfield

| Компонент | Greenfield | Brownfield |
|---|:---:|:---:|
| Bootstrap (детермінований) | 🟢 Core | ⚪️ N/A |
| MCP setup | 🟢 Core | 🟢 Core |
| `AGENTS.md` / `CLAUDE.md` | 🟢 Core | 🟢 Core |
| Code archaeology | ⚪️ N/A | 🟢 Core |
| Memory Bank (7 файлів) | ⚪️ Skip | 🟢 Core |
| Capability slicing | 🟢 Core | 🟡 Slice через Strangler Fig |
| OpenSpec / SDD | 🟢 Core | 🟢 Core (замість TDD) |
| Rules hierarchy | 🟡 Light | 🟢 Heavy |
| Impact analysis | 🟡 Light | 🟢 Core |
| `.cursorignore` + Repomix | ⚪️ Skip | 🟢 Core |
| Verification piramide | 🟢 Core | 🟢 Core (акцент на E2E) |

<div class="mt-3 text-sm opacity-80 text-center">

🟢 Core · 🟡 Light / partial · ⚪️ Skip / N/A

</div>

<!--
ЦЕНТРАЛЬНИЙ СЛАЙД усього talk-у. Тут інженер виходить з картою:
«у моєму випадку — ось набір».

Ключові акценти у поясненні:
- Спільні компоненти (MCP, AGENTS.md, OpenSpec/SDD, verification) —
  це інваріант. Без них не працює ні greenfield, ні brownfield.
- Виключно greenfield: Bootstrap (бо ще немає коду).
- Виключно brownfield: Code archaeology, Memory Bank, .cursorignore +
  Repomix (бо треба «прочитати» те, що вже є).
- Гібриди: Capability slicing у brownfield живе всередині
  Strangler Fig — один use-case за раз.

Це слайд, біля якого хочеться зупинитися 2 хвилини. Підкреслити,
що ця таблиця — фінальний artifact, який команда може повісити
на стіну і використовувати при плануванні нового проєкту.
-->
