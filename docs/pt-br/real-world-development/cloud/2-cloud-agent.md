---
title: "Exercício 2: Agente de nuvem do GitHub Copilot"
description: "Atribua issues ao agente de nuvem e revise o trabalho assíncrono."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O agente de nuvem do GitHub Copilot pode executar tarefas em segundo plano e criar uma pull request pronta para revisão humana.

Neste exercício, você atribuirá uma issue ao agente, acompanhará a sessão e revisará a pull request gerada.

## Cenário

A Tailspin Toys precisa atualizar a documentação do código e adicionar uma seção de jogos relacionados à página de detalhes.

## Atribuir o primeiro trabalho

1. Abra o repositório no GitHub.
2. Selecione **Issues** e depois **New issue**.
3. Crie a issue **Code lacks documentation**, solicitando comentários TSDoc em funções e métodos.
4. Selecione **Assign to Copilot** e confirme a atribuição.
5. Abra a pull request criada pelo agente e acompanhe sua sessão.

## Adicionar outra tarefa

Crie uma segunda issue chamada **Show related games on the game details page**. Solicite um helper em `src/lib/`, uma seção **Related games** na página de detalhes e testes unitários. Atribua-a ao agente de nuvem.

> [!NOTE]
> O agente trabalha de forma assíncrona. Continue aprendendo enquanto o trabalho é concluído e retorne para revisar os resultados.

Em seguida, continue para [Agentes personalizados][next-lesson].

[next-lesson]: ../3-custom-agents/
