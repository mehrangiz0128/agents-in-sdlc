---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Muy pocas organizaciones, si es que hay alguna, no tienen dificultades con la deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que requiere actualizaciones o solicitudes de funciones que llevan tiempo en el backlog por falta de tiempo para implementarlas. El agente de GitHub Copilot en la nube puede realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una solicitud de incorporación de cambios en borrador para que la revise una persona desarrolladora. Esto permite delegar tareas tediosas y acelerar el desarrollo, para que el equipo pueda centrarse en problemas de mayor alcance.

Explorarás los siguientes conceptos con el agente de GitHub Copilot en la nube:

- personalización del entorno para generar código;
- ejecución segura de las operaciones;
- importancia de definir correctamente el alcance de las incidencias;
- asignación de incidencias a Copilot.

## Escenarios

Tailspin Toys tiene algo de deuda técnica que quiere resolver. Las personas contratistas que crearon la primera versión del sitio dejaron la documentación en un estado poco adecuado —de hecho, prácticamente inexistente—. Como primer paso, quieren añadir comentarios de documentación TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quieren que la página de detalles de cada juego muestre títulos relacionados de la misma categoría, para que las personas puedan seguir explorando. No necesitan una implementación completamente pulida todavía; les sirve una implementación que puedan usar para probar la experiencia de usuario. Esta tarea está bloqueada por otras incidencias de mayor prioridad.

Ambos son ejemplos de trabajo que puede quedar aplazado y que resulta adecuado para asignar al agente de GitHub Copilot en la nube. El agente podrá trabajar de forma asincrónica mientras la persona desarrolladora se dedica a otras tareas y después revisará el trabajo realizado.

## Presentación del agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, como haría una persona desarrolladora. Al igual que con una persona, puedes [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot crea una solicitud de incorporación de cambios en borrador para hacer seguimiento, configura un entorno y comienza a trabajar. Puedes consultar la sesión mientras está en ejecución o después de finalizar. Cuando esté listo para que revises la solución propuesta, te mencionará en la solicitud de incorporación de cambios.

## Importancia de instrucciones bien definidas

No hay magia en GitHub Copilot: no puedes omitir el razonamiento necesario. Incluso las operaciones aparentemente sencillas adquieren complejidad al explorar sus detalles, así que [ten cuidado al definir el alcance de las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como a una pareja de programación con IA: trabaja por etapas, aprende, prueba y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por añadir IA generativa.

## Añadir documentación

Todas las personas entienden la importancia de la documentación, pero muchos proyectos tienen información desactualizada o carecen de ella por completo. Este es el tipo de deuda técnica que suele quedar sin abordar y puede ralentizar la productividad y dificultar el mantenimiento del código o la incorporación de nuevas personas. Por fortuna, Copilot es útil para crear documentación y esta incidencia resulta adecuada para asignarla al agente de GitHub Copilot en la nube.

1. Navega a tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación de incidencias.
4. Selecciona **Blank issue** para crear la nueva incidencia.
5. Establece el **Title** como `Code lacks documentation`.
6. Establece la **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecciona **Create** para crear la incidencia.
8. En la barra lateral derecha, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

## Añadir una sección de juegos relacionados

Como hemos visto, una gran ventaja del agente de GitHub Copilot en la nube es la posibilidad de repartir el trabajo: tú puedes dedicarte a un conjunto de tareas mientras el agente se ocupa de otro. Aunque añadir una sección de juegos relacionados quizá no tarde mucho, ese tiempo puede emplearse en otras tareas.

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** y después **Blank issue**.
4. Establece el **Title** como `Show related games on the game details page`.
5. Establece la **Description** como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. Selecciona **Create**.
7. En la barra lateral derecha, selecciona **Assign to Copilot**.
8. Selecciona **Assign**.

## Resumen y siguientes pasos

Esta lección ha explorado el [agente de GitHub Copilot en la nube][copilot-agents]. Con el agente en la nube puedes asignar incidencias a Copilot para que las resuelva de forma asincrónica. Puedes utilizarlo para reducir deuda técnica, crear funciones nuevas o ayudar a migrar código entre frameworks.

Has explorado estos conceptos:

- personalización del entorno para generar código;
- ejecución segura de las operaciones;
- importancia de definir correctamente el alcance de las incidencias;
- asignación de incidencias a Copilot.

Ahora puedes dirigir tu atención a la creación y el uso de agentes personalizados.

## Recursos

- [Acerca del agente de GitHub Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas del flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
