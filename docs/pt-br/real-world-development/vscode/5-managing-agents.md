---
title: "Exercício 5: Monitorar e gerenciar agentes"
description: "Monitore alterações em tempo real e oriente uma sessão de agente."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Quando o modo agente está ativo, o Copilot pode explorar o projeto, editar arquivos e executar comandos enquanto a equipe acompanha cada etapa no Copilot Chat.

## Monitorar o progresso

1. Volte ao Copilot Chat iniciado no exercício anterior.
2. Observe os arquivos lidos, as ferramentas executadas e os diffs propostos.
3. Use **Keep** para aceitar uma alteração ou **Undo** para rejeitá-la.
4. Acompanhe o indicador **Files changed** para revisar o conjunto completo de arquivos.

## Adicionar o modo claro

Envie ao agente um prompt de acompanhamento:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revise cada novo diff. Use **Keep** ou **Undo** conforme necessário. Se o agente seguir uma direção indesejada, selecione **Stop** e envie uma orientação mais específica.

## Revisar o conjunto de alterações

Antes de fazer commit, abra **Source Control** no VS Code e revise os arquivos alterados. Confirme atributos ARIA, navegação pelo teclado, HTML semântico e persistência em `localStorage`.

Depois, continue para [Iterar sobre o trabalho do Copilot][next-lesson].

[next-lesson]: ../6-iterating/
