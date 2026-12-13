---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Es probable que casi todas las organizaciones tengan deuda técnica: problemas de seguridad sin resolver, código heredado que necesita actualizaciones o funcionalidades que siguen en el backlog por falta de tiempo. El agente de GitHub Copilot en la nube puede actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una solicitud de incorporación de cambios (PR) en borrador para que la revise un desarrollador. Así puedes delegar tareas tediosas, acelerar el desarrollo y centrarte en trabajos de mayor alcance.

En este ejercicio explorarás cómo:

- personalizar el entorno de generación de código.
- garantizar que las operaciones se realicen de forma segura.
- definir incidencias con un alcance claro.
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica. Los contratistas que crearon la primera versión del sitio dejaron la documentación en mal estado: de hecho, falta por completo. Como primer paso, el equipo quiere añadir comentarios TSDoc a todas las funciones exportadas.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles de cada juego para hacer pruebas de aceptación de la experiencia. No necesitan una implementación pulida todavía. Es una tarea importante, pero ahora mismo hay otras incidencias con prioridad superior.

Ambas son buenas tareas para asignar al agente de Copilot en la nube. El agente puede trabajar en segundo plano mientras el desarrollador se ocupa de otras tareas y, después, puede revisar el resultado.

## Presentación del agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede trabajar en segundo plano de forma parecida a un desarrollador. Por ejemplo, puedes [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Cuando se le asigna una tarea, Copilot crea una PR en borrador para hacer un seguimiento, configura el entorno y empieza a trabajar. Puedes consultar la sesión mientras sigue activa o después de que termine. Cuando la solución esté lista para revisión, Copilot te mencionará en la PR.

## La importancia de definir bien las instrucciones

GitHub Copilot no hace magia: no elimina la necesidad de pensar. Incluso las tareas aparentemente sencillas pueden ser complejas, así que [define cuidadosamente el alcance de las tareas][cloud-agent-best-practices]. Trabaja con el agente como con un programador colaborador: divide el trabajo en fases, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian al añadir IA generativa.

## Instrucciones personalizadas en este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo guían a Copilot. Antes de asignar trabajo al agente, revisa los archivos de instrucciones que incluye el repositorio para poder reconocer su efecto en el resultado.

Abre estos archivos en la interfaz web de GitHub o en un Codespace:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, en especial las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: fíjate en el frontmatter `applyTo`, que aplica las instrucciones a archivos `**/*.test.ts`.

Cuando asignes al agente la incidencia `Code lacks documentation`, busca en la PR los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentario. Estas directrices proceden de los archivos de instrucciones.

## Configura el entorno de desarrollo del agente

La creación de código suele requerir configurar un entorno y ejecutar scripts de preparación. Esto también se aplica al agente de Copilot, que trabaja de forma parecida a un ingeniero de software.

El agente usa [GitHub Actions][github-actions] para configurar el entorno. Puedes personalizarlo mediante un [flujo de trabajo de configuración][setup-workflow] especial en `.github/workflows/copilot-setup-steps.yml`. Se ejecuta antes de que el agente empiece a trabajar y permite instalar las herramientas y dependencias necesarias. El repositorio ya incluye la configuración necesaria para este taller:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña Actions del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Usa los permisos mínimos necesarios para estos pasos. Copilot recibe su propio token para sus operaciones.
    permissions:
      # Si los pasos de configuración clonan el repositorio, por ejemplo, para instalar dependencias, necesitan contents: read. Si no lo clonan, Copilot lo hará automáticamente al terminar los pasos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Preparación de la aplicación con Node.js
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga datos de ejemplo en la base de datos SQLite local.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier otro flujo de trabajo de GitHub, pero hay dos detalles importantes:

- Tiene un único trabajo llamado `copilot-setup-steps`, que se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en la PR.
- El desencadenador `workflow_dispatch` permite ejecutar el flujo manualmente desde la pestaña **Actions** para comprobar que funciona.

## Añade documentación

La falta de documentación o la información desactualizada es una forma habitual de deuda técnica. Copilot puede ayudar a crear documentación; por eso, esta es una buena incidencia para el agente. Trabajará en segundo plano y revisarás el resultado en un ejercicio posterior.

1. Abre tu repositorio en github.com en una pestaña nueva.
2. Selecciona **Issues** y, después, **New issue**.
3. Selecciona **Blank issue**.
4. Escribe `Code lacks documentation` en el campo **Title**.
5. Escribe lo siguiente en **Description**:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. Selecciona **Create** para crear la incidencia.
7. A la derecha, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

  ![Asignar una incidencia a Copilot](../../../_images/shared-assign-copilot.png)

8. Selecciona **Assign** en el diálogo de asignación.

  ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

9. Abre la pestaña **Pull Requests** y selecciona la PR recién creada, con un título parecido a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento y actualiza la página.
10. Espera a que Copilot cree una lista de tareas. Puede tardar varios minutos mientras configura el entorno, analiza el proyecto y define un enfoque.
11. Revisa la lista de tareas y las que Copilot va a completar. En la cronología de la PR, observa cuándo Copilot empieza a trabajar y selecciona **View session**.

  ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que tengas que actualizar la página para ver el indicador actualizado.

12. Observa la sesión en directo. Copilot explora el código y el estado del proyecto, analiza el enfoque y crea código. Es posible que tengas que actualizar la página para ver el indicador actualizado.

La tarea puede tardar varios minutos. El agente en la nube está diseñado para trabajar de forma asíncrona; puedes aprovechar ese tiempo para asignarle otra tarea y seguir trabajando en la aplicación.

## Añade una sección de juegos relacionados a la página de detalles

Una ventaja del agente en la nube es que puedes repartir el trabajo. Asigna la sección de juegos relacionados para que el agente la implemente mientras tú te ocupas de otras tareas.

1. Vuelve al repositorio en github.com.
2. Selecciona **Issues**, después **New issue** y, a continuación, **Blank issue**.
3. Escribe `Show related games on the game details page` en **Title**.
4. En **Description**, escribe:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

    - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
    - Show a "Related games" section on the game details page that uses the helper
    - Handle the case where a game has no related games
    - There should be unit tests created for the new helper
    - Before creating the PR, ensure all tests pass
    ```

5. Selecciona **Create**, después **Assign to Copilot** y, por último, **Assign**.

  ![Asignar una incidencia a Copilot](../../../_images/shared-assign-copilot.png)

Al poco tiempo verás un emoji 👀 en el primer comentario de la incidencia para indicar que Copilot está trabajando en ella.

![Copilot usa el emoji de ojos para indicar que está trabajando en una incidencia](../../../_images/ex4-issue-eyes-emoji.png)

Copilot está trabajando en la segunda solicitud. Como trabaja de forma parecida a un ingeniero de software, no hace falta supervisarlo continuamente; revisa el resultado cuando termine. Mientras tanto, puedes crear y usar agentes personalizados.

## Resumen y siguientes pasos

Has explorado el [agente de GitHub Copilot en la nube][copilot-agents]. Puedes asignarle incidencias para que trabaje de forma asíncrona y se ocupe de deuda técnica, nuevas funcionalidades o migraciones de código.

Has explorado:

- cómo personalizar el entorno de generación de código.
- cómo garantizar que las operaciones se realicen de forma segura.
- por qué conviene definir bien el alcance de las incidencias.
- cómo asignar incidencias a Copilot.

Mientras Copilot trabaja, aprenderás a crear y usar agentes personalizados. El [agente de Copilot en la nube también admite servidores MCP][cloud-agent-mcp] e instrucciones personalizadas.

## Recursos

- [Acerca del agente de Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el entorno del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
