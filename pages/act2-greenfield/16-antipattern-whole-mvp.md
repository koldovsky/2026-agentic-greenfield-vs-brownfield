# Antipattern: «зроби весь MVP»

```mermaid {scale: 0.85}
flowchart LR
  P["Один великий<br/>промпт"] --> Gen["AI генерує<br/>30 файлів<br/>водночас"]
  Gen --> Partial["Щось працює,<br/>щось ні"]
  Partial --> Refactor["Refactor усього<br/>repo одразу"]
  Refactor --> Restart["Все<br/>спочатку"]
  Restart -->|"loop"| P
```

<div class="mt-6 text-base opacity-85 text-center">

Vibe coding не масштабується далі за прототип на одну неділю.

</div>

<!--
Кожна нова зміна ламає попередню, бо агент не пам'ятає інваріантів.
Це і є основна причина, чому «AI лежить погано в brownfield» —
насправді він просто погано лежить у такому стилі роботи. Якщо
застосувати capability slicing навіть до greenfield, ризик зникає.
-->
