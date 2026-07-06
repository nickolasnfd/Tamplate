# Template — Harness de Spec-Driven Development

Template de repositório para projetos desenvolvidos com agentes de código
(Claude Code, Antigravity e ferramentas compatíveis com a convenção
`AGENTS.md`). Extraído e generalizado do projeto
[TelemetriaF1](https://github.com/nickolasnfd/Telemetriaf1).

## O que este template contém

```
/
├── AGENTS.md              ← constituição do projeto (fonte de verdade)
├── VISION.md              ← propósito do projeto, 1-2 parágrafos
├── README.md              ← este arquivo (substituir pelo README do projeto)
├── .gitignore
└── specs/
    ├── STATUS.md          ← estado atual: em andamento / concluído / decisões
    ├── BACKLOG.md         ← ideias fora de escopo capturadas durante o trabalho
    ├── LEARNINGS.md       ← erros recorrentes e soluções (memória entre sessões)
    ├── TOKEN-ECONOMY.md   ← regras de economia de tokens (aplicar em toda sessão)
    └── SPEC.template.md   ← template para novas features
```

## Como usar

1. **Criar o repositório** a partir deste template (botão "Use this template"
   no GitHub) — ou copiar os arquivos para um repo existente.
2. **Preencher `AGENTS.md`**: seções 1 (identidade) e 2 (stack e decisões
   travadas). Revisar as seções 6 e 9 e adicionar as regras específicas do
   projeto. Procure por `[PREENCHER]`.
3. **Escrever `VISION.md`**: 1-2 parágrafos sobre o porquê do projeto.
4. **Inicializar `specs/STATUS.md`** com a data de início.
5. **Primeira feature**: copiar `specs/SPEC.template.md` para
   `specs/<feature>.md` e seguir o ciclo de 5 fases do `AGENTS.md` §3
   (especificar → planejar → aprovar → implementar → validar).
6. **Substituir este README** pelo README real do projeto.

## Princípios do harness

- **Spec antes de código.** Implementação sem spec aprovado é bug por
  definição, mesmo que o código funcione.
- **Memória entre sessões via arquivos.** LLMs não têm memória; `STATUS.md`,
  `LEARNINGS.md` e os specs garantem que toda sessão começa do mesmo estado.
- **Menor mudança possível.** Sem abstrações especulativas, sem escopo
  extra — ideias novas vão para o `BACKLOG.md`.
- **Aprovação humana explícita** para ações destrutivas ou irreversíveis.
- **Economia de tokens** em toda sessão (`specs/TOKEN-ECONOMY.md`).
