# Minions (HazyResearch / Stanford)

- Cloud-model **декомпозує** задачу
- Локальні маленькі моделі (Ollama) **виконують у паралель**
- Cloud-model **агрегує** результат
- **~30–70% дешевше**, дані не залишають машину

<div class="mt-6 text-sm opacity-80">

[github.com/HazyResearch/minions](https://github.com/HazyResearch/minions)

</div>

<!--
Цікаво для cost-sensitive і privacy-sensitive workflows. На
production-розробку поки нішевий варіант (Ollama-моделі не дають
агентної якості Claude/GPT), але вектор важливий: у 2027 цей паттерн
може стати дефолтом для enterprise з compliance-обмеженнями.
-->
