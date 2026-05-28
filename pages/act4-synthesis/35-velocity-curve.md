# Velocity curve

```mermaid {scale: 0.85}
xychart-beta
  title "Velocity over time"
  x-axis ["Week 1", "Week 4", "Week 12"]
  y-axis "Velocity" 0 --> 10
  line "Greenfield (з OpenSpec)" [3, 6, 7]
  line "Brownfield (з Memory Bank)" [1, 5, 9]
  line "Brownfield (без MB)" [2, 3, 3]
```

<div class="mt-4 text-base opacity-90 text-center">

Brownfield-flow дає <span class="text-amber-300">повільніший старт</span>, але <span class="text-emerald-300">швидше виходить на плато</span>.

</div>

<!--
Brownfield без Memory Bank — «кожна сесія з нуля», дорого і нестабільно.
Brownfield з Memory Bank — повільний старт (1-2 тижні на Memory Bank),
але після цього velocity росте швидше за greenfield, бо існуючі патерни
амортизуються через skills і rules.

xychart-beta — нова mermaid-діаграма; якщо у вашому Slidev не
відображається, можна замінити на flowchart-стрілки або картинку.
-->
