# Code archaeology pattern

```mermaid {scale: 0.85}
flowchart LR
  Broad["@codebase<br/>«Що це за проєкт?»"] --> Narrow["@folder src/<br/>«Яка архітектура?»"]
  Narrow --> Deep["@file App.tsx<br/>«Як працює state?»"]
  Deep --> Verify["Перевірити<br/>проти source"]
  Verify -->|"якщо drift"| Narrow
```

<div class="mt-6 text-base opacity-90 text-center">

Прогресивне дослідження. <span class="text-amber-300">Завжди верифікуй</span> відповідь AI проти source code.

</div>

<!--
Це базовий ритуал brownfield-роботи. Агент часто галюцинує
архітектурні твердження («у вас тут repository pattern») на основі
популярних патернів. Треба перевіряти. Verification step — не
формальність; саме там вилазить, що в репо насправді service layer,
а не repository.
-->
