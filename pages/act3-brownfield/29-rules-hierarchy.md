# Ієрархія правил під legacy

```mermaid {scale: 0.85}
flowchart TB
  G["Global rules<br/>~/.cursor/rules/"] --> P["Project rules<br/>.cursor/rules/"]
  P --> M["Module rules<br/>globs: packages/math/**"]
  M --> F["File-level rules<br/>globs: *.test.ts"]
```

<div class="mt-6 text-base opacity-90 text-center">

Принцип: <span class="text-amber-300">більш специфічне правило має пріоритет</span>.

</div>

<!--
У brownfield правила critically important — без них агент пропонує
популярні рішення (Redux, Jest, Tailwind) замість того, що
використовує проєкт (MobX, Vitest, styled-components). Module-level
rules окремо для legacy-папок дозволяють казати «у packages/legacy/
не використовуй типи з packages/shared/, бо там older snapshot».
-->
