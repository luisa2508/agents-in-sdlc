---
title: "Lección 12 - Implementa el sitio con GitHub Pages"
description: "Usa la aplicación de GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de extracción y comprobar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale una ubicación pública a Space Quiz implementándolo con GitHub Pages. Copilot puede preparar el flujo de trabajo y guiar la implementación, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección:

- solicitarás a Copilot que configure una implementación de GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de extracción antes de fusionarla;
- seguirás la implementación y comprobarás el sitio publicado.

## Escenario

Space Quiz ya está en un repositorio de GitHub, pero las personas necesitan una forma sencilla de probarlo. Publicar el sitio de archivo único con GitHub Pages lo pone a disposición mediante una URL pública sin añadir un servidor ni una dependencia de runtime.

## Pide a Copilot que prepare la implementación

> [!WARNING]
> Crear una solicitud de extracción puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta indicación. Con **Aprobar todo**, no esperes una solicitud de confirmación independiente.

En la sesión de Copilot para `space-quiz`, envía esta indicación:

```plaintext
Prepara una implementación de GitHub Pages para este repositorio. Crea un flujo de trabajo de GitHub Actions que compile el sitio si es necesario y lo implemente en GitHub Pages después de que los cambios lleguen a la rama predeterminada. Añade un README que describa la aplicación y explique cómo ejecutarla localmente si todavía no existe. Crea una solicitud de incorporación de cambios con estos cambios e informa de su enlace y de cualquier configuración o permiso de Pages necesario. No combines, no habilites la combinación automática, no cambies la configuración de Pages ni implementes. Detente y espera mi revisión.
```

## Revisa el flujo de trabajo y la solicitud de extracción

1. Confirma que el README se añade solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud de extracción, incluidos los pasos de compilación e implementación del flujo de trabajo, los activadores y los permisos.
3. Confirma que el flujo de trabajo se implementa desde la rama predeterminada, no desde una solicitud de extracción sin fusionar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que superen las comprobaciones requeridas antes de autorizar la fusión.

## Autoriza la fusión y la implementación

> [!WARNING]
> La siguiente indicación autoriza al agente a fusionar la solicitud de extracción revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de revisar el repositorio y la solicitud de extracción y confirmar ambos. La configuración de aprobaciones puede permitir estas acciones sin otra solicitud de confirmación.

Sustituye `<PR_NUMBER>` por el número de la solicitud de extracción que revisaste y envía esta indicación independiente:

```plaintext
He revisado la solicitud de incorporación de cambios <PR_NUMBER> de este repositorio y autorizo su combinación y implementación. Habilita GitHub Pages mediante GitHub Actions, combina esa solicitud solo después de que superen las comprobaciones necesarias y supervisa la implementación hasta que termine correctamente. Informa de la URL final del sitio activo. Si no tienes permiso para habilitar Pages o combinar cambios, indícame exactamente qué debo aprobar o hacer; no informes de que ha terminado correctamente hasta que el sitio esté activo.
```

![Diagrama de tres etapas: una solicitud de extracción fusionada de space-quiz; una ejecución correcta de GitHub Actions Deploy website con los pasos Build website, Upload artifact y Deploy to Pages; y el Space Quiz publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Comprueba la implementación

1. Sigue la ejecución de implementación de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que Space Quiz se carga.

Si el agente no puede activar Pages o fusionar la solicitud de extracción, sigue las instrucciones específicas que te proporcione. No des por finalizada la tarea hasta que la implementación se haya completado y el sitio publicado se haya cargado.

## Resumen y siguientes pasos

Ahora Space Quiz está disponible como sitio activo y has comprobado la implementación en lugar de confiar en el informe del agente. Continúa con [Lección 13: Revisión y siguientes pasos][next-lesson].

[next-lesson]: ../13-review/
