---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisión del trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas orientadas a mejorar la experiencia de usuario y añadir funcionalidades. Has pedido a Copilot que documente el código, cree una función de juegos relacionados para que el equipo de diseño pueda iterar sobre ella e implemente funciones de accesibilidad, incluidos los modos de alto contraste y claro. Ahora explorarás los cambios de código y, si resulta necesario, proporcionarás comentarios a Copilot para mejorar su trabajo.

### Escenario

Los fundamentos del diseño de software y de DevOps no cambian al incorporar IA generativa. Siempre debes revisar el código generado y seguir el proceso habitual de DevOps. Con esa idea, revisa las propuestas de GitHub Copilot para crear la documentación, la función de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y el agente de GitHub Copilot en la nube

Como el agente en la nube realiza las tareas de forma asincrónica y sin supervisión directa, existen ciertas restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura únicamente a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions y crea un entorno separado y efímero.
- Cualquier flujo de trabajo de GitHub Actions requiere la aprobación de una persona antes de ejecutarse.
- El [acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por explorar la primera solicitud de incorporación de cambios creada por el agente de GitHub Copilot en la nube para añadir documentación al código.

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes.
3. Abre la solicitud cuyo título se parezca a **Add missing documentation**.
4. Selecciona la pestaña **Files changed** y revisa los cambios.
5. Explora el código actualizado, que debe incluir comentarios de documentación TSDoc y otra documentación. Los cambios exactos variarán.
6. Después de revisar las actualizaciones, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Comprueba si hay indicadores de flujos de trabajo a la espera de aprobación.
8. Si hay flujos pendientes, selecciona **Approve and run workflows**.
9. Comprueba que las ejecuciones pasan en la aplicación Astro.

## Solicita cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es una comunicación unidirecional. Puedes mencionar a Copilot en comentarios de la solicitud o en comentarios integrados en el código. Copilot iniciará otra sesión para atender las indicaciones.

- Añade encabezados descriptivos al principio de cada archivo de código.
- Añade comentarios TSDoc a los archivos de TypeScript y Astro.
- Crea un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que solicite un cambio y menciona a **@copilot**.
2. Selecciona **View Session** para observar cómo Copilot realiza el trabajo.
3. Selecciona **Back to pull request** para volver.
4. Cuando Copilot termine los cambios, revisa el nuevo commit en la pestaña **Files changed**.
5. Continúa iterando hasta quedar satisfecho. Luego convierte la solicitud de borrador a lista para revisión y combínala en `main`.

## Revisa la función de juegos relacionados

Vuelve a la solicitud de incorporación de cambios creada para mostrar juegos relacionados en la página de detalles.

1. Vuelve a tu repositorio.
2. Selecciona la pestaña **Pull Requests**.
3. Abre la solicitud cuyo título se parezca a **Show related games on the game details page**.
4. Selecciona **Files changed** y revisa el código generado.
5. Si todo está correcto, vuelve a **Conversation** y aprueba los flujos pendientes si los hubiera.
6. Comprueba que todas las pruebas de la aplicación Astro pasan.

## Revisa las funciones de accesibilidad

Por último, revisa las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta solicitud debe incluir el modo de alto contraste y el modo claro.

1. Vuelve a tu repositorio.
2. Abre la solicitud cuyo título se parezca a **Add high contrast mode to website**.
3. Selecciona **Files changed** y revisa:
   - los componentes de interfaz del selector de modos;
   - el uso de almacenamiento local para conservar las preferencias;
   - los cambios de CSS para ambos modos;
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado;
   - el código JavaScript o TypeScript que gestiona el cambio de modo.

4. Si todo es correcto, vuelve a **Conversation** y aprueba los flujos pendientes.
5. Cambia a la rama creada por Copilot en el Codespace si quieres realizar una prueba manual.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregarle elementos reales del backlog y dedicarte a otra tarea:

- crea un formulario de interés de patrocinadores en la página de detalles del juego;
- implementa paginación en la lista de juegos;
- añade validación de entradas y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el itinerario del agente en la nube. A lo largo de estas lecciones:

- **has inspeccionado los archivos de instrucciones personalizados** para observar su efecto en el resultado del agente;
- **has asignado incidencias al agente de GitHub Copilot en la nube** y observado la configuración, planificación y ejecución asincrónica;
- **has creado y utilizado un agente personalizado** para añadir modos de alto contraste y claro;
- **has utilizado la página de agentes de Copilot como Mission control** para supervisar y orientar una sesión;
- **has revisado e iterado sobre las solicitudes de incorporación de cambios**, utilizando comentarios a `@copilot`.

## Revisión y siguientes pasos

El itinerario del agente en la nube ha finalizado. Si quieres seguir explorando, los demás itinerarios complementan lo que has practicado:

- 🖥️ **[Itinerario de VS Code](../../vscode/)** — explora el modo de agente de Copilot Chat y la integración MCP desde el IDE.
- 💻 **[Itinerario de CLI](../../cli/)** — entrega dos cambios revisados desde la terminal con los modos Plan y Autopilot, habilidades de agente, un agente de control de calidad personalizado, Playwright MCP y Agent Merge.

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
