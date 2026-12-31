---
title: "Lição 12 - Implantar o site com o GitHub Pages"
description: "Use o aplicativo GitHub Copilot para configurar um fluxo de trabalho do Pages, revisar seu pull request e verificar o Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dê ao Space Quiz uma presença pública implantando-o com o GitHub Pages. O Copilot pode preparar o fluxo de trabalho e orientar a implantação, mas você continua responsável por revisar as alterações e confirmar que o site está ativo.

Nesta lição, você vai:

- pedir ao Copilot para configurar uma implantação no GitHub Pages.
- revisar o fluxo de trabalho e o pull request antes da mesclagem.
- acompanhar a implantação e verificar o site publicado.

## Cenário

O Space Quiz já está em um repositório do GitHub, mas as pessoas ainda precisam de uma maneira simples de experimentá-lo. Publicar o site de arquivo único com o GitHub Pages o torna disponível em uma URL pública, sem adicionar um servidor ou dependência de tempo de execução.

## Pedir ao Copilot para preparar a implantação

> [!WARNING]
> Criar um pull request pode confirmar e enviar código. Revise suas configurações de aprovação e o repositório de destino antes de enviar este prompt. Com **Approve all**, não espere um novo prompt de confirmação separado.

Na sessão do aplicativo Copilot para `space-quiz`, envie este prompt:

```plaintext
Prepare uma implantação no GitHub Pages para este repositório. Crie um fluxo de trabalho do GitHub Actions que compile o site, se necessário, e o implante no GitHub Pages depois que as alterações chegarem ao branch padrão. Adicione um README que descreva o aplicativo e explique como executá-lo localmente, caso ainda não exista. Crie um pull request com essas alterações e informe o link dele, além das configurações ou permissões necessárias do Pages. Não mescle, não habilite auto-merge, não altere as configurações do Pages e não faça a implantação. Pare e aguarde minha revisão.
```

## Revisar o fluxo de trabalho e o pull request

1. Confirme que o README foi adicionado somente se o repositório ainda não tiver um.
2. Revise as alterações do pull request, incluindo as etapas de compilação e implantação do fluxo de trabalho, os gatilhos e as permissões.
3. Confirme que o fluxo de trabalho implante a partir do branch padrão, não de um pull request não mesclado.
4. Solicite as correções necessárias e revise o diff atualizado. Aguarde a aprovação das verificações necessárias do pull request antes de autorizar uma mesclagem.

## Autorizar a mesclagem e a implantação

> [!WARNING]
> O prompt a seguir autoriza o agente a mesclar o pull request revisado, alterar as configurações do Pages no repositório e publicar o site. Envie-o somente depois de concluir sua revisão e confirmar o repositório e o pull request. As configurações de aprovação podem permitir essas ações sem outro prompt de confirmação.

Substitua `<PR_NUMBER>` pelo número do pull request que você revisou e envie este prompt separado:

```plaintext
Eu revisei o pull request <PR_NUMBER> deste repositório e autorizo sua mesclagem e implantação. Habilite o GitHub Pages usando o GitHub Actions, mescle esse pull request somente depois que as verificações necessárias forem aprovadas e monitore a implantação até que ela seja concluída com sucesso. Informe a URL final do site ativo. Se você não tiver permissão para habilitar o Pages ou mesclar o pull request, informe exatamente o que preciso aprovar ou fazer; não informe sucesso até o site estar ativo.
```

![Diagrama em três etapas: um pull request do space-quiz mesclado; uma execução bem-sucedida de Deploy website no GitHub Actions, com as etapas Build website, Upload artifact e Deploy to Pages; e o Space Quiz ativo em yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verificar a implantação

1. Acompanhe a execução da implantação no GitHub Actions até que ela seja concluída com sucesso.
2. Abra a URL informada e confirme que o Space Quiz é carregado.

Se o agente não conseguir habilitar o Pages ou mesclar o pull request, siga as instruções específicas fornecidas por ele. Não considere a tarefa concluída até que a implantação seja bem-sucedida e o site ativo seja carregado.

## Resumo e próximos passos

Seu Space Quiz agora está disponível como um site ativo, e você verificou a implantação em vez de confiar no relatório do agente. Continue na [Lição 13: Revisão e próximos passos][next-lesson].

[next-lesson]: ../13-review/
