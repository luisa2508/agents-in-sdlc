---
title: "Exercício 2: Adicionar funcionalidade com o modo agente"
description: "Use o modo agente do Copilot para implementar a filtragem pela interface e pela camada de dados."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O modo agente pode explorar o projeto, identificar arquivos relevantes, aplicar alterações coordenadas, executar testes e corrigir falhas.

## Cenário

A Tailspin Toys precisa permitir filtragem por categoria e editora. Você já criou o helper de editoras e agora completará a camada de dados, a interface e os testes.

## Executar o site

1. Volte ao `main` e crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

2. Inicie o servidor:

   ```bash
   npm run dev
   ```

3. Abra `http://localhost:4321` no navegador.

## Implementar a filtragem

1. Abra o Copilot Chat e selecione **Agent**.
2. Selecione as instruções `ui`.
3. Selecione um modelo disponível.
4. Solicite a implementação da filtragem com base na issue do backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion.
   ```

5. Revise os arquivos alterados e execute os testes.
6. Confirme a funcionalidade no navegador e selecione **Keep** quando estiver satisfeito.

Em seguida, teste o recurso com [o servidor MCP do Playwright][next-lesson].

[next-lesson]: ../3-mcp/
