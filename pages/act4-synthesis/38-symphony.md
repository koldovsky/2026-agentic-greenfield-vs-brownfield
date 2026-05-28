# OpenAI Symphony

- Open-sourced **березень 2026** (Apache 2.0)
- Elixir / BEAM, OTP supervision trees
- **Watch Linear → claim ticket → spawn Codex agent → PR**
- Default cap: 10 concurrent agents, 20 turns per run
- Ніша: команди, стандартизовані на Linear

<div class="mt-6 text-sm opacity-80">

[github.com/openai/symphony](https://github.com/openai/symphony)

</div>

<!--
Це «factory mode» Steinberger як shareable framework. Цікаве, якщо
ваша команда живе у Linear і хоче async ticket-to-PR pipeline без
людини за кермом 80% часу. Не для всіх — потрібен зрілий процес
тикетів і стабільна архітектура, інакше factory виробляє неякісні PR.
-->
