---
zoom: 0.88
---

# Greenfield: що дало швидкість

<v-clicks>

- Специфікація **перед** кодом — код не переписувався
- Залежнісний порядок зрізів — без паралельних ризиків
- Один зріз = один OpenSpec change = одна архівація
- Smoke-тест на реальній БД після кожного зрізу
- `current-state.md` як handoff — нова сесія агента стартує з контекстом за 30 сек
- Static + dynamic gates перед архівацією
- Окремий QA-пакет: traceability matrix, test plan, demo script

</v-clicks>

<div class="mt-6 text-base opacity-85 text-center">

Це не магія промптингу. Це <span class="text-emerald-300">інженерна система</span>, у якій AI стабільно доставляє.

</div>

<!--
Підсумок акту 2. Якщо одну річ запам'ятати з greenfield-блоку —
це що швидкість дає не «крутий промпт», а структурні рішення:
спека до коду, vertical slices, verification-first, persistent
handoff. Без них AI на greenfield працює як «дуже швидкий
junior розробник без супервізора» — і всі знають, що з цього
виходить.
-->
