# Capability slicing — одиниця agentic-роботи

```mermaid {scale: 0.85}
flowchart TB
  Slice["Capability slice"] --> UI["UI<br/>routes + components"]
  Slice --> API["API<br/>server actions / endpoints"]
  Slice --> Domain["Domain logic<br/>services, validation"]
  Slice --> DB["DB<br/>schema + migration"]
  Slice --> Tests["Tests<br/>unit + smoke + E2E"]
  Slice --> Docs["Docs<br/>spec + demo recording"]
```

<div class="mt-4 text-base opacity-90 text-center">

**Один PR = одна capability = одна demo recording**

</div>

<!--
Vertical slice. Self-contained. Можна задеплоїти у production одразу
після зрізу. Це антипод горизонтальних шарів («спочатку всі migrations,
потім всі endpoints, потім вся UI»). Горизонтальні шари — це шлях у
«MVP, який не запускається, бо запуск залежить від останнього шару».
-->
