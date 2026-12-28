---
title: "Lección 9 - Comandos rápidos en GitHub Copilot CLI"
description: "Explora comandos rápidos para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ocurre con cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye numerosos comandos rápidos para interactuar con ella. Ya has utilizado `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás otros útiles.

En esta lección tendrás que:

- utilizar `/context` y `/compact` para ver cómo Copilot gestiona el contexto;
- utilizar `/model` para consultar los modelos disponibles;
- aprender cómo `/share` puede exportar o compartir una sesión;
- explorar opciones para trabajo paralelo, worktrees y delegación al agente en la nube.

## Gestiona el contexto

1. Vuelve a tu Codespace y inicia Copilot CLI si todavía no está abierto.
2. Introduce `/context`.
3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto.
4. Compacta la conversación con `/compact`.
5. Introduce `/context` de nuevo y compara el resultado.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando se llena la ventana. Usa `/compact` si quieres elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea distinta.

## Elige el modelo

1. Introduce `/model`.
2. Revisa los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

El comando `/share` puede exportar una sesión a Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share`.
2. Si quieres compartirla, elige `/share file` para una exportación Markdown local.
3. Revisa el contenido antes de enviarlo o publicar un gist. Puede incluir instrucciones, respuestas y detalles del proyecto.

No publiques contenido que tu equipo no haya autorizado compartir.

## Opcional: amplía o delega

- `/fleet` puede repartir subtareas independientes entre subagentes.
- `/worktree` puede crear un worktree aislado.
- `/delegate` puede enviar una tarea al agente de GitHub Copilot en la nube.

Prueba estas opciones solo con una tarea nueva y bien definida. Revisa el resultado mediante el flujo habitual. Si quieres profundizar, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y siguientes pasos

Has utilizado comandos rápidos para configurar Copilot CLI, compartir sesiones y comprender su funcionamiento.

Cierra el recorrido [revisando lo aprendido][next-lesson] y los próximos pasos.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente de GitHub Copilot en la nube][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
