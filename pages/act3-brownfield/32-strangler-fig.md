# Strangler Fig pattern

```mermaid {scale: 0.85}
flowchart LR
  Users["Користувачі"] --> Legacy["Legacy<br/>module"]
  Users -.->|"новий use-case"| NewMod["New<br/>module"]
  Legacy -->|"AI мігрує<br/>по одному use-case"| NewMod
  NewMod -->|"коли вичерпається<br/>Legacy усувається"| Sunset["✓ Sunset"]
```

<div class="mt-6 text-base opacity-90 text-center">

Замінюємо use-case по одному, поки старий модуль не залишиться без споживачів.

</div>

<!--
Класичний refactor-патерн Мартіна Фаулера, що особливо добре працює
з AI. Не «переписуємо все», а замінюємо use-case по одному, поки
старий модуль не вичерпається і не зникне. У AI-варіанті кожен
use-case — це capability-зріз (з акту 2!), що з'єднує greenfield-
і brownfield-флоу.
-->
