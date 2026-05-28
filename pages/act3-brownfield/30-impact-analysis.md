# Impact analysis перед змінами

- Перш ніж редагувати — просимо агента оцінити **blast radius**
- Які файли торкаються, які тести, які downstream-споживачі
- Чи є undocumented behavior, що залежить від цієї функції
- Дві категорії змін:
  - **внутрішні** (safe) — реалізація змінюється, контракт не торкається
  - **змінюючі контракт** (risky) — сигнатура, поведінка, або інваріант

<div class="mt-6 text-base opacity-85 text-center">

AI добре читає код, але <span class="text-amber-300">погано бачить runtime-поведінку</span>.

</div>

<!--
Impact analysis — гібрид: AI пропонує (читає imports, шукає usages),
людина калібрує (підтверджує, що ризикові ефекти не пропущені).
Без цього кроку classic-bug: «AI rewrote auth.ts because it didn't
know we already had RLS in DB». Контракти можуть бути неявні і не
виражені у TypeScript types.
-->
