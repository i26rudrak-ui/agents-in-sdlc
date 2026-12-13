---
slug: es-es/real-world-development/cli
title: "GitHub Copilot CLI"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** incorpora GitHub Copilot a tu terminal como asistente de programación con agentes. Explora bases de código, genera código, ejecuta comandos y se conecta a herramientas externas, todo desde la línea de comandos, para que puedas mantener el flujo sin cambiar a un editor gráfico.

A lo largo de estos ejercicios instalarás y autenticarás Copilot CLI, añadirás valoraciones por estrellas y, después, partirás de una incidencia para planificar e implementar el filtrado. Guiarás a Copilot mediante instrucciones personalizadas, personalizarás la habilidad `quality-checks`, conectarás Playwright MCP, crearás un agente de QA y revisarás la PR con Agent Merge. Por último, explorarás comandos de barra para gestionar el contexto, los modelos y el uso compartido, y repasarás lo que has creado. También puedes seguir una [serie opcional de tres módulos con GitHub Copilot CLI y Foundry][foundry] para preparar un modelo, crear y desplegar un agente hospedado e integrarlo en el sitio.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Crea tu repositorio y tu codespace |
| [1. Instalación de Copilot CLI][ex1] | Instalación | Instala y autentica Copilot CLI |
| [2. Añadir valoraciones por estrellas][ex2] | Primer cambio | Añade valoraciones a las tarjetas de juegos y combina tu primera PR |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica e implementa el filtrado desde una incidencia |
| [4. Instrucciones personalizadas][ex4] | Contexto | Actualiza instrucciones y aplícalas a la funcionalidad |
| [5. Habilidades de agente][ex5] | Comprobaciones repetibles | Personaliza y ejecuta la habilidad `quality-checks` |
| [6. Validar con Playwright MCP][ex6] | Herramientas externas | Prueba el filtrado en un navegador |
| [7. Crear un agente QA][ex7] | QA | Combina requisitos, habilidades y herramientas de navegador |
| [8. Crear y combinar la PR][ex8] | Revisión | Revisa el cambio y utiliza Agent Merge |
| [9. Comandos de barra][ex9] | Funciones de CLI | Explora el contexto, los modelos, el uso compartido y la delegación opcional |
| [10. Repaso y siguientes pasos][ex10] | Resumen | Repasa el flujo, las personalizaciones y los recursos |
| [Opcional: incorpora Foundry][foundry] | Agentes hospedados | Prepara un modelo, crea y despliega el concierge y conéctalo al sitio web en tres módulos |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo de **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Conocimientos básicos de operaciones de terminal/línea de comandos
- [ ] Git instalado y configurado

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye las funciones de agente, MCP, revisión de código y Copilot CLI que utiliza este taller, así que puedes completar con él todos los recorridos.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, asegúrate de que tu administrador haya habilitado Copilot CLI.

## Primeros pasos

**[Empieza con el ejercicio 0: Requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[foundry]: 8-foundry-agent/
[ex10]: 10-review/
