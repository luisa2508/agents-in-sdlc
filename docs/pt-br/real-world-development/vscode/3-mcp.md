---
title: "Exercício 3: Testar o recurso com Playwright MCP"
description: "Configure o Playwright MCP e use o Copilot para testar a filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O Model Context Protocol (MCP) permite que o Copilot use ferramentas externas. Neste exercício, você adicionará o servidor MCP do Playwright para testar a filtragem em um navegador real.

## Configurar o MCP

Abra `.vscode/mcp.json`. Adicione o servidor `playwright` ao lado do servidor `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Salve o arquivo e selecione **Start** acima do servidor Playwright. Confirme que você confia no servidor.

## Testar a filtragem

Com o aplicativo em execução em `http://localhost:4321`, peça ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature. Go to the games page, apply a category filter, clear it, apply a publisher filter, then combine both filters. Report what works and what does not.
```

Revise o relatório e corrija o código se alguma situação não passar.

## Publicar e abrir uma pull request

No painel **Source Control**, revise e publique a branch `filtering-vscode`. Em seguida, peça ao Copilot Chat que encontre a issue relacionada à filtragem e crie a PR. Não mescle a PR nesta etapa.

Continue para [Agentes personalizados][next-lesson].

[next-lesson]: ../4-custom-agents/
