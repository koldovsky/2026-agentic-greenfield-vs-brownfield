# Phase 0: чому bootstrap детермінований

```bash
npx create-next-app@latest
npx shadcn@latest init -t next
npm install -g @fission-ai/openspec@latest
openspec init
```

- **Pin-нуті версії** у `package.json` — точно те, що ми обрали
- **Відомі дефолти** — `tsconfig.json`, `next.config.ts` від офіційного CLI
- AI **не «галюцинує» структуру** — він читає реальні файли
- 5 хвилин ручної роботи — економлять години debugging

<!--
Це counter-intuitive момент. Інфраструктурні рішення (Next.js версія,
TypeScript config, Tailwind setup) — зона людської відповідальності.
Агент починає працювати ПІСЛЯ того, як скелет встановлено правильно.
Спроба попросити агента «налаштуй мені проєкт з нуля» закінчується
тим, що він уявляє неіснуючі версії API.
-->
