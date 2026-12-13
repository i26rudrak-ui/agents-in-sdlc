---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

簡単な更新でも、複数のファイル変更やテスト実行が必要になることがあります。開発者は必要なファイルを探して変更し、テストを実行し、問題をデバッグし、漏れていたファイルを見つけて再度更新します。Copilot Agent Mode を使うと、IDE 内でより自律的に作業できます。

Copilot Agent Mode は、開発者と同様に既存のプロジェクト構造を調べ、必要な変更を行い、テストなどのタスクを実行し、見つかった問題を修正します。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる利用方法を想定しています。エージェントモードは IDE 内で動作し、すばやいフィードバックと対話を可能にします。Cloud agent は Issue とプルリクエストを通じてやりとりする、チームメンバーのような非同期のエージェントです。

この演習では、次の内容を学びます。

- Copilot Agent Mode でプロジェクトを調べ、関連ファイルを特定して変更を調整する。
- UI とデータレイヤーにまたがる新機能を実装する。
- マージ前に Copilot Agent Mode が生成した変更とテストをレビューする。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリや発売元で絞り込めるようにします。前の演習では publishers helper を追加しました。次は Copilot Agent Mode を使って、残りのデータレイヤー、UI、テストを実装します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは Drizzle ORM を通じてローカル SQLite データベースを直接クエリし、個別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、インタラクティブな UI は標準 DOM API を使う小さな Astro `<script>` で実装します。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。

1. codespace に戻ります。前の演習から `main` に戻っていることを確認します。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して Codespace 内で新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くか尋ねるダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択してサイトを開きます。

> [!NOTE]
> codespace のターミナルで localhost のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは Web サーバーを実行している codespace へのプライベートトンネルです。

### Web サイトを確認する

Web サイトが起動したら、次の主な機能を確認できます。

- **ホームページ**: ボードゲームの一覧、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発売元、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の手順を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なるため、該当する手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善します。まずバックログを確認しましょう。テンプレートからプロジェクトを作成すると Issue のバックログが自動的に用意されます。GitHub Copilot に内容を表示するよう依頼します。

1. Chat ビューのエージェント選択メニューで **Agent** を選びます。Agent は複数のファイルを調べて計画し、変更を行い、ターミナルコマンドやツールを実行します。

   ![Chat ビューのエージェント選択メニューを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。手順の作成時に Claude Sonnet 4.5 を使用したため、提案の一貫性を高める目的で例にしています。LLM は確率的に動作するため、手順と異なる提案が表示されることがあります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを送信して、バックログの Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して Issue 一覧を取得するコマンドを実行します。
5. 表示された Issue を確認します。

Copilot がユーザーにとって役立つと思われる順に優先度を付けたことを確認します。

## 指示ファイルを確認する

コード生成を依頼する前に、作業のコンテキストを Copilot に提供する指示ファイルを確認します。Web サイトの機能追加方法が記載された [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使用します。

1. codespace で `.github/instructions/ui.instructions.md` に移動します。
2. アーキテクチャの概要、コンポーネントの設計・テスト容易性・アクセシビリティの原則、Astro・Tailwind CSS・Drizzle の指示ファイルへのリンクを確認します。

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用し、複雑な内容を分割して、例やテンプレートを示すのに便利です。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の3種類の変更が必要です。

- データレイヤー (`src/lib/`) の残りのフィルター処理を追加または調整する。
- フィルターの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

コードベースにマージする前に、テストを実行して成功させる必要があります。Copilot Agent Mode にこれらのタスクを依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、UI 指示ファイルを追加します。

   ![UI 指示ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択メニューで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択メニューを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データレイヤーのヘルパー、UI、テストなど、関連ファイルを見つけて変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトのファイルを調査しているスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの編集、テストなど複数のタスクを行います。タスクとコードベースの複雑さによって、数分かかる場合があります。作業中にコードエディターに **Keep** と **Undo** が表示されることがあります。作業が終わると、すべての変更に対して選択できるようになるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![テストの実行を確認するダイアログを Copilot Chat ペインに表示したスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりしても問題ありません。Copilot はコード生成とテスト実行を繰り返し、エラーがないと判断するまで作業します。

   ![Copilot Agent Mode で完了した Chat セッションのスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot や他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys に機能を追加する方法を学びました。

- UI とデータレイヤーをまたぐ新機能を実装する。
- プロジェクトを調べて関連ファイルを特定し、変更を調整する。
- マージ前に生成された変更とテストをレビューする。

次は[Playwright MCP server で機能をテストし][next-lesson]、プルリクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲーム一覧が増えた場合に備え、ページネーションを実装するよう Copilot に依頼してみましょう。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従います。
- ページサイズをユーザーが選ぶか、固定にするかなど、ページネーションの動作を検討します。
- 希望どおりの実装に必要なガイダンスをプロンプトに含めます。
- 必要に応じて Copilot に変更を依頼し、コンテキストを追加して反復します。これは Copilot を使う通常のワークフローです。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
