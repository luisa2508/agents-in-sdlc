---
title: "Criar e mesclar a pull request do recurso"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes juntos, depois crie uma PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Sua implementação da filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora é hora de revisá-los juntos e abrir uma pull request. Você mesmo fez o merge da pull request (PR) de avaliação por estrelas; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações de instruções, a atualização da skill e o agente de QA em algumas PRs distintas. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma conversa e branch, com todo esse trabalho nesta PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida do merge.
- examinar a alteração completa do recurso e as evidências de verificação.
- criar a PR da filtragem.
- habilitar o Agent Merge somente depois da revisão e confirmar o merge da PR.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora a Tailspin Toys quer automatizar o trabalho restante da PR, mantendo a autorização do merge sob o controle da pessoa desenvolvedora.

## Apresentando o Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para integrar uma pull request. Quando você o habilita, o Copilot resolve o que está bloqueando a PR — corrige verificações contínuas (CI) com falhas, responde a comentários de revisão e faz rebase quando necessário — e, depois, habilita o merge automático do GitHub, quando permitido pelo repositório.

Até agora, você selecionou **Merge pull request** diretamente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que ele está pronto antes de habilitá-lo.

## Usar o Agent Merge para gerenciar a PR

Com todo o código criado, vamos revisá-lo em conjunto, criar a PR e deixar o Agent Merge gerenciar o restante do processo.

1. Volte ao Codespace.
2. Abra o diálogo de agentes digitando `/agent`.
3. Selecione **Default** na lista e pressione <kbd>Enter</kbd>.
4. Crie uma nova PR com o comando `/pr create`.
5. Ative o Agent Merge usando `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua da PR. Quando tudo tiver sido aprovado, ele realizará o merge.
7. Confirme que você vê uma mensagem semelhante a: "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de merge, configurações do repositório ou permissões ausentes. Se houver bloqueio, leia o motivo informado e conclua o merge revisado manualmente quando o repositório permitir.

## Resumo e próximos passos

Você automatizou várias etapas do processo de desenvolvimento, incluindo geração de código, testes e validação e, agora, o processo da pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge.
- examinou a alteração completa do recurso e as evidências de verificação.
- criou a PR da filtragem.
- habilitou o Agent Merge somente depois da revisão e confirmou o merge da PR.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional à nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
