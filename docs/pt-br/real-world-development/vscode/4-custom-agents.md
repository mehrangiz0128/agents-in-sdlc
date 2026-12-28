---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Neste exercício, você continuará trabalhando com o agente de nuvem do GitHub Copilot e criará um agente personalizado para orientar uma tarefa especializada.

## Cenário

A Tailspin Toys quer melhorar a acessibilidade da plataforma. A equipe de design solicitou um modo de alto contraste que pessoas usuárias possam ativar e desativar.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já existe no repositório:

1. Abra `.github/agents/accessibility.md`.
2. Revise o frontmatter e a descrição do agente.
3. Leia as responsabilidades, práticas recomendadas, exemplos e armadilhas.

Os agentes personalizados permitem encapsular expertise específica da equipe e instruções reutilizáveis.

## Criar uma issue

1. Acesse o repositório no GitHub.
2. Selecione **Issues** e depois **New issue**.
3. Crie uma issue em branco com o título `Add high contrast mode to website`.
4. Use uma descrição que solicite uma opção de modo de alto contraste persistida em `localStorage`.
5. Selecione **Create** e atribua a issue ao Copilot.
6. Selecione o agente personalizado **Accessibility agent** antes de atribuir.

O agente começará a trabalhar em segundo plano e criará uma pull request.

## Revisar o trabalho

No centro de controle de agentes, acompanhe a sessão, revise as alterações e confirme que o recurso segue os padrões de acessibilidade.

## Próximos passos

Na próxima lição, você acompanhará a sessão do agente e aprenderá a orientar o trabalho em andamento.

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
