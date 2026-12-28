---
title: "Lição 8 - Criar e mesclar a PR do recurso"
description: "Revise juntos a filtragem, as instruções, a atualização da habilidade, o perfil de QA e os testes, depois crie uma PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações das instruções, a atualização da habilidade, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma branch. Agora é hora de revisá-los juntos e abrir uma pull request. Você mesclou a PR da avaliação por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações das instruções, a atualização da habilidade e o agente de QA em algumas PRs distintas. Para simplificar o workshop, mantemos todo o fluxo de filtragem e qualidade em uma conversa e uma branch, com todo o trabalho incluído nesta PR.

Nesta lição, você irá:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida do merge.
- inspecionar a alteração completa do recurso e as evidências de verificação.
- criar a PR de filtragem.
- habilitar o Agent Merge somente após a revisão e confirmar o merge da PR.

## Cenário

Durante todo o fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora a Tailspin Toys deseja automatizar o restante do trabalho da PR, mantendo a autorização do merge sob controle da pessoa desenvolvedora.

## Introdução ao Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para integrar uma pull request. Quando habilitado, o Copilot trata os itens que estão bloqueando a PR — corrige falhas de verificações de integração contínua (CI), responde a comentários de revisão e faz rebase quando necessário — e, em seguida, habilita o auto-merge do GitHub quando o repositório permitir.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que ele está pronto antes de habilitar o Agent Merge.

## Usar o Agent Merge para gerenciar a PR

Com todo o código criado, revise-o em conjunto, crie a PR e permita que o Agent Merge gerencie o restante do processo.

1. Volte ao seu Codespace.
2. Abra o diálogo do agente informando `/agent`.
3. Selecione **Default** na lista de opções e pressione <kbd>Enter</kbd>.
4. Crie uma nova PR com o comando `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará a integração contínua da PR. Quando tudo tiver sido aprovado, ele realizará o merge.
7. Confirme que aparece uma mensagem do Copilot semelhante a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de merge, configurações do repositório ou permissões ausentes. Se ele estiver bloqueado, leia o motivo informado e conclua o merge revisado manualmente quando o repositório permitir.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo geração de código, testes e validação, além do processo da pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge.
- inspecionou a alteração completa do recurso e as evidências de verificação.
- criou a PR de filtragem.
- habilitou o Agent Merge somente após a revisão e confirmou o merge da PR.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional à nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
