---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es esencial al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo qué código quieres, sino cómo debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que utilizó Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección tendrás que:

- explorar cómo llegan al agente las instrucciones del repositorio y los archivos de instrucciones con ámbito por ruta;
- actualizar el archivo de instrucciones para garantizar que se sigan los estándares;
- observar el impacto de los archivos de instrucciones en el código.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que pueda comprender mejor tu estilo de programación y tus requisitos.

Hay dos tipos de archivo de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en cada solicitud realizada en el repositorio;
- `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivo o tareas concretas.

## Explora los archivos del proyecto

1. Vuelve a tu Codespace y abre `.github/copilot-instructions.md` en el editor.
2. Revisa la descripción del proyecto y sus directrices de código.
3. Abre `.github/instructions` y explora los archivos disponibles para Astro, Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md` y revisa su campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

## Actualiza las instrucciones

Las instrucciones existentes son un buen comienzo, pero falta una directriz. Modifica el archivo principal `copilot-instructions.md` para garantizar que el código TypeScript nuevo incluya comentarios TSDoc.

1. Localiza la sección **Code formatting guidance**, alrededor de la línea 35.
2. Añade este último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guarda automáticamente.

## Utiliza las instrucciones actualizadas

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar los cambios, sal y reanuda la conversación de filtrado para que Copilot use las nuevas directrices sin perder el contexto de la función.

1. Si la conversación sigue abierta, introduce `/exit`.
2. Desde la raíz del repositorio en la rama `game-filters-cli`, reanuda:

   ```bash
   copilot --resume
   ```

3. Pide a Copilot que aplique las instrucciones nuevas:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados. Confirma que los comentarios TSDoc describen el código con precisión.

## Resumen y siguientes pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y has aplicado un estándar nuevo a tu función.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para comprobar de forma constante el lint y las pruebas.

## Recursos

- [Añadir instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot — colección de instrucciones, agentes y recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
