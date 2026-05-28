# BMAD: повний цикл з ролями

```mermaid {scale: 0.78}
flowchart LR
  PM["PM"] --> Arch["Architect"]
  Arch --> SM["Scrum<br/>Master"]
  SM --> Dev["Dev"]
  Dev --> QA["QA"]
```

- `bmad-create-prd` · `bmad-create-architecture`
- `bmad-sprint-planning` · `bmad-dev-story` · `bmad-code-review`
- **Greenfield-flow і Brownfield-flow — окремі**
  (brownfield починається з `analyst.document-project`)

<div class="mt-4 text-sm opacity-80">

[github.com/bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)

</div>

<!--
BMAD добре масштабується на великі команди і складні фічі. Quick
Flow — для 1–15 stories, Enterprise — для платформ. Окремий
brownfield-стартер (analyst.document-project) генерує Memory Bank
автоматично з кодової бази — це сполучна ланка з актом 3.
-->
