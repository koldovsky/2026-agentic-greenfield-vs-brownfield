# Token economy: `.cursorignore` + Repomix

- Перш ніж щось робити — **виміряти** розмір кодової бази в токенах (Repomix)
- `.cursorignore` — свідомо обмежуємо, що індексується
- **Виключаємо:** build artifacts, `node_modules`, generated code, fixtures, legacy/deprecated паки
- **Включаємо:** core domain, активно змінювані модулі, контракти

<div class="mt-6 text-base opacity-85">

Без `.cursorignore` агент витрачає <span class="text-amber-300">60–70% бюджету</span> на irrelevant код.

</div>

<!--
У brownfield контекст-budget — головний ресурс. Repomix
(github.com/yamadashy/repomix) дає чесну цифру: скільки токенів
коштує «прочитати весь репо». Зазвичай це 500k–2M токенів — більше,
ніж в'їде в context window. Тому свідомі рішення про border-и обовʼязкові.
-->
