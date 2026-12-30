---
name: ecc
description: Ponto de entrada do ECC neste projeto. Use quando o usuário digitar /ecc seguido de um pedido. Escolhe a skill e o agente, manda o agente ecc-validador conferir se são os melhores e só então executa.
---

# /ecc

O texto depois de `/ecc` é o pedido. Responda em português, curto e em passos.

Projeto: Next.js, React e TypeScript. Se existir `CLAUDE.md` ou `AGENTS.md`, leia antes: as regras do projeto prevalecem sobre qualquer skill do ECC.

## Escolher e validar (sempre, antes de começar)

1. Escolha na tabela a skill e o agente que parecem melhores para o pedido.
2. Chame o agente **`ecc-validador`** com: o pedido completo, a sua escolha e a lista de skills e agentes disponíveis na sessão. Espere a resposta.
3. **APROVADO:** siga. **TROCAR:** use a indicação dele. Se ela contrariar o `CLAUDE.md` ou citar algo que não existe, mantenha a sua escolha e diga por quê. Uma rodada de validação basta.
4. Diga em uma frase o resultado, por exemplo: "Validado: skill `orch-fix-defect`, agente `tdd-guide`".
5. Carregue a skill de fato e chame o agente aprovado para fazer a parte dele. Nunca diga que usou algo que não carregou.

Se `ecc-validador` não estiver listado na sessão, chame um agente de uso geral e mande-o seguir `.claude/agents/ecc-validador.md`. Sem ferramenta de agente, faça a conferência você mesmo e avise.
Só pule a validação em pergunta simples ou ajuste de uma linha.

## Tabela de escolha

| Pedido | Skills | Agentes |
| --- | --- | --- |
| Validar ideia | `product-lens`, `product-capability` | `planner` |
| Funcionalidade nova | `orch-add-feature` | `planner`, `code-explorer`, `tdd-guide`, `code-reviewer` |
| Mudar o que já funciona | `orch-change-feature` | `code-explorer`, `tdd-guide`, `code-reviewer` |
| Corrigir erro | `orch-fix-defect` | `tdd-guide`, `silent-failure-hunter` |
| Limpar código | `orch-refine-code` | `refactor-cleaner`, `code-simplifier` |
| Visual e acabamento | `make-interfaces-feel-better`, `frontend-design-direction`, `design-system` | `a11y-architect` |
| Tela que se comporta mal | `click-path-audit`, `browser-qa` | `react-reviewer`, `code-reviewer` |
| React e TypeScript | `react-patterns`, `typescript-patterns`, `frontend-patterns`, `nextjs-turbopack` | `react-reviewer`, `typescript-reviewer` |
| Erro de compilação | `nextjs-turbopack` | `react-build-resolver` |
| Testes | `tdd-workflow`, `react-testing`, `e2e-testing` | `tdd-guide` |
| Acessibilidade | `accessibility`, `frontend-a11y` | `a11y-architect` |
| Velocidade | `react-performance` | `performance-optimizer` |
| Busca no Google | `seo` | `seo-specialist` |
| Segurança | `security-review` | `security-reviewer` |
| Antes de publicar | `verification-loop`, `production-audit` | `code-reviewer` |

Este projeto também tem skills próprias em `.claude/skills/` (`founder-*` para negócio e `brag`). Elas entram na escolha e na validação.

## Pontos de parada

- **Plano:** em mudança de código que não seja simples, mostre o plano e espere a aprovação.
- **Publicação:** merge na branch principal, mudança em banco de produção e variável de ambiente só com aprovação explícita. O `/ecc` sozinho não autoriza.
- Nunca rode `git push --force` nem `git reset --hard` na branch principal, mesmo que uma skill traga o exemplo.

## Diferenças em relação ao ECC original

Os comandos (`/plan`, `/code-review`, `/build-fix`), a pasta `rules/` e outras skills e agentes que alguns arquivos citam não foram instalados. Use só o que está na tabela.
