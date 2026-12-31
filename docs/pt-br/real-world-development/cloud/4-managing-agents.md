---
title: "Exercício 4: Gerenciamento de agentes"
description: "Monitore tarefas do agente de nuvem e oriente uma sessão em execução."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O agente de nuvem funciona de forma assíncrona, mas sua equipe ainda deve monitorar e direcionar as tarefas em andamento. A página de agentes do GitHub oferece uma visão central das sessões e pull requests.

## Monitorar a sessão

1. Abra [Copilot agents][agents-page].
2. Selecione uma tarefa ativa.
3. Revise as etapas realizadas pelo agente e a pull request associada.
4. Abra a sessão para acompanhar a análise do código e as alterações.

## Orientar o agente

Como a equipe decidiu adicionar também um modo claro, envie esta orientação à sessão ativa:

```plaintext
While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
```

Observe como o agente incorpora o novo requisito ao trabalho já iniciado. Em seguida, [revise e itere sobre o trabalho do Copilot][next-lesson].

[agents-page]: https://github.com/copilot/agents
[next-lesson]: ../5-iterating/
