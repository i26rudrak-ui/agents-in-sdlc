---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has asignado al agente de Copilot en la nube tres tareas para mejorar la experiencia de usuario y añadir funcionalidades. Aunque trabaja de forma autónoma y asíncrona, sigue siendo importante supervisar las tareas.

Puedes gestionar las tareas desde la [página de agentes][agents-page] de GitHub.com. Este centro de control muestra las tareas de agente con solicitudes de incorporación de cambios abiertas, las operaciones realizadas y las sesiones activas que puedes guiar.

En este ejercicio:

- explorarás la página de agentes para supervisar las tareas.
- guiarás una sesión activa para solicitar una funcionalidad adicional.

## Escenario

Después de asignar el modo de alto contraste, el equipo decidió añadir también un modo claro. Como el agente ya está modificando los estilos del sitio y añadiendo controles de modo, le pedirás que incluya esta función en el mismo trabajo.

## Revisa las tareas del agente de Copilot en la nube

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa las tareas en el panel principal y en el panel izquierdo. Deberías ver las que has asignado:
   - Actualizar la documentación del código.
   - Generar API para modificar juegos.
   - Añadir un modo de alto contraste al sitio.
3. Selecciona una tarea activa y revisa las operaciones realizadas por Copilot, que pueden incluir:
   - Obtener el código del repositorio.
   - Configurar el entorno.
   - Configurar servidores MCP.
   - Realizar tareas para completar el trabajo.

> [!NOTE]
> Los pasos concretos varían según el estado de la tarea y el enfoque del agente.

4. Observa el panel de solicitud de incorporación de cambios (PR), que aparece a la derecha y permite consultar la PR y los archivos modificados.

## Guía al agente en la nube

Pide a Copilot que añada el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto dependerá del nombre que Copilot haya elegido y del estado del trabajo.

    ![Sesión de accesibilidad en el panel de agentes](../../../_images/ex6-accessibility-session.png)

2. Espera a que termine la configuración y empiece el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, escribe este prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Tarea del agente en la nube con el diálogo para guiar la sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot confirma la solicitud y la incorpora al flujo de trabajo.

## Deja que Copilot trabaje

Copilot incorporará la nueva solicitud cuando termine el paso en curso. El proceso puede tardar varios minutos; puedes aprovechar ese tiempo para repasar lo aprendido.

## Resumen y siguientes pasos

Has explorado la página de agentes de Copilot, el centro de control para supervisar y guiar las tareas del agente en la nube. Puedes realizar un seguimiento de las tareas activas y completadas, revisar el trabajo y redirigir una sesión en curso.

En este ejercicio:

- has usado el centro de control y la página de agentes para supervisar las tareas.
- has redirigido una sesión activa para pedir otra funcionalidad.

A continuación, [iterarás sobre las solicitudes de incorporación de cambios de Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
