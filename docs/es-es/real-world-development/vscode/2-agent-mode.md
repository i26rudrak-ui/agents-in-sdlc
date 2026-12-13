---
title: "Ejercicio 2 - Añadir funcionalidades con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso un cambio sencillo suele requerir editar varios archivos y ejecutar pruebas. El trabajo incluye localizar los archivos necesarios, hacer cambios, probarlos, depurar fallos y volver a modificar lo que falte. El modo agente de Copilot puede explorar la estructura del proyecto, coordinar cambios entre archivos, ejecutar tareas como pruebas y corregir los errores que encuentre. En este ejercicio lo usarás para añadir una funcionalidad.

> [!NOTE]
> Aunque los nombres se parecen, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente trabaja en el IDE con ciclos rápidos de comentarios; el agente en la nube trabaja de forma asíncrona con incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás:

- cómo el modo agente explora el proyecto, localiza archivos y coordina cambios.
- cómo implementar funcionalidades en la interfaz y la capa de datos.
- cómo revisar los cambios y las pruebas antes de combinarlos.

## Escenario

A medida que crece la lista de juegos, quieres permitir el filtrado por categoría y editorial. En el ejercicio anterior ya creaste una función auxiliar de editoriales; ahora completarás con el modo agente de Copilot el resto de la capa de datos, la interfaz y las pruebas.

## Ejecuta el sitio web de Tailspin Toys

Antes de hacer cambios, explora el sitio para entender su funcionalidad. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con una temática para desarrolladores. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API independiente ni un framework de interfaz en el cliente. Las funciones auxiliares reutilizables de acceso a datos están en `src/lib/`, y la interactividad se implementa con scripts `<script>` de Astro acotados que usan API estándar del DOM.

### Inicia el sitio

El proyecto incluye la tarea `npm run dev`, que inicia el servidor de desarrollo de Astro.

1. Vuelve a tu Codespace; al terminar el ejercicio anterior deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, aparecerá una URL parecida a `http://localhost:4321`.

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir `http://localhost:4321` en un navegador, ciérralo seleccionando **x**.

5. Abre el sitio manteniendo pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor Astro en el terminal.

> [!NOTE]
> En Codespaces, al seleccionar el enlace localhost se redirige a `https://<your-codespace-name>-4321.app.github.dev/`, un túnel privado al servidor del Codespace.

### Explora el sitio

- **Página de inicio**: muestra juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles**: al seleccionar un juego, muestra más información, como título, descripción, editorial y categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Abre el panel Copilot Chat en tu Codespace y selecciona **New Chat** para iniciar una conversación nueva. La selección de modo y modelo varía según el ejercicio.

La aplicación funciona, pero quieres añadir capacidades. Pide a Copilot que muestre las incidencias del backlog.

1. Selecciona **Agent** en el selector de agentes de Chat. El agente puede planificar e implementar cambios en varios archivos, ejecutar comandos e invocar herramientas.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> La selección del modelo solo refleja el que se usó al crear este taller; no indica una preferencia de sus autores. Los modelos de lenguaje son probabilísticos y las sugerencias pueden variar.

> [!NOTE]
> Debido al carácter probabilístico de los modelos, Copilot puede utilizar otro comando MCP y aun así completar la tarea.

3. Envía este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que Copilot enumere las incidencias.
5. Revisa la lista y la priorización.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones de interfaz (`.github/instructions/ui.instructions.md`), que proporciona contexto sobre cómo añadir funcionalidades al sitio.

1. Abre `.github/instructions/ui.instructions.md` en tu Codespace.
2. Revisa la arquitectura, los principios de diseño de componentes, las pruebas y la accesibilidad, así como los enlaces a instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos de instrucciones y a ejemplos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones.

## Implementa el filtrado

El filtrado requiere al menos tres cambios:

- Añadir o mejorar la lógica de filtrado en la capa de datos (`src/lib/`).
- Añadir o actualizar pruebas del comportamiento.
- Actualizar la página de lista de juegos para incluir la interfaz de filtrado.

Las pruebas deben superarse antes de combinar el cambio.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Ejemplo de selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** está seleccionado.
4. Confirma que el modelo **Claude Sonnet 4.5** sigue seleccionado.
5. Envía este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza la capa de datos, la interfaz y las pruebas, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede tardar varios minutos. Mientras trabaja, pueden aparecer **Keep** y **Undo** en el editor. No tienes que seleccionarlos mientras el agente sigue trabajando.

7. Cuando Copilot te lo pida, selecciona **Continue** para ejecutar las pruebas.

   ![Cuadro de diálogo de Copilot Chat que pide permiso para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede que haya pausas o que fallen algunas pruebas durante el proceso. Copilot alternará entre generar código y ejecutar pruebas hasta completar la tarea sin detectar errores.
9. Inspecciona el código generado.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio y explora la nueva funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y siguientes pasos

Has usado el modo agente de GitHub Copilot para añadir funcionalidades al sitio Tailspin Toys. Has aprendido:

- cómo implementar funcionalidades en la interfaz y la capa de datos.
- cómo el modo agente explora el proyecto, localiza archivos y coordina cambios.
- cómo revisar los cambios y las pruebas antes de combinar el código.

A continuación, probarás la funcionalidad con el [servidor Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio de exploración adicional: implementar paginación

Cuando crezca la lista de juegos, será necesario paginarla. Pide a Copilot que añada paginación y:

- sigue las prácticas recomendadas y usa los archivos de instrucciones existentes.
- decide si los usuarios podrán elegir el tamaño de página o si será fijo.
- proporciona en el prompt las directrices necesarias.
- itera con Copilot, pidiendo cambios y aportando contexto.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
