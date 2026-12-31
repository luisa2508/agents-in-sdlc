---
title: "Exercício 5: Iteração sobre o trabalho do Copilot"
description: "Revise e itere sobre as pull requests criadas pelo agente de nuvem."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O trabalho gerado por IA deve passar pelo mesmo processo de revisão e DevOps que qualquer outra alteração. Nesta lição, você revisará as PRs de documentação, jogos relacionados e acessibilidade criadas pelo agente de nuvem.

## Restrições de segurança

O agente usa um ambiente isolado no GitHub Actions. Recursos externos podem ser limitados por firewall, e alguns workflows exigem aprovação humana.

## Revisar as alterações

1. Abra a pull request relacionada à documentação.
2. Selecione **Files changed** e revise comentários TSDoc e cabeçalhos de arquivo.
3. Aprove os workflows aguardando aprovação.
4. Solicite alterações na guia **Conversation**, marcando **@copilot** em um comentário.
5. Revise a PR da seção de jogos relacionados e teste o recurso.
6. Revise a PR de acessibilidade, incluindo os modos claro e de alto contraste, persistência em `localStorage`, atributos ARIA e navegação pelo teclado.

Quando estiver satisfeito, transforme a PR de rascunho em pronta para revisão e faça o merge no branch `main`.
