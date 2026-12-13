---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información adicional, asegúrate de que tenga acceso a ella. Los [archivos de instrucciones][instruction-files] proporcionan directrices sobre la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de código y los estándares de documentación mediante instrucciones del repositorio y archivos específicos de rutas.
- generarás la primera parte de la capa de datos para el filtrado (una función auxiliar de editoriales) con las instrucciones actuales.
- añadirás un estándar general a `.github/copilot-instructions.md`.
- repetirás el prompt y observarás cómo el código generado incorpora el nuevo estándar.
- confirmarás los cambios en `main` para que Copilot pueda usar las directrices actualizadas en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede no seguir todos los estándares: Copilot no es determinista. El objetivo es observar la tendencia después de actualizar las instrucciones, no obtener siempre el mismo resultado exacto.

## Archivos de instrucciones

### Escenario

Tailspin Toys aplica estas directrices:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener un aspecto moderno.
- El código debe incluir documentación en forma de comentarios TSDoc.
- Al inicio de cada archivo debe haber un bloque de comentarios que describa su propósito.

Usarás archivos de instrucciones para proporcionar a Copilot el contexto necesario para respetar estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas proporcionan contexto y preferencias para que Copilot entienda el estilo y los requisitos de código. Pueden especificar convenciones, bibliotecas y comentarios. Hay dos tipos:

- `.github/copilot-instructions.md`: un único archivo que se envía a Copilot en todas las solicitudes del repositorio y contiene directrices generales del proyecto.
- `.github/instructions/*.instructions.md`: archivos para tipos de archivo o tareas concretos, como TypeScript, Astro, componentes de interfaz o pruebas.

> [!NOTE]
> En el IDE, los archivos de instrucciones se usan para generar código en Copilot Chat, pero no para completar código ni sugerir ediciones siguientes.
>
> Copilot Chat, Copilot CLI y el agente de Copilot en la nube usan tanto las instrucciones del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Copilot también admite otros formatos de instrucciones, como AGENTS.md y CLAUDE.md.

### Prácticas recomendadas para gestionar archivos de instrucciones

- Mantén `copilot-instructions.md` centrado en la información general del proyecto y los estándares de código.
- Usa `*.instructions.md` para tipos de archivo o tareas concretos.
- Escribe en lenguaje natural, con directrices claras y ejemplos de código correctos e incorrectos.

No hay una única forma correcta de crear instrucciones; la experimentación te ayudará a encontrar la más adecuada.

> [!TIP]
> El proyecto incluye instrucciones para [actualizaciones de la interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede generar instrucciones: por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. Para encontrar plantillas, explora [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas del proyecto

Revisa los archivos de instrucciones que incluye el repositorio, desde el editor o la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md` y revisa secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**, incluida la guía **GitHub Actions Workflows** dentro de **Code standards**.
2. Explora `.github/instructions`, donde hay instrucciones para Astro, la capa de datos Drizzle, pruebas y otros elementos.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa `applyTo`, que determina los archivos coincidentes, por ejemplo `**/*.test.ts`.
4. Revisa las instrucciones específicas de las pruebas unitarias.
5. Abre `.github/instructions/drizzle.instructions.md` y examina los enlaces a otros archivos y ejemplos. Las rutas son relativas a ese archivo.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de código, pero todavía no exige documentación dentro del código. Añadirás directrices para los comentarios TSDoc y los encabezados de archivo.

## Crea una rama para los cambios

1. Vuelve a tu Codespace.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama y cámbiate a ella:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Abre el panel Copilot Chat en tu Codespace y selecciona **New Chat** para iniciar una conversación nueva. La selección de modo y modelo varía según el ejercicio.

Primero enviarás un prompt con las instrucciones actuales. Después las actualizarás y repetirás el mismo prompt para comparar el resultado.

1. Cierra las pestañas del editor que no necesites.
2. Abre `src/lib/publishers.ts` para indicar a Copilot dónde debe ubicarse la función auxiliar.
3. Selecciona **Agent** en el selector de agentes.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará los cambios, normalmente en el archivo auxiliar y sus pruebas.
6. Observa que la función auxiliar propuesta usa tipos, recibe el cliente `db` como primer argumento y devuelve una matriz tipada de editoriales, según las convenciones de `.github/instructions/drizzle.instructions.md`.
7. Observa que la propuesta no incluye comentarios TSDoc ni un encabezado de archivo.

> [!CAUTION]
> Copilot podría añadir comentarios incluso sin la instrucción explícita. No pasa nada: el objetivo es observar la mejora de coherencia después de actualizar las instrucciones.

## Añade un estándar para todo el repositorio

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Busca la sección **Code formatting requirements**, cerca de la línea 27.
3. Añade estas líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

> [!TIP]
> Las instrucciones globales pertenecen a `.github/copilot-instructions.md`; las directrices para lenguajes, tipos de archivo o tareas concretas pertenecen a archivos `*.instructions.md`.

## Repite el prompt y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat**.
2. Abre `src/lib/publishers.ts` para dar contexto sobre el archivo.
3. Envía el mismo prompt que antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que ahora el archivo empieza con un bloque de comentarios parecido a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Comprueba que la función incluye un comentario TSDoc similar a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Has guiado a Copilot para que siga un estándar nuevo y lo aplique al código que usarás en el ejercicio siguiente.

## Confirma los cambios y sube la rama

1. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Comprueba que las instrucciones y los cambios de la función auxiliar estén presentes:

   ```bash
   git status
   ```

3. Prepara y confirma las instrucciones y los archivos que Copilot haya modificado para la función auxiliar:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra otros cambios relacionados, como pruebas, añádelos también.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Sube la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una solicitud de incorporación de cambios

Abre una solicitud de incorporación de cambios (PR) y relaciónala con la incidencia de los estándares de documentación del backlog.

> [!NOTE]
> En este ejercicio Copilot actuará por primera vez en GitHub. La plantilla del proyecto ya configura las herramientas de GitHub; VS Code puede pedirte que inicies sesión cuando Copilot las use por primera vez.

1. Abre Copilot Chat en tu Codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista de Copilot Chat y confirma que **Agent** está seleccionado.
3. Pide a Copilot que encuentre la incidencia y cree una PR desde la rama actual:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Revisa cada acción de GitHub y selecciona **Allow** cuando corresponda.
5. Cuando se cree la PR, pide a Copilot que la combine y vuelva a `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Revisa las acciones de GitHub y los comandos del terminal antes de seleccionar **Allow**.

Has creado y combinado una PR con ayuda de GitHub Copilot.

## Resumen y siguientes pasos

Has explorado cómo Copilot utiliza los archivos de instrucciones y has usado Copilot Chat en VS Code para:

- enviar un prompt de generación de código y observar el resultado con las instrucciones existentes.
- añadir un estándar general a `.github/copilot-instructions.md`.
- repetir el prompt y observar cómo el código incorpora el estándar.
- confirmar las instrucciones y la base de la función auxiliar en `main`.

A continuación, aplicarás las instrucciones en [modo agente][next-lesson] mientras Copilot añade una funcionalidad.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Instrucciones personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: recopilación de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
