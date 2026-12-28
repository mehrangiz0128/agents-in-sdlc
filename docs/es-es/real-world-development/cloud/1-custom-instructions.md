---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es esencial cuando se trabaja con inteligencia artificial generativa. Si una tarea debe realizarse de una forma concreta, o hay información de contexto que Copilot debe conocer, debes asegurarte de que ese contexto sea accesible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esas indicaciones, para que Copilot comprenda no solo qué quieres hacer, sino cómo quieres hacerlo.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación a través de las instrucciones personalizadas del repositorio y los archivos de instrucciones con ámbito por ruta;
- añadirás un nuevo estándar aplicable a todo el repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los itinerarios de VS Code y CLI, aquí no ejecutarás un mensaje **antes/después**. El agente de GitHub Copilot en la nube trabaja de forma asincrónica sobre incidencias de GitHub, por lo que su efecto es más difícil de comparar en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de incorporación de cambios creadas por el agente en la nube.

## Archivos de instrucciones

### Escenario

Como corresponde a una empresa seria de desarrollo, Tailspin Toys tiene directrices y requisitos para las prácticas de desarrollo. Entre ellos:

- La capa de datos siempre debe tener pruebas unitarias.
- La interfaz debe utilizar el modo oscuro y tener un aspecto moderno.
- La documentación debe añadirse al código mediante comentarios de documentación TSDoc.
- Cada archivo debe incluir al principio un bloque de comentarios que describa su finalidad.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información adecuada para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que pueda comprender mejor tu estilo de programación y tus requisitos. Esta función permite orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes indicar convenciones de código, bibliotecas e incluso los tipos de comentarios que prefieres. Puedes crear instrucciones para todo el repositorio o para tipos de archivo específicos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **cada** solicitud realizada en el repositorio. Debe contener información a nivel de proyecto: contexto relevante para la mayoría de las solicitudes enviadas a Copilot desde Chat o CLI. Puede incluir el stack tecnológico, una descripción de lo que se construye, las mejores prácticas y otras indicaciones globales.
- Los archivos `.github/instructions/*.instructions.md` se pueden crear para tareas o tipos de archivo concretos. Permiten establecer directrices para lenguajes como TypeScript o Astro, o para tareas como crear un componente de interfaz o un conjunto nuevo de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu IDE, los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para completar código ni para sugerencias de edición.
>
> Copilot Chat, Copilot CLI y el agente de GitHub Copilot en la nube utilizan tanto los archivos del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.

## Explora los archivos de instrucciones personalizados de este proyecto

Tómate un momento para leer los archivos de instrucciones incluidos con este repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y fíjate en la breve descripción del proyecto y en secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre la carpeta `.github/instructions` y revísala. Verás instrucciones para archivos Astro, la capa de datos Drizzle, las pruebas y otros aspectos.
4. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` situado al principio: establece un patrón global relativo a la raíz del repositorio que determina a qué archivos se aplica la instrucción. Por ejemplo, cualquier archivo de prueba de TypeScript que coincida con `**/*.test.ts`.
5. Revisa las instrucciones específicas para crear pruebas unitarias de este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de código del proyecto, pero todavía no exige documentación dentro del código. En los próximos pasos añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Añade un estándar nuevo al repositorio

El siguiente paso es la única modificación que realizarás aquí: añade una regla global que exija que la documentación viva dentro del código mediante comentarios TSDoc y un encabezado al principio de cada archivo. El agente en la nube incorporará esta regla al trabajar en las incidencias que asignemos más adelante.

Antes de editar, crea una rama:

```bash
git checkout -b custom-instructions-cloud
```

Abre de nuevo `.github/copilot-instructions.md` y busca la sección **Code formatting requirements**, cerca de la línea 27. Observa que documenta los estándares de código del proyecto, pero todavía no contiene una regla para la documentación dentro del código.

Añade las siguientes líneas de Markdown justo debajo de los estándares existentes:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Guarda `copilot-instructions.md`.

## Confirma, envía y combina la actualización de instrucciones

El agente en la nube lee los archivos de instrucciones de la rama a la que apunte la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, Copilot creará la rama a partir de `main`, por lo que tus cambios deben estar en `main`.

1. Prepara y confirma el cambio:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala. El agente en la nube leerá estas instrucciones al trabajar en las incidencias que se asignen a continuación.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir la rama y confirmar directamente en `main`. El paso de la rama reproduce cómo se gestionaría el trabajo en un proyecto real.

## Resumen y siguientes pasos

Has explorado cómo Copilot recibe contexto de los archivos de instrucciones y has añadido un nuevo estándar aplicable a todo el repositorio en `.github/copilot-instructions.md`. Verás ese estándar reflejado en las solicitudes de incorporación de cambios que genere el agente en la nube durante el resto de este itinerario.

A continuación, [asigna tu primera incidencia al agente de GitHub Copilot en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para la personalización de GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot — colección de archivos de instrucciones, agentes personalizados y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
