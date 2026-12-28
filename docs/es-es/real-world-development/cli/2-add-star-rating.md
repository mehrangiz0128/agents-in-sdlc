---
title: "Lección 2 - Añadir puntuaciones con estrellas: una mejora rápida"
description: "Utiliza Copilot CLI para modificar las tarjetas de juegos, revisa el cambio en un navegador reenviado y combínalo como primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, puedes realizar el primer cambio en el proyecto. Será pequeño: los juegos ya tienen una puntuación por estrellas en sus datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección tendrás que:

- iniciar una conversación de Copilot centrada en una rama de función;
- pedir al agente que realice un cambio pequeño;
- revisar el cambio con `/diff`;
- ejecutar la aplicación para comprobarlo en un navegador reenviado;
- abrir y combinar tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una puntuación por estrellas, que ya aparece en la página de detalles. Sin embargo, las tarjetas de la página principal solo muestran el título, la categoría, el editor y la descripción. Como prueba inicial, harás que el agente muestre la puntuación existente en cada tarjeta: un cambio pequeño y autocontenido, perfecto para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el espacio en el que trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de CLI utiliza el repositorio y la rama de Git que estén activos en el terminal, en lugar de crear un worktree dedicado. Las conversaciones guardadas permiten volver a la misma conversación más adelante, mientras que los archivos y la rama siguen siendo estado ordinario de Git en el disco.

Dentro de una conversación verás:

- tus instrucciones y las respuestas del agente;
- la actividad de herramientas del agente mientras explora y modifica archivos;
- los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

1. Vuelve a tu Codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot:

   ```bash
   copilot --yolo
   ```

4. Inicia una sesión nueva con `/new` y pulsa <kbd>Enter</kbd>.
5. Utiliza esta instrucción para solicitar el cambio:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explora el proyecto, encuentra los archivos que muestran los detalles de los juegos y crea el código necesario.

## Revisa el diff

Todo cambio generado por IA merece una revisión antes de combinarse, incluso si es pequeño.

1. Introduce `/diff` y revisa cada archivo modificado.
2. Confirma que la tarjeta muestra la puntuación numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa el resultado de las comprobaciones ejecutadas por Copilot y pídele que corrija los fallos.
5. Al terminar, pulsa <kbd>Esc</kbd> para salir de la vista del diff.

> [!NOTE]
> Copilot, como todas las herramientas de IA generativa, es probabilista y no determinista. El código exacto puede variar; revisa el comportamiento en lugar de esperar una implementación concreta.

## Comprueba los cambios

No basta con leer el código y suponer que funciona. Pide a Copilot que inicie el sitio web para examinar la interfaz actualizada en el navegador reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas muestran las puntuaciones sobre cinco.
4. Vuelve a Copilot y pídele que detenga el servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abre y combina tu primera solicitud de incorporación de cambios

1. Pide al agente predeterminado que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`. Copilot CLI envía el commit existente al crear la solicitud y muestra su URL.
3. Abre la solicitud manteniendo pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la URL.
4. Revisa los archivos modificados y las comprobaciones.
5. Cuando esté listo, selecciona **Merge pull request** y confirma la combinación.
6. Vuelve a tu Codespace y sal de Copilot CLI con `/exit`.
7. Actualiza `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y siguientes pasos

¡Enhorabuena! Has publicado tu primer cambio con GitHub Copilot CLI. En concreto:

- has iniciado una conversación centrada en una rama de función;
- has indicado al agente que modificara las tarjetas de juegos;
- has revisado el cambio con `/diff`;
- has ejecutado la aplicación para comprobar las puntuaciones en un navegador reenviado;
- has abierto y combinado tu primera solicitud de incorporación de cambios.

A continuación, [comenzarás a partir de la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson] para crear una función mayor.

## Recursos

- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
