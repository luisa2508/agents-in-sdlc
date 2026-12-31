---
slug: es-es/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** en VS Code incorpora GitHub Copilot al editor de código que ya utilizas. Trabajando en Visual Studio Code y GitHub Codespaces, utilizarás Copilot Chat en el modo agente, conectarás herramientas externas mediante MCP y confiarás en agentes personalizados, todo sin salir del IDE, donde Copilot tiene acceso completo a tus archivos, terminal y problemas.

Comenzarás añadiendo instrucciones personalizadas y observando cómo Copilot las sigue, después utilizarás el modo agente para crear una función de filtrado en toda la interfaz, la capa de datos y las pruebas. A continuación, conectarás el servidor de Playwright MCP y permitirás que Copilot controle un navegador para probar la función antes de abrir una solicitud de extracción. Por último, revisarás y utilizarás un agente personalizado para el trabajo de accesibilidad y supervisarás, orientarás e iterarás sobre los cambios de Copilot, todo sin salir del editor.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Prerrequisitos][ex0] | Configuración | Crea el repositorio y el codespace |
| [1. Instrucciones personalizadas][ex1] | Contexto | Añade y verifica instrucciones personalizadas en VS Code |
| [2. Modo agente][ex2] | Generación de código | Crea una función de filtrado con el modo agente |
| [3. MCP con Playwright][ex3] | Herramientas externas | Prueba la función en un navegador con el servidor MCP de Playwright |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revisa y utiliza agentes personalizados |
| [5. Gestión de agentes][ex5] | Supervisión | Supervisa y orienta las sesiones de agentes |
| [6. Iteración][ex6] | Revisión | Revisa localmente el trabajo de Copilot y elige los siguientes pasos |
| [Opcional: Incorporar Foundry][foundry-toolkit] | Agentes de IA | Prepara un modelo, implementa un agente y conéctalo al sitio en tres módulos con VS Code y Foundry Toolkit |

## Prerrequisitos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Acceso a GitHub Codespaces

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye el agente, MCP, la revisión de código y las funciones de Copilot CLI que utiliza este taller, para que puedas completar todos los recursos.

[callout-student-plan-education]: https://github.com/education/students

## Primeros pasos

**[Comenzar con el ejercicio 0: Prerrequisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
