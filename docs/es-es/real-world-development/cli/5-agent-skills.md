---
title: "Lección 5 - Personalizar y utilizar una habilidad quality-checks"
description: "Explora la habilidad existente quality-checks, personaliza el formato de sus resultados y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escribir código es solo una parte del trabajo: también hay que validar que las pruebas, el lint y las demás comprobaciones de integración continua funcionen.

Para este tipo de tareas, las **habilidades de agente** son la opción adecuada. Las habilidades ayudan a Copilot a ejecutar operaciones repetibles de forma coherente.

En esta lección tendrás que:

- explorar la habilidad existente `quality-checks`;
- personalizar el formato de sus resultados;
- recargar y ejecutar la habilidad.

## Escenario

Tailspin Toys utiliza la habilidad `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos. El equipo quiere mejorar el informe para que los resultados sean más fáciles de leer.

## Instrucciones, scripts y recursos

Las habilidades de agente agrupan instrucciones reutilizables, scripts ejecutables y recursos de apoyo que el agente carga según se necesiten. Se basan en una carpeta con el nombre de la habilidad y un archivo `SKILL.md` con frontmatter y orientación sobre cuándo debe utilizarse.

> [!NOTE]
> Las carpetas adicionales no son obligatorias. La habilidad `quality-checks` de Tailspin Toys solo contiene `SKILL.md`, porque utiliza los comandos existentes del proyecto.

Las habilidades pueden residir en `.github/skills` del proyecto o en `~/.copilot/skills`.

## Explora la habilidad

1. Vuelve a tu Codespace y abre `.github/skills/quality-checks/SKILL.md`.
2. Lee los campos `name` y `description` del principio.
3. Revisa las instrucciones y observa cómo guían las pruebas y el lint.
4. Comprueba que todavía no existe una sección **Results output formatting**.

## Ejecuta la habilidad antes de cambiarla

Las habilidades se pueden llamar desde Copilot CLI o mediante lenguaje natural.

1. Vuelve a la conversación de filtrado en el modo Interactivo.
2. Introduce:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Revisa el informe generado al final.

## Personaliza el informe

Actualiza la habilidad para informar de qué comando se ejecutó, si superó, falló o quedó bloqueado, y qué mostró la herramienta.

1. Abre `.github/skills/quality-checks/SKILL.md`.
2. Añade al final:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

## Ejecuta la habilidad actualizada

1. Introduce `/skills reload`.
2. Utiliza la misma instrucción que antes:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Compara el nuevo informe con el primero.

## Resumen y siguientes pasos

Has personalizado y utilizado una habilidad reutilizable. En esta lección:

- has explorado `quality-checks`;
- has personalizado el formato de los resultados;
- has recargado y ejecutado la habilidad.

A continuación, permitirás que Copilot interactúe con el sitio mediante [el servidor MCP de Playwright][next-lesson].

## Recursos

- [Especificación de Agent Skills][skill-spec]
- [Ejemplos de habilidades de agente][skill-examples]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[skill-examples]: https://github.com/github/awesome-copilot/tree/main/skills
