# Project Template — AGENTS & Skills

Template de repositório reutilizável para padronizar o trabalho com agentes de código (como OpenCode) em projetos de software.

Este repositório substitui o antigo formato com `MetaSkill` e `Development Skill` genérica por uma estrutura prática e enxuta, pronta para ser copiada para novos projetos ou projetos em manutenção.

## Estrutura

- `AGENTS.md` — Arquivo principal de instruções do projeto. **Deve ser ajustado para cada projeto** com a arquitetura, stack, comandos de build/teste, convenções e referências às skills locais.
- `.opencode/skills/git-workflow/SKILL.md` — Fluxo Git obrigatório (`main` imutável, criação de `develop` se ausente, branch dedicada por tarefa, commit e merge em `develop` após validação e atualização da documentação).
- `.opencode/skills/test-workflow/SKILL.md` — Estratégia de testes (cobertura mínima de 80%, foco em partes críticas, testes unitários e de integração/sistema).
- `.opencode/skills/docs-workflow/SKILL.md` — Atualização obrigatória da documentação (`README.md` resumido e detalhes em `docs/`).

## Como usar em um projeto

1. Copie `AGENTS.md` e a pasta `.opencode/` para a raiz do repositório do projeto.
2. Edite o `AGENTS.md` substituindo os campos marcados com `[AJUSTAR: ...]` pelas informações reais do projeto (stack, estrutura de pastas, comandos de execução, build e testes).
3. Garanta que o agente carregue as 3 skills listadas no `AGENTS.md` conforme o momento da tarefa:
   - **`git-workflow`**: ao iniciar qualquer alteração, criar branches, commitar ou integrar na `develop`.
   - **`test-workflow`**: ao implementar ou revisar código, antes de considerar a tarefa pronta.
   - **`docs-workflow`**: após validar as alterações e antes de integrar na `develop`.