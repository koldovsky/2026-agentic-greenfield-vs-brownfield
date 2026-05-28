# Карта talk-у

```mermaid {scale: 0.78}
flowchart TB
  subgraph Green["Greenfield-flow"]
    direction TB
    G1["Inference-speed<br/>engineering"] --> G2["Capability<br/>slicing"]
    G2 --> G3["Verification-first"]
  end

  subgraph Brown["Brownfield-flow"]
    direction TB
    B1["Context engineering<br/>(Memory Bank)"] --> B2["SDD замість TDD"]
    B2 --> B3["Strangler Fig"]
  end

  Green --> Synth["Multi-agent orchestration<br/>Process &amp; team changes<br/>Cost &amp; ROI"]
  Brown --> Synth
```

<!--
Це наш roadmap на наступні ~70 хвилин. Дві паралельні гілки (greenfield
і brownfield), які зливаються в синтезі — orchestration + командні
зміни + ROI. У акті 6 — decision rubric: «у мене задача X у проєкті
Y → який набір вибрати».
-->
