---
title: "Exercício 1: Instruções personalizadas"
description: "Adicione instruções personalizadas que o agente de nuvem seguirá."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] informam ao Copilot não apenas o que fazer, mas como fazer.

Neste exercício, você vai explorar instruções do repositório e instruções com escopo de caminho e adicionar um novo padrão em `.github/copilot-instructions.md`.

## Cenário

Na Tailspin Toys, o desenvolvimento deve seguir padrões de testes, interface escura, documentação TSDoc e comentários de cabeçalho nos arquivos.

## Arquivos de instruções

- `.github/copilot-instructions.md`: orientação do projeto enviada a todas as solicitações.
- `.github/instructions/*.instructions.md`: orientação específica por linguagem, tipo de arquivo ou tarefa.

## Explorar e atualizar as instruções

1. Abra `.github/copilot-instructions.md` e revise os padrões do projeto.
2. Abra `.github/instructions` e examine as instruções de Astro, Drizzle e testes.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
4. Na seção **Code formatting requirements**, adicione estas regras:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Salve o arquivo.

Crie uma branch, faça commit das alterações e mescle uma pull request em `main`. Em seguida, [atribua sua primeira issue ao agente de nuvem][next-lesson].

[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[next-lesson]: ../2-cloud-agent/
