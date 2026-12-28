---
title: "Lección 10 - Resumen y siguientes pasos"
description: "Recapitula el flujo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo continuo con Tailspin Toys:

- preparaste un Codespace e instalaste Copilot CLI;
- añadiste puntuaciones por estrellas y combinaste tu primera solicitud;
- comenzaste desde la incidencia de filtrado, definiste el enfoque en Plan y lo construiste con Autopilot;
- utilizaste instrucciones personalizadas y una habilidad reutilizable de comprobaciones de calidad;
- añadiste Playwright MCP y exploraste el filtrado en un navegador real;
- creaste un agente de QA y revisaste los requisitos, las pruebas y el navegador;
- revisaste el cambio completo y autorizaste Agent Merge.

## Lo que has publicado

El taller tiene dos solicitudes principales:

1. **Puntuaciones por estrellas:** muestra la propiedad existente `starRating` y un estado explícito de sin valorar en las tarjetas.
2. **Filtrado y comprobaciones de calidad:** implementa el filtrado, actualiza las instrucciones, personaliza el informe de calidad, crea el perfil de QA y añade las pruebas asociadas.

## Distintas formas de verificar

Has comprobado el código mediante pruebas automatizadas, inspección manual del navegador y exploración del navegador por Copilot mediante MCP. La habilidad `quality-checks` ejecutó las pruebas unitarias, el lint y las comprobaciones de tipos. QA reunió esos resultados con la revisión de requisitos y cobertura antes de preparar la solicitud.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. Reutiliza las personalizaciones en distintas conversaciones y ajústalas a las necesidades del equipo:

- las instrucciones establecen estándares;
- las habilidades describen tareas repetibles;
- los agentes personalizados definen funciones especialistas;
- los servidores MCP conectan herramientas externas.

Haz coincidir el **modo y el modelo** con la tarea: utiliza **Plan** antes de construir, **Interactive** para cambios centrados y **Autopilot** para tareas bien definidas.

## Más por explorar

- `/review` para solicitar una revisión del código;
- `/rubber-duck` para conversar sobre un problema;
- `/fleet` para orquestar subtareas en paralelo;
- `/worktree` para aislar una tarea;
- `/delegate` para enviar trabajo al agente en la nube.

## Siguientes pasos

La mejor forma de mejorar con cualquier herramienta es seguir utilizándola. Compártelo con tu equipo y aprende de sus experiencias.

Si quieres ampliar Tailspin Toys desde la terminal, continúa con la [serie opcional Foundry Backer Concierge][foundry]. Para comparar entornos, consulta el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
