---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar el filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escribir código es solo una parte del trabajo: también hay que trabajar con datos, servicios externos y automatizaciones. Aquí entran en juego los servidores MCP.

En esta lección tendrás que:

- comprender qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- añadir el servidor MCP de Playwright si todavía no está disponible;
- pedir al agente que controle un navegador y explore el filtrado.

## Qué es MCP

[Model Context Protocol (MCP)][mcp-blog-post] permite a los agentes de IA comunicarse con herramientas y servicios externos. Los servidores MCP actúan como puente entre el agente y esas herramientas.

Ejemplos conocidos:

- **[Servidor MCP de GitHub][github-mcp]**: ofrece acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona automatización del navegador.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de utilizarlos, revisa su código fuente, verifica la editorial y considera sus implicaciones de seguridad.

## Añade Playwright MCP

Si el servidor MCP de Playwright todavía no está disponible, añádelo.

1. Vuelve a tu Codespace.
2. Abre el diálogo `/mcp add` desde Copilot CLI.
3. En **Name**, introduce `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo **STDIO** y pulsa <kbd>Enter</kbd>.
5. Pega este comando:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Guarda con <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux).
7. Pulsa <kbd>Esc</kbd> para salir del diálogo.

## Pide a Copilot que explore la función con Playwright

Utiliza esta instrucción:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Observa los pasos que realiza Copilot en el navegador y lee su informe.

## Resumen y siguientes pasos

Has utilizado Playwright MCP para explorar tu función en un navegador real desde Copilot CLI.

A continuación, [crearás un agente personalizado de control de calidad][next-lesson] que reúne la habilidad y las herramientas del navegador.

## Recursos

- [Qué es MCP][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
