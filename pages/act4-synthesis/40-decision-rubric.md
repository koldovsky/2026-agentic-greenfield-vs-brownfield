---
zoom: 0.86
---

# Decision rubric: який рівень orchestration

| Сигнал | Рекомендація |
|---|---|
| Сам / парою, лінійні задачі | **Single-agent loop** (Cursor / Claude Code) |
| Multi-step: research + impl + verify | **Conductor pattern** (sub-agents у Claude Code) |
| Невелика команда, потрібен structured process | **OpenSpec** (lightweight SDD) |
| Велика команда, складні фічі, кілька ролей | **BMAD** |
| Команда на Linear, hands-off PR-pipeline | **Symphony** |
| Privacy / cost critical, є local hardware | **Minions** |

<div class="mt-4 text-base opacity-85 text-center">

Це не «правильна відповідь» — це <span class="text-amber-300">сигнали</span>. Багато команд комбінують.

</div>

<!--
Типова комбінація: OpenSpec + Conductor pattern для більшості задач
+ BMAD для нових модулів. Або: Memory Bank + SDD + Conductor для
brownfield + BMAD-style ролі для нових capability усередині того ж
brownfield. Гібриди — норма; орієнтуватися треба за поточними
обмеженнями команди, не за «який фреймворк краще».
-->
