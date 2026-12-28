---
title: "Lección 8 - Crear y combinar la solicitud de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas juntos, después crea una solicitud y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las instrucciones, la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ahora los revisarás juntos y abrirás una solicitud de incorporación de cambios. Esta vez permitirás que **Agent Merge** gestione el proceso.

En esta lección tendrás que:

- comprender qué es Agent Merge y cómo automatiza el ciclo de combinación;
- revisar el cambio completo y la evidencia de verificación;
- crear la solicitud de incorporación de cambios del filtrado;
- activar Agent Merge solo después de la revisión y confirmar la combinación.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Cuando lo activas, Copilot puede solucionar las comprobaciones de integración continua que fallen, responder a comentarios de revisión y realizar rebase si hace falta. Después habilita la combinación automática de GitHub si la configuración del repositorio lo permite.

Hasta ahora seleccionabas **Merge pull request** tú mismo. Agent Merge puede asumir esa responsabilidad, pero solo después de revisar el trabajo y decidir que está listo.

## Utiliza Agent Merge

1. Vuelve a tu Codespace.
2. Introduce `/agent` y selecciona **Default**.
3. Pulsa <kbd>Enter</kbd>.
4. Crea la solicitud con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua. Cuando todo funcione, realizará la combinación.
7. Confirma que aparece un mensaje parecido a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protección de ramas, colas de combinación ni permisos faltantes. Si se bloquea, lee el motivo indicado y completa manualmente la combinación revisada cuando tu repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo:

- has comprendido qué es Agent Merge;
- has revisado el cambio completo y la evidencia de verificación;
- has creado la solicitud de filtrado;
- has activado Agent Merge después de la revisión y confirmado la combinación.

A continuación, [explorarás otros comandos rápidos útiles de Copilot CLI][next-lesson].

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
