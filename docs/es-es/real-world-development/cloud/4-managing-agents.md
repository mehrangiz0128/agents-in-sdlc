---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los ejercicios anteriores pediste al agente de GitHub Copilot en la nube que asumiera tres tareas separadas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente está diseñado para funcionar de forma asincrónica y autónoma, sigue siendo importante supervisar esas tareas.

Hay varias herramientas disponibles para gestionar las tareas asignadas al agente en la nube, incluida la [página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas, explorar las operaciones realizadas e incluso orientar una sesión en curso.

En esta lección tendrás que:

- explorar la página de agentes para supervisar las tareas del agente en la nube;
- orientar una sesión en curso para solicitar una funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo consideró que sería buena idea añadir también un modo claro. Como el trabajo ya estaba actualizando los estilos y añadiendo controles, parecía lógico incluir esta función. Quieres orientar el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisa las tareas del agente de GitHub Copilot en la nube

Veamos el estado actual de todas las tareas asignadas al agente en la nube.

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas en el panel principal y en el panel lateral. Deberías ver las tareas asignadas a Copilot, entre ellas:
   - actualización de la documentación del código;
   - generación de API para modificar juegos;
   - incorporación de un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las acciones realizadas por Copilot, que pueden incluir:
   - clonar el código del repositorio;
   - crear el entorno de Copilot;
   - configurar servidores MCP;
   - realizar distintos pasos para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque que haya adoptado.

4. Observa también el panel de solicitudes de incorporación de cambios que aparece a la derecha. Permite ver la solicitud y los archivos modificados para supervisar el trabajo.

## Orienta el agente en la nube

Ahora que has visto las tareas activas, pide a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la incorporación del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

   ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y ha comenzado el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, añade esta instrucción:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de una tarea del agente en la nube con el diálogo de orientación resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la instrucción.
5. Observa cómo Copilot reconoce la solicitud y la incorpora a su flujo de trabajo.

## Deja que Copilot haga el trabajo

Como antes, Copilot seguirá trabajando en la tarea actualizada e incorporará la nueva solicitud al flujo una vez termine el paso concreto que estaba realizando.

Esta operación tardará varios minutos, por lo que es un buen momento para hacer una pausa y reflexionar sobre todo lo aprendido.

## Resumen y siguientes pasos

Esta lección ha explorado la página de agentes de Copilot, tu centro central para supervisar y orientar las tareas del agente de GitHub Copilot en la nube. Desde este centro de control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado y redirigir tareas en curso para ajustar su alcance o proporcionar orientación adicional.

Has explorado estos conceptos:

- el uso de Mission control y la página de agentes para supervisar las tareas del agente en la nube;
- la redirección de una sesión en curso para solicitar funcionalidad adicional.

Ahora puedes dirigir tu atención a [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
