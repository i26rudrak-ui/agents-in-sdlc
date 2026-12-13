---
title: "Exercício 2 - Adicionar funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo uma atualização simples de um aplicativo pode exigir mudanças em vários arquivos e a execução de testes. Normalmente, uma pessoa desenvolvedora localiza os arquivos necessários, faz as alterações, executa os testes, depura os problemas e continua iterando. O modo de agente do Copilot Chat pode ajudar a coordenar esse trabalho.

O modo de agente funciona de forma autônoma no IDE: explora a estrutura do projeto, faz as alterações necessárias, executa tarefas como testes e corrige erros encontrados. Vamos usá-lo para adicionar uma funcionalidade ao site.

> [!NOTE]
> Embora os nomes sejam parecidos, o modo de agente e o agente de nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona, como parte da equipe, interagindo por meio de issues e pull requests.

Neste exercício, você vai aprender a:

- usar o modo de agente do Copilot para explorar o projeto, identificar arquivos relevantes e coordenar mudanças.
- implementar recursos na interface e na camada de dados.
- revisar mudanças e testes gerados pelo Copilot antes de mesclá-los à base de código.

## Cenário

À medida que a lista de jogos cresce, as pessoas precisam filtrar por categoria e editora. No exercício anterior, você adicionou um auxiliar de editoras. Agora, concluirá o trabalho restante na camada de dados, na interface e nos testes usando o modo de agente.

## Execute o site Tailspin Toys

Antes de fazer alterações, explore o site para entender como funciona.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática de desenvolvimento. As pessoas podem listar jogos e ver seus detalhes. O site é um único aplicativo Astro, que gera HTML estático durante a compilação. As páginas consultam diretamente um banco de dados SQLite local no frontmatter, usando o ORM Drizzle. Não há uma API de backend separada nem um framework de interface no cliente. Os auxiliares reutilizáveis de acesso a dados ficam em `src/lib/`; a interatividade usa um pequeno `<script>` do Astro com APIs padrão do DOM.

### Inicie o site

Uma tarefa `npm run dev` inicia o servidor de desenvolvimento Astro. Para executá-la no GitHub Codespace:

1. Retorne ao Codespace. Após o exercício anterior, você deve estar na branch `main`.
2. Abra um terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, você verá uma mensagem semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se aparecer uma caixa de diálogo perguntando se você quer abrir `http://localhost:4321` em uma janela do navegador, feche-a selecionando o **x**.

5. No terminal, mantenha pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecione o endereço `http://localhost:4321`.

> [!NOTE]
> Em um Codespace, selecionar o link `localhost` no terminal redireciona para `https://<your-codespace-name>-4321.app.github.dev/`. Esse é um túnel privado para o servidor em execução no Codespace.

### Explore o site

Quando o site estiver em execução, explore os recursos principais:

- **Página inicial**: lista jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: ao selecionar um jogo, você verá título, descrição, editora, categoria e outras informações.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de continuar, abra o painel Copilot Chat no Codespace e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício; cada etapa indica o que selecionar.

O site já funciona, mas queremos adicionar recursos. Peça ao GitHub Copilot para mostrar o backlog de issues criado automaticamente ao configurar o projeto a partir do modelo.

1. Na lista de agentes da visualização Chat, selecione **Agent**.

   ![Seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Os autores deste workshop não recomendam um modelo em particular. As instruções mencionam Claude Sonnet 4.5 porque ele foi usado durante a criação do workshop e ajuda a manter resultados relativamente consistentes. Como os LLMs são probabilísticos, suas sugestões podem ser diferentes; isso é normal.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot talvez use um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Envie este prompt:

   ```plaintext
   Mostre o backlog de itens do meu repositório do GitHub. Ajude-me a priorizá-los com base no que será mais útil para as pessoas usuárias.
   ```

4. Selecione **Continue** para permitir que o comando liste as issues.
5. Revise a lista criada pelo Copilot e a ordem de prioridade sugerida.

## Revise os arquivos de instruções

Antes de pedir ao agente para gerar código, revise o arquivo de instruções que fornecerá contexto. O arquivo [da interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) explica como adicionar funcionalidades ao site.

1. No Codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações gerais, incluindo:
   - a visão geral da arquitetura.
   - princípios de design de componentes, testabilidade e acessibilidade.
   - links para instruções de tipos de arquivo, como Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem fazer referência a outros arquivos de instruções e a arquivos do projeto. Os caminhos são relativos ao arquivo de instruções. Isso permite reutilizar orientações, dividir conjuntos complexos e fornecer exemplos e modelos.

## Implemente a filtragem

Para concluir a filtragem, o aplicativo precisa de pelo menos três alterações:

- adicionar ou aprimorar a lógica restante de filtragem na camada de dados (`src/lib/`).
- adicionar ou atualizar testes do comportamento de filtragem.
- atualizar a página de listagem de jogos para incluir controles de filtragem.

Os testes também precisam passar antes da mesclagem. O modo de agente pode executar essas tarefas.

1. Continue na conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** para adicionar o arquivo de instruções.

   ![Exemplo de seleção do arquivo de instruções da interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** continua selecionado.

   ![Seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirme que **Claude Sonnet 4.5** continua selecionado.
5. Peça ao Copilot para implementar o recurso com base na issue relacionada do backlog:

   ```plaintext
   Atualize o site para incluir filtros por editora e categoria de acordo com os requisitos da issue relacionada no backlog do GitHub. Um auxiliar de editoras já existe por causa do exercício anterior; preserve e refine esse trabalho conforme necessário para concluir as alterações restantes na camada de dados, na interface e nos testes. Confirme que todos os testes passam antes de concluir. O servidor já está em execução, então não é necessário iniciá-lo.
   ```

6. Observe o Copilot explorar o projeto, localizar arquivos da camada de dados, interface e testes, fazer alterações e executar os testes.

   ![Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot explorará o projeto, alterará arquivos e executará testes. Isso pode levar alguns minutos. Os controles **Keep** e **Undo** podem aparecer no editor durante o processo; aguarde até que o Copilot termine antes de aceitar ou rejeitar as alterações.

7. Quando solicitado, selecione **Continue** para executar os testes.

   ![Diálogo do Copilot Chat pedindo confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas e falhas temporárias nos testes. O Copilot itera entre a geração de código e os testes até concluir a tarefa sem detectar erros.

   ![Sessão concluída do modo de agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Examine o código gerado para detectar possíveis problemas.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por outras ferramentas de IA.

10. Volte ao navegador em que o site está em execução e explore o recurso.
11. Depois de confirmar que funciona e revisar o código, selecione **Keep** na janela Copilot Chat.

## Resumo e próximos passos

Você usou o modo de agente do GitHub Copilot para adicionar recursos ao site Tailspin Toys. Você aprendeu a:

- implementar funcionalidades na interface e na camada de dados.
- explorar o projeto, identificar arquivos relevantes e coordenar mudanças.
- revisar as alterações e os testes gerados antes da mesclagem.

Agora, vamos [testar o recurso com o servidor MCP do Playwright][next-lesson] e abrir um pull request.

### Exercício bônus de exploração — implementar paginação

À medida que a lista de jogos cresce, será necessário adicionar paginação. Use o que aprendeu neste exercício para pedir ao Copilot que implemente a paginação. Considere:

- seguir as práticas existentes e usar os arquivos de instruções disponíveis.
- decidir se a pessoa usuária poderá escolher o tamanho da página ou se ele será fixo.
- fornecer ao Copilot contexto suficiente para implementar o comportamento desejado.
- iterar e pedir alterações conforme necessário. Esse é o fluxo normal ao trabalhar com o Copilot.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: o que fazem e quando usar cada um][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
