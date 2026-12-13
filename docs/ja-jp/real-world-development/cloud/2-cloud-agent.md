---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能などがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などのタスクを自律的に実行します。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者がより大きな課題に集中できるようになります。

Copilot cloud agent で次の内容を学びます。

- コード生成環境のカスタマイズ。
- 操作を安全に行う方法。
- 範囲を明確にした Issue の重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys では技術的負債を解消しようとしています。サイトの最初のバージョンを作った開発者は、ドキュメントを十分に作成していませんでした。まず、アプリケーションのすべてのエクスポート関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに同じカテゴリの別タイトルを関連ゲームとして表示し、UX の受け入れテストに使える状態にします。これは現在の作業を妨げていますが、優先度の高い Issue がほかにあります。

こうしたタスクは優先度が下がりやすく、Copilot cloud agent に任せるのに適しています。開発者が別の作業を進める間、cloud agent が非同期で作業し、後から結果をレビューできます。

## GitHub Copilot cloud agent とは

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行します。[GitHub Issue を Copilot に割り当てる][assign-issue]方法などがあります。割り当てると Copilot は進行状況を追跡するドラフトプルリクエストを作成し、環境をセットアップしてタスクに取り組みます。作業中や完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot によって考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく調べると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして、段階的に作業し、試し、学び、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示と Copilot のガイド方法を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、この機会に確認します。Copilot cloud agent に作業を割り当てる前に、リポジトリに用意された指示ファイルを読み取り専用で確認してください。

リポジトリの GitHub Web UI、または起動済みの codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript 規約と TSDoc ドキュメントコメントに関する内容を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` フロントマターで `**/*.test.ts` ファイルに指示が適用されることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てると、プルリクエストに TSDoc コメント、TypeScript 規約、コメントヘッダーが反映されます。これらの指示ファイルに基づく内容は、後の演習で PR をレビューするときに確認します。

## Copilot cloud agent の開発環境をセットアップする

コードを作成する際は、通常、必要な環境やセットアップスクリプトを実行します。Copilot にタスクを割り当てる場合も同じで、cloud agent はソフトウェアエンジニアのように作業します。

Cloud agent は GitHub Actions を使って環境を構築します。`.github/workflows/copilot-setup-steps.yml` に[専用のセットアップワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係をインストールできます。このラボでは、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用ブラウザー、単一 Astro アプリ用にマイグレーションおよびシード済みの SQLite データベースを利用できるよう、事前に設定されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順の実行に必要な最小限の権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # 依存関係のインストールなど、セットアップの一環としてリポジトリを複製する場合は `contents: read` 権限が必要です。セットアップ手順で複製しない場合は、手順の完了後に Copilot が自動的に複製します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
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

      # ビルドとテストでデータを利用できるよう、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じ形式ですが、次の点に注意してください。

- `copilot-setup-steps` というジョブが1つあります。このジョブは Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot に実行を依頼する前にテストするのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトでは情報が古かったり、そもそも存在しなかったりします。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成が得意なため、cloud agent に依頼するのに適しています。バックグラウンドでドキュメントを作成してもらい、後の演習で結果を確認します。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルのプルリクエスト (PR) を開きます。一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が TODO リストを作成したことを確認します。

> [!NOTE]
> Copilot が TODO リストを PR に追加するまで数分かかる場合があります。Copilot は環境を構築し、前述のワークフローを実行してから、プロジェクトを分析して作業方法を検討します。

13. TODO リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されない場合は、ブラウザーを更新してください。

16. ライブセッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を検討し、コードを作成します。

この作業には数分かかります。Copilot cloud agent の主な利点は、非同期にタスクを実行して、ほかの作業に集中できることです。別のタスクも Copilot cloud agent に割り当て、その間にアプリの機能を追加しましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の一つは、作業を分けられることです。デザインチーム向けの関連ゲームの表示に時間がかからないとしても、その時間をほかの作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことを確認できます。

![目の絵文字で Issue の作業中であることを示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目のタスクにも取り組んでいます。cloud agent はソフトウェアエンジニアと同じように作業するため、常時監視する必要はありません。完了したら結果をレビューします。次はカスタムエージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]を確認しました。Issue を Copilot に割り当てると、非同期で作業できます。技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などに利用できます。

次の内容を学びました。

- コード生成環境のカスタマイズ。
- 操作を安全に行う方法。
- 範囲を明確にした Issue の重要性。
- Issue を Copilot に割り当てる方法。

cloud agent がバックグラウンドで作業する間、カスタムエージェントの作成と使用を確認します。[Copilot cloud agent は MCP サーバー][cloud-agent-mcp]とカスタム指示も利用できます。前のモジュールでカスタム指示について学びました。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
