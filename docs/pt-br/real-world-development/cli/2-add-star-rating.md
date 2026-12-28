---
title: "Lição 2 - Adicionar avaliações por estrelas"
description: "Use o Copilot CLI para explorar a Tailspin Toys e implementar a avaliação por estrelas."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Nesta lição, você usará o GitHub Copilot CLI para explorar o aplicativo Tailspin Toys e fazer uma primeira alteração no código. Você começará com uma issue, usará o agente para examinar o projeto e implementará uma nova funcionalidade de avaliação por estrelas.

> [!NOTE]
> Esta lição pressupõe que o repositório `tailspin-toys` esteja aberto no Codespace e que o Copilot CLI já esteja instalado.

## Cenário

A Tailspin Toys quer mostrar uma avaliação por estrelas em cada card de jogo. A issue já está no repositório e fornece os requisitos do recurso.

## Abrir o Copilot CLI

No terminal integrado do VS Code, execute:

```bash
copilot
```

O Copilot CLI oferece sessões interativas nas quais você pode conversar com o agente, pedir que ele explore o projeto e autorizar alterações no código.

## Encontrar a issue

Peça ao Copilot para listar as issues abertas no repositório:

```plaintext
Liste as issues abertas no repositório. Identifique uma issue adequada para uma primeira implementação.
```

Use o campo exato fornecido pela issue. Não selecione ou implemente uma issue que não corresponda ao cenário deste workshop.

## Implementar o recurso

Envie ao agente um prompt que descreva a issue e peça uma implementação completa:

```plaintext
Implemente a issue selecionada. Explore o projeto, identifique os arquivos relevantes e adicione testes. Não crie uma branch nem abra uma pull request sem antes pedir autorização.
```

Revise o plano do agente e as alterações propostas. Solicite correções antes de autorizar qualquer comando que possa alterar o repositório.

## Verificar o resultado

Peça ao Copilot que execute testes e verifique o aplicativo:

```plaintext
Execute os testes relevantes e resuma os resultados. Em seguida, mostre como posso verificar o recurso no navegador.
```

Use o terminal e o navegador para confirmar que as avaliações por estrelas aparecem corretamente e que o estado sem avaliação é exibido conforme o esperado.

## Abrir uma pull request

Depois de revisar as alterações e executar as verificações, peça ao agente que crie uma PR:

```plaintext
Crie uma pull request para estas alterações. Resuma o que mudou, indique a issue relacionada e informe o link da PR.
```

## Resumo

Você usou o Copilot CLI para encontrar uma issue, explorar o código, implementar uma funcionalidade e verificar o resultado. Os próximos exercícios ampliarão esse fluxo de trabalho com modos de agente e instruções personalizadas.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
