---
title: "Exercício 4: Agentes personalizados"
description: "Revise e use um agente personalizado de acessibilidade no Copilot Chat."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Os agentes personalizados são assistentes especializados definidos em arquivos Markdown em `.github/agents`. Eles permitem codificar padrões de equipe e conhecimento específico em agentes reutilizáveis.

## Cenário

A Tailspin Toys deseja adicionar um modo de alto contraste acessível. Um agente personalizado já foi criado para orientar o Copilot nesse trabalho.

## Revisar o agente

1. Abra `.github/agents/accessibility.md`.
2. Confirme os campos `name` e `description` no frontmatter.
3. Revise responsabilidades, práticas recomendadas, exemplos e armadilhas comuns.

## Criar uma branch e usar o agente

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra o Copilot Chat e selecione **Agent**.
2. Abra a lista de agentes e selecione **Accessibility agent**.
3. Solicite:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Revise os arquivos e diffs propostos pelo agente.

Continue para [Monitorar e gerenciar agentes][next-lesson].

[next-lesson]: ../5-managing-agents/
