---
title: "Lección 7 - Crear y utilizar un agente de control de calidad"
description: "Crea un agente personalizado de QA que combine requisitos de incidencias, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar el filtrado en el navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso de QA claramente definido.

En esta lección tendrás que:

- explorar cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP;
- crear e inspeccionar un perfil reutilizable de control de calidad;
- seleccionar el agente de QA y revisar sus resultados frente a la incidencia.

## Crea el perfil de QA

Antes de abrir la solicitud de incorporación de cambios de la función, pide a Copilot que cree un perfil reutilizable de QA. El perfil definirá las comprobaciones y los límites que debe respetar.

Pide al agente predeterminado que cree el perfil:

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## Inspecciona el perfil

Antes de usar el agente nuevo, revisa su perfil para confirmar que ha recogido el flujo de QA previsto y sus límites.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Revisa el frontmatter; `description` es obligatorio y `name` identifica el nombre mostrado.
3. Confirma que QA comienza con los requisitos, sigue las instrucciones del repositorio, ejecuta `quality-checks` y utiliza Playwright MCP.
4. Confirma que incluye evidencias, pide permiso antes de modificar código y no confirma cambios ni abre solicitudes.

## Ejecuta QA frente a la incidencia

1. Activa el agente con:

   ```plaintext
   /agent QA
   ```

2. Pide al agente que revise la función:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee el informe y comprueba si la función está lista.

## Resumen y siguientes pasos

Has añadido un rol especializado reutilizable al flujo y revisado su trabajo.

Ahora tienes implementados la función, las instrucciones, la habilidad, el perfil de QA, las pruebas y el informe de verificación. A continuación, [los reunirás en una solicitud de incorporación de cambios y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
