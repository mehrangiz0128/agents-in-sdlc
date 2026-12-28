---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El contexto es esencial al trabajar con IA generativa. Las instrucciones personalizadas permiten indicar a Copilot las convenciones, preferencias y restricciones del proyecto.

En este ejercicio:

- explorarás los archivos de instrucciones del repositorio;
- añadirás un estándar de documentación;
- observarás cómo Copilot aplica esas instrucciones al código.

## Explora las instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Revisa la descripción del proyecto y las secciones de estándares de código.
3. Abre `.github/instructions` y explora las instrucciones para Astro, Drizzle, pruebas y otros tipos de archivo.
4. Abre `.github/instructions/unit-tests.instructions.md` y revisa el campo `applyTo`.

## Añade un estándar

Localiza la sección **Code formatting guidance** y añade esta directriz:

```markdown
- All new TypeScript should contain TSDoc comments for documentation purposes.
```

Después solicita a Copilot que revise el código existente y aplique el nuevo estándar.

## Resumen

Has añadido contexto específico del proyecto y puedes comprobar cómo afecta a las respuestas y modificaciones de Copilot.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
