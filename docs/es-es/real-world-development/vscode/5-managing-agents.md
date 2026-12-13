---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En el modo agente, GitHub Copilot trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como trabaja en tu equipo en tiempo real, Copilot Chat en VS Code muestra las llamadas a herramientas y las ediciones. Puedes revisar cada diferencia, aceptar o rechazar cambios y guiar la conversación con prompts de seguimiento.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad.
- revisarás y aceptarás las ediciones propuestas.
- guiarás la sesión activa para añadir un control de modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita añadir también un modo claro. En lugar de empezar una conversación nueva, ampliarás el trabajo de la sesión actual.

## Supervisa el progreso de Copilot

La vista Copilot Chat muestra cada paso del agente: archivos que explora, comandos que ejecuta y cambios que propone. Las ediciones aparecen en el chat con controles **Keep** y **Undo**.

1. Vuelve a Copilot Chat desde el ejercicio 4.
2. Mientras trabaja, observa las llamadas a herramientas, lecturas y ediciones de archivos y los comandos del terminal.
3. Cuando proponga una edición:
   - Selecciona **Keep** para aceptar el cambio.
   - Selecciona **Undo** para revertirlo y pedir otro intento.
4. Abre **Files changed** en la parte superior del chat para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a una herramienta requiere permiso, por ejemplo, para ejecutar un comando del terminal, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos que consideres seguros.

5. Espera a que termine el modo de alto contraste. Copilot mostrará un resumen de los cambios.

## Guía al agente para añadir el modo claro

Continúa la misma conversación para añadir un control de modo claro. El agente conserva el contexto de la sesión anterior, incluidos los componentes, los estilos y el patrón de almacenamiento local que ha utilizado.

1. Envía este prompt de seguimiento en Copilot Chat:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. Copilot revisará los cambios anteriores y propondrá los necesarios para el modo claro.
3. Revisa cada edición y selecciona **Keep** o **Undo**.
4. Si el agente toma una dirección que no quieres, deténlo con **Stop** y envía una indicación aclaratoria.

> [!TIP]
> Usa prompts de seguimiento para ajustar el trabajo, por ejemplo, pedir que simplifique el CSS, que integre el control de modo claro en el panel existente o que añada atajos de teclado.

## Revisa el conjunto de cambios

Antes de confirmar el trabajo, revisa los archivos modificados.

1. Abre **Source Control** en VS Code.
2. Revisa los archivos modificados, que pueden incluir componentes Astro, estilos y pruebas.
3. Abre varios archivos y confirma que se aplican los principios de accesibilidad, como atributos ARIA, navegación por teclado, HTML semántico y persistencia en almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde Source Control. Los publicarás en la [siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has supervisado y guiado una sesión activa del modo agente de Copilot Chat: has revisado cada edición, aceptado o rechazado cambios y enviado prompts de seguimiento para ampliar el trabajo sin perder contexto.

En esta lección:

- has supervisado el trabajo de un agente en tiempo real.
- has aceptado y rechazado ediciones de archivos.
- has guiado la sesión en curso con prompts de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios del agente local.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
