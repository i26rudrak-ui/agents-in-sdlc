---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario y añadir funcionalidades: documentar el código, crear una funcionalidad de juegos relacionados y añadir opciones de accesibilidad de alto contraste y modo claro. Ahora revisarás los cambios y, si hace falta, pedirás a Copilot que los mejore.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al añadir IA generativa. Siempre hay que revisar el código y seguir el proceso habitual. Revisarás las propuestas de documentación, juegos relacionados y accesibilidad antes de activar la revisión del resto del equipo.

## Seguridad y agente de GitHub Copilot en la nube

El agente realiza tareas de forma asíncrona y sin supervisión directa. Para mantener la seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que usa para su trabajo.
- El agente se ejecuta en GitHub Actions, en un entorno temporal e independiente.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR), que añade documentación al código.

> [!NOTE]
> Es posible que la PR muestre un aviso de que un firewall ha bloqueado a GitHub Copilot. Es el comportamiento esperado, ya que el acceso a recursos externos, incluidos los servidores MCP, está limitado de forma predeterminada. Puedes [personalizar o desactivar el firewall][agent-firewall].

1. Abre el repositorio en github.com y selecciona **Pull Requests**.
2. Abre la solicitud titulada, por ejemplo, **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la solicitud tendrá la marca **[WIP]**. Espera a que termine; puede tardar unos minutos.

3. Abre la solicitud titulada, por ejemplo, **Add missing documentation**. Cuando esté lista, selecciona **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

4. Explora el código actualizado y busca comentarios TSDoc, convenciones de TypeScript y encabezados de comentarios, que proceden de los archivos de instrucciones que revisaste al principio del ejercicio 2.
5. Vuelve a **Conversation** y desplázate hacia abajo. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

6. Espera a que los flujos de trabajo aparezcan en la sección de comprobaciones de la PR. Confirma que las comprobaciones del proyecto terminan correctamente para la aplicación Astro.

## Pide cambios a GitHub Copilot

Puedes mencionar a Copilot en comentarios de la PR o en comentarios en línea del código. Copilot verá el comentario e iniciará otra sesión para resolverlo. Como los resultados no son deterministas, no hay una única instrucción prescrita. Puedes pedir, por ejemplo:

- Añadir encabezados con una breve descripción al inicio de cada archivo de código.
- Añadir comentarios TSDoc a archivos TypeScript y Astro.
- Crear un README que describa la estructura de la aplicación Astro.

1. Añade un comentario a la PR y menciona a **@copilot** para pedir un cambio de documentación.
2. Selecciona **View Session** para observar la sesión nueva de Copilot.
3. Cuando termine, vuelve a la PR y revisa los nuevos cambios en **Files changed**.

Puedes seguir iterando hasta que estés conforme. Después, marca la PR como lista para revisión y combínala.

![Convertir una PR en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

Revisa la PR de Copilot para mostrar juegos relacionados en la página de detalles.

1. Abre la pestaña **Pull Requests** del repositorio.
2. Selecciona la PR titulada, por ejemplo, **Show related games on the game details page**.
3. Selecciona **Files changed** y revisa el código generado.
4. Vuelve a **Conversation** y desplázate hacia abajo. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.
5. Espera a que los flujos de trabajo aparezcan en las comprobaciones de la PR y confirma que todas las comprobaciones del proyecto terminan correctamente.
6. **Opcional:** cambia a la rama de Copilot en tu Codespace para probar la funcionalidad (sustituye `<branch-name>` por la rama creada, por ejemplo `copilot/fix-8`):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

La funcionalidad de juegos relacionados ya está implementada. Puedes pedir cambios adicionales en la PR, como ajustar el número de juegos relacionados o añadir encabezados y comentarios TSDoc. Añade un comentario en **Conversation**; Copilot lo verá e iniciará otra sesión.

## Revisa las funcionalidades de accesibilidad

Revisa la PR del agente personalizado de accesibilidad. Debe incluir tanto el modo de alto contraste del ejercicio 3 como el modo claro que solicitaste en el ejercicio 4.

1. Abre **Pull Requests** y selecciona la PR cuyo título se parece a **Add high contrast mode to website**.
2. Si todavía aparece **[WIP]**, espera a que Copilot termine.
3. Revisa **Files changed**, especialmente:
   - Los controles para cambiar de modo.
   - El uso del almacenamiento local para recordar las preferencias.
   - Los cambios de CSS para los modos de alto contraste y claro.
   - Los atributos de accesibilidad, la navegación con teclado y las áreas relacionadas.
4. Vuelve a **Conversation** y desplázate hacia abajo. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.
5. Espera a que los flujos de trabajo aparezcan en las comprobaciones de la PR y confirma que todas las comprobaciones del proyecto terminan correctamente.
6. **Opcional:** cambia a la rama de Copilot en tu Codespace y prueba manualmente las funciones de accesibilidad. Inicia la aplicación y prueba los controles de alto contraste y modo claro en el navegador; confirma que funcionan y que las preferencias se conservan al recargar la página.

Si encuentras problemas de accesibilidad, menciona a **@copilot** en un comentario y solicita cambios.

## Ejercicio opcional: sigue delegando

El agente en la nube resulta útil para elementos reales del backlog que puedes delegar mientras te ocupas de otras tareas. Crea nuevas incidencias y asígnalas a Copilot. Por ejemplo:

- Crear un formulario de interés para patrocinadores en la página de detalles del juego.
- Implementar paginación en la página de juegos.
- Añadir validación de entradas y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- has inspeccionado las instrucciones personalizadas del repositorio y observado su efecto.
- has asignado incidencias al agente y observado cómo configura el entorno y trabaja de forma asíncrona.
- has creado y usado un agente personalizado para accesibilidad, con modos de alto contraste y claro.
- has usado la página de agentes de Copilot para supervisar y guiar la sesión.
- has revisado e iterado sobre las PR de Copilot, mencionando a `@copilot` y aprobando flujos de trabajo.

## Repaso y siguientes pasos

Has completado el recorrido del agente en la nube. Para seguir explorando, puedes probar los otros recorridos:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: publica dos cambios revisados desde el terminal con Plan y Autopilot, habilidades de agente, un agente QA, Playwright MCP, Agent Merge y delegación opcional mediante `/delegate`.

En tu propio repositorio, también puedes:

- asignar al agente una incidencia de refactorización o cobertura de pruebas.
- crear un agente personalizado para otro ámbito.
- configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el entorno del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente de Copilot en la nube][agent-firewall]

---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
