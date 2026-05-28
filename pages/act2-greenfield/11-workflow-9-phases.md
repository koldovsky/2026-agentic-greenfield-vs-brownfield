---
zoom: 0.85
---

# Greenfield workflow: 9 фаз

```mermaid {scale: 0.62}
flowchart TB
  subgraph Setup["Setup — один раз"]
    direction LR
    P0["Phase 0<br/>Bootstrap<br/>(детерміновано)"] --> P1["Phase 1<br/>MCP + skills"]
    P1 --> P2["Phase 2<br/>AGENTS.md /<br/>CLAUDE.md"]
    P2 --> P3["Phase 3<br/>PRD /<br/>product brief"]
    P3 --> P4["Phase 4<br/>DESIGN.md"]
    P4 --> P5["Phase 5<br/>MVP slicing"]
  end

  subgraph Loop["Execution — per capability"]
    direction LR
    P6["Phase 6<br/>OpenSpec<br/>cycle"] --> P7["Phase 7<br/>Handoff +<br/>verify"]
    P7 --> P8["Phase 8<br/>Parallel<br/>worktrees"]
    P6 -->|"loop per slice"| P6
  end

  Setup --> Loop
```

<!--
Фази 0–5 — інфраструктура (один раз на проєкт), фази 6–8 — виконання
(N разів, по одному циклу на capability-зріз). Це детально розкривав
на DOU workshop; тут — швидкий огляд, бо інакше talk перетвориться
на повноцінний workshop.
-->
