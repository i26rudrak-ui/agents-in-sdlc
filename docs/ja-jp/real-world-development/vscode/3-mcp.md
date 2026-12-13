---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を作成しました。プルリクエストを開く前に、ブラウザーで動作を確認します。自分でアプリを操作する代わりに、**Playwright MCP server** を接続して、Copilot に実際のブラウザーを操作させます。その後、ブランチを公開して PR を作成します。

この演習では、次の内容を学びます。

- Model Context Protocol (MCP) と、MCP server が Copilot にツールを追加する方法を学ぶ。
- Playwright MCP server をワークスペースに追加する。
- Copilot にブラウザーでフィルター機能を手動テストさせる。
- ブランチを公開して、フィルター機能のプルリクエストを作成する。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外部にアクセスできるとさらに便利になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスと通信するための標準的な仕組みです。

![エージェントモードの内部と、コンテキスト、LLM、MCP server や VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部ツールやサービスと通信できます。リソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わって操作を実行したりできます。

MCP server は、AI エージェントと外部ツールやサービスの橋渡しをして、通信を管理します。既存の API や NPM パッケージなどのローカルツールと接続できます。各 MCP server は、エージェントが利用できるツールやリソースを提供します。

よく使われる MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスし、リポジトリの作成や更新、Issue やプルリクエストの管理を行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化を提供し、Web ページへの移動、フォームの入力、ボタンの選択などを行えます。

さまざまなツールやリソースを提供する MCP server がほかにもあります。GitHub は、見つけやすさとエコシステムへの貢献を促すために [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> MCP server も、プロジェクトのほかの依存関係と同様に扱ってください。利用前にソースコードを確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP server のみを使い、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースから利用できる MCP server を設定します。

1. codespace で `.vscode/mcp.json` を開きます。
2. `github` server がすでに設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクトテンプレートに含まれているため、前の演習で Copilot が Issue のバックログを読み取れました。[リモート GitHub MCP server][remote-github-mcp-server]を使用するため、ローカルへのインストールは不要です。VS Code は HTTP で接続し、Copilot がツールを初めて使う際に GitHub への認証を求めます。

## Playwright MCP server を追加する

2つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が制御できるブラウザーを提供します。これを使って機能をテストします。

1. `.vscode/mcp.json` で `github` の隣に `playwright` エントリを追加し、ファイルを次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` server と異なり、`playwright` は**ローカル** server です。VS Code はマシン上で `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーを画面表示なしで実行するオプションです。デスクトップ環境がない codespace では必須です。

> [!NOTE]
> Tailspin Toys はエンドツーエンドテストに Playwright をすでに使っているため、通常はブラウザーもインストール済みです。Copilot からブラウザーが見つからないと報告された場合は、`npx playwright install chromium` を実行して再試行するよう依頼します。

## server を起動して信頼する

VS Code は MCP server を**必要に応じて**起動します。Copilot が server のツールを初めて使うときに VS Code が起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に **Start** が表示されます。これを選ぶと server が起動し、設定が正しいことを確認できます。
2. VS Code から server を信頼するか尋ねられたら、設定を確認して信頼を選択し、server を起動します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot がツールを必要としたときに VS Code が起動し、信頼の確認を求めます。

## フィルター機能をテストする

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作して確認する代わりに、エージェントがページを開き、移動してフィルターを適用し、結果を確認して報告します。会話を離れずに機能の動作を確認できます。

Playwright MCP server はスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使用します。ボタン、リンク、リスト項目などの構造化されたラベル付き要素を、支援技術と同様に扱います。そのため、機能確認と簡単なアクセシビリティ確認を同時に行えます。

server を接続してアプリを起動した状態で、作成したフィルター機能を確認するよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server からブラウザーを起動して各手順を確認し、結果を報告します。Issue の受け入れ条件に照らして報告を読みます。問題がある場合は、フォローアップで質問するか、プルリクエストを作成する前にコードの修正を依頼します。

> [!NOTE]
> このテストには `http://localhost:4321` で起動しているアプリが必要です。開発サーバーを停止している場合は、プロンプトを送る前に再起動します。Copilot が Playwright MCP server を初めて使う際にブラウザーのダウンロードが必要になる場合があります。ブラウザーが見つからない場合は `npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能の動作を確認できたら、チームでレビューするためにプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. codespace の **Source Control** パネルに移動し、Copilot の変更を確認します。
2. **+** アイコンを選んで変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![変更内容を表示する Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選び、ブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub コマンドラインインターフェイス (CLI) などで PR を作成できます。ここでは GitHub Copilot に依頼します。関連する Issue を探し、PR と関連付けてもらいます。

1. Copilot Chat パネルに移動し、**New Chat** を選んで新しいセッションを開始します。
2. エージェント選択で **Agent** を選び、Copilot が GitHub ツールを使用できることを確認します。
3. 次のように PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報取得や操作を許可するために **Continue** を選びます。GitHub ツールを初めて使う際は GitHub への認証を求められることがあります。画面の指示に従ってください。
5. Copilot が Issue を検索し、該当する Issue を見つけて PR を作成する様子を確認します。
6. Copilot が作成したリンクを選んで PR を確認します。ただし、まだマージしないでください。

## まとめと次のステップ

この演習では、次の作業を行いました。

- Model Context Protocol (MCP) と、MCP server が Copilot にツールを追加する方法を学んだ。
- Playwright MCP server をワークスペースに追加した。
- ブラウザーでフィルター機能を手動テストした。
- ブランチを公開して、フィルター機能のプルリクエストを作成した。

MCP server で機能をテストしましたが、Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティレビューなど、対象を絞ったタスクを効率化する[カスタムエージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
