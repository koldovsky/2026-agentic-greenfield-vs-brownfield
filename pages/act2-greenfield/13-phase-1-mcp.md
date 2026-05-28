# Phase 1: MCP-сервери як baseline

| Сервер | Призначення |
|---|---|
| **`context7`** | Свіжі doc-и бібліотек — обходить stale training data |
| **`vercel`** | Deploy, env vars, preview URLs |
| **`chrome-devtools`** | Реальний браузер для UI verification |
| **`figma`** *(опц.)* | Pixel-perfect implementation з макетів |

<div class="mt-6 text-base opacity-85">

`.mcp.json` шериться у git — команда має однакові tools.

</div>

<!--
MCP (Model Context Protocol) — це канал, через який AI отримує
реальні tools. context7 виправляє найбільший pain point: stale
knowledge про Next.js 16, React 19, Drizzle тощо. Без MCP-середовища
agentic-розробка повертається у режим «AI як автодоповнення у IDE».
-->
