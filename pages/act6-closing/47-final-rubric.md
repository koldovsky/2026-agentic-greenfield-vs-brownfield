# Decision rubric: задача X у проєкті Y

```mermaid {scale: 0.8}
flowchart TB
  Q["Проєкт?"] --> G["Greenfield"]
  Q --> B["Brownfield"]

  G --> GF["OpenSpec + capability slicing<br/>+ verification-first<br/>(опц.) Conductor / BMAD Quick Flow"]

  B --> BF["Code archaeology + Memory Bank<br/>+ rules hierarchy + SDD замість TDD<br/>+ Strangler Fig<br/>(опц.) BMAD для нових модулів"]
```

<div class="mt-6 text-base opacity-85 text-center">

Fall-back модель. У реальності <span class="text-amber-300">більшість команд микшує</span> — і це нормально.

</div>

<!--
Цей слайд — практичний компас. Не «правильна відповідь», а опорна
точка, від якої команда відштовхується. Хибридизація — це норма:
наприклад, новий модуль усередині brownfield живе за greenfield-правилами,
а інтеграція з legacy-частиною — за brownfield-правилами.
-->
