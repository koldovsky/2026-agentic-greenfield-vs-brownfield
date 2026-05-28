# Multi-agent orchestration: драбинка складності

```mermaid {scale: 0.78}
flowchart LR
  Single["Single-agent loop<br/>одна сесія, лінійно"] --> Conductor["Conductor pattern<br/>план + sub-agents"]
  Conductor --> Heavy["BMAD / Symphony<br/>повні ролі / orchestration"]
```

<div class="grid grid-cols-3 gap-6 mt-6 text-sm">

<div class="text-center">

**Single-agent**<br/>
✓ Більшість задач

</div>

<div class="text-center">

**Conductor**<br/>
✓ Research-heavy<br/>
✓ Multi-step

</div>

<div class="text-center">

**Heavy orchestration**<br/>
✓ Великі команди<br/>
✓ Стандартизовані процеси

</div>

</div>

<!--
Більшість команд може зупинитись на conductor pattern — це вже є в
Claude Code з коробки (sub-agents). Не йти зайве вгору по драбинці.
Heavy orchestration коштує дорого у setup і maintenance — це для
команд 20+ інженерів зі стандартизованим процесом.
-->
