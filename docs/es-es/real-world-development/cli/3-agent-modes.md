---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una función pequeña al proyecto. Los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para integrarse en el flujo existente de una organización y asegurar que construimos las soluciones adecuadas del modo correcto.

En esta lección tendrás que:

- iniciar una conversación nueva de Copilot a partir de una incidencia de GitHub;
- definir los requisitos en el modo Plan;
- implementar la función en el modo Autopilot;
- revisar el código;
- validar la función manualmente en un navegador reenviado.

## Escenario

El catálogo de Tailspin Toys está creciendo y las personas visitantes necesitan filtrar los juegos por categoría y editor. La incidencia del backlog describe la función, pero detalles como la combinación de filtros requieren acuerdo antes de programar. Usarás el modo Plan para resolver esas decisiones y después autorizarás una implementación acotada con Autopilot.

## Flujo básico

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los fundamentos:

1. Comenzar desde una incidencia que describa el trabajo.
2. Crear un plan de lo que hay que construir.
3. Crear y revisar el código.
4. Ejecutar las pruebas.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios.
7. Tras la revisión y el proceso de integración continua, combinar el código.

> [!NOTE]
> Los detalles exactos varían según el equipo y la organización, pero la mayoría siguen una variante de este flujo.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: tú y el agente trabajáis juntos y el agente espera tu respuesta antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y utiliza Autopilot para implementarlo.

## Comienza desde la incidencia

1. Vuelve a tu Codespace y confirma que el repositorio y el terminal están listos.
2. Confirma que la solicitud de incorporación de cambios de la puntuación por estrellas está combinada.
3. Actualiza `main` y crea una rama:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

5. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
6. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
7. Selecciona la incidencia titulada **Allow users to filter games by category and publisher**.
8. Pulsa <kbd>C</kbd> para añadir la incidencia al mensaje y vuelve a la pestaña **Session**.

La referencia `#7` permite incluir una incidencia o solicitud de GitHub en el contexto.

## Planifica la función de filtrado

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar a Plan.
2. Después de la referencia a la incidencia, introduce:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Responde a las preguntas de Copilot sobre cómo debe funcionar el filtrado.
4. Cuando el plan esté listo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Revisa el plan y pide a Copilot que revise cualquier parte que no coincida con tus decisiones.

## Autoriza Autopilot

1. Selecciona **Accept plan and build on autopilot (recommended)**.
2. Confirma que el indicador muestra **Autopilot**.
3. Observa cómo Copilot sigue el plan, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, por lo que debes revisar primero el plan. Si Copilot informa de dependencias faltantes o conflictos de puertos, resuelve esos problemas antes de dar por completas las comprobaciones.

## Revisa y verifica la implementación

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para volver al modo Interactivo.
2. Introduce `/diff` y revisa la implementación y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Pulsa <kbd>Esc</kbd> para salir de la vista del diff.
5. Revisa el resultado de las comprobaciones y pide a Copilot que resuelva los fallos.

## Explora la nueva funcionalidad

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, por editor y sus combinaciones.
4. Comprueba el comportamiento de restablecimiento y de resultados vacíos.
5. Pide a Copilot que detenga el servidor.

## Resumen y siguientes pasos

Has utilizado distintos modos de conversación para crear y revisar una función. En esta lección:

- has iniciado una conversación nueva a partir de una incidencia;
- has definido los requisitos en el modo Plan;
- has implementado la función con Autopilot;
- has revisado el código;
- has validado la función manualmente en un navegador reenviado.

A continuación, profundizarás en la generación de código y las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
