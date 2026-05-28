---
zoom: 0.9
---

# Memory Bank — 7 файлів

- **`projectbrief.md`** — мета продукту, цільова аудиторія
- **`productContext.md`** — бізнес-контекст, user journeys
- **`techContext.md`** — стек, версії, команди, dev setup
- **`systemPatterns.md`** — архітектурні патерни, conventions
- **`activeContext.md`** — над чим зараз працюємо, recent decisions
- **`progress.md`** — що зроблено, що ні, що next
- **`decisionLog.md`** — ADRs, undocumented behavior

<div class="mt-4 text-base opacity-90 text-center">

«Зовнішня пам'ять» агента для проєкту, що не вміщається в context window.

</div>

<!--
Кожна нова сесія агента стартує з цих файлів — за 30 секунд агент
знає проєкт. Без Memory Bank кожна сесія починається з 30 хвилин
розслідувань («де у нас auth логіка? чому ми не використовуємо
NextAuth? хто власник цього модуля?»). З Memory Bank ця інформація
завжди свіжа й централізована.
-->
