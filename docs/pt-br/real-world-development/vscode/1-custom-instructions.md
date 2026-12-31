---
title: "Exercício 1: Instruções personalizadas no VS Code"
description: "Adicione e aplique instruções personalizadas no VS Code."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] ajudam o Copilot a entender não apenas o que fazer, mas como fazer.

Neste exercício, você explorará instruções do repositório, criará um helper de editora e adicionará um padrão TSDoc em `.github/copilot-instructions.md`.

## Arquivos de instruções

- `.github/copilot-instructions.md` fornece orientação global ao repositório.
- `.github/instructions/*.instructions.md` fornece orientação específica por linguagem, tipo de arquivo ou tarefa.

## Explorar as instruções

1. Abra `.github/copilot-instructions.md` e revise os padrões do projeto.
2. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
3. Abra `.github/instructions/drizzle.instructions.md` e revise os links para outras instruções e arquivos de exemplo.

## Criar uma branch

```bash
git checkout -b custom-instructions
```

## Testar antes e depois das instruções

1. Abra Copilot Chat e selecione o modo **Agent**.
2. Envie o prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

3. Observe que o helper está ausente de comentários TSDoc e cabeçalho de arquivo.
4. Em `.github/copilot-instructions.md`, na seção **Code formatting requirements**, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Inicie um novo chat e envie o mesmo prompt. Observe como o código agora inclui comentários TSDoc e cabeçalhos.

Faça commit das instruções e do helper, envie a branch e mescle a pull request em `main`. Em seguida, continue para [o modo agente][next-lesson].

[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[next-lesson]: ../2-agent-mode/
