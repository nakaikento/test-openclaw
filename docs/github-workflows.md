# GitHub Workflows 設定ドキュメント

このドキュメントでは、`.github/workflows`ディレクトリ配下に配置されているGitHub Actions ワークフローの設定について説明します。

## 概要

このリポジトリには、Claude Code を活用した2つのワークフローが設定されています。

1. **Claude Code** (`claude.yml`) - イシューやPRのコメントで@claudeをメンションすることで起動
2. **Claude Code Review** (`claude-code-review.yml`) - プルリクエストの自動コードレビュー

---

## 1. Claude Code (`claude.yml`)

### 目的
イシューやプルリクエストのコメントで`@claude`をメンションすると、Claude AIがタスクを実行します。

### トリガー条件
以下のイベントで起動します：

- `issue_comment`: イシューコメントが作成されたとき
- `pull_request_review_comment`: PRレビューコメントが作成されたとき
- `issues`: イシューが開かれた、または割り当てられたとき
- `pull_request_review`: PRレビューが送信されたとき

実際に実行されるのは、コメントや本文に`@claude`が含まれている場合のみです。

### 必要な権限
```yaml
permissions:
  contents: read
  pull-requests: read
  issues: read
  id-token: write
  actions: read  # PRのCI結果を読み取るために必要
```

### 主な設定項目

#### シークレット
- `CLAUDE_CODE_OAUTH_TOKEN`: Claude Code APIの認証トークン（リポジトリのシークレットに設定が必要）

#### オプション設定
ワークファイル内でコメントアウトされているオプション設定があります：

```yaml
# prompt: 'Update the pull request description to include a summary of changes.'
```
カスタムプロンプトを指定することで、@claudeメンション時の動作をカスタマイズできます。

```yaml
# claude_args: '--allowed-tools Bash(gh pr:*)'
```
Claude Codeの動作や設定をカスタマイズするための引数を指定できます。

### 使用方法
1. イシューまたはPRのコメントで`@claude`をメンション
2. Claudeに依頼したい内容を記述
3. ワークフローが自動的に起動し、Claudeがタスクを実行

### 詳細ドキュメント
- [Claude Code Action 使用方法](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md)
- [CLI リファレンス](https://code.claude.com/docs/en/cli-reference)

---

## 2. Claude Code Review (`claude-code-review.yml`)

### 目的
プルリクエストが作成・更新されたときに、自動的にコードレビューを実行します。

### トリガー条件
以下のプルリクエストイベントで起動します：

- `opened`: PRが新規作成されたとき
- `synchronize`: PRに新しいコミットがプッシュされたとき
- `ready_for_review`: ドラフトPRがレビュー可能になったとき
- `reopened`: クローズされたPRが再オープンされたとき

### 必要な権限
```yaml
permissions:
  contents: read
  pull-requests: read
  issues: read
  id-token: write
```

### 主な設定項目

#### シークレット
- `CLAUDE_CODE_OAUTH_TOKEN`: Claude Code APIの認証トークン（リポジトリのシークレットに設定が必要）

#### プラグイン設定
```yaml
plugin_marketplaces: 'https://github.com/anthropics/claude-code.git'
plugins: 'code-review@claude-code-plugins'
```
コードレビュー用のプラグインを指定しています。

#### プロンプト
```yaml
prompt: '/code-review:code-review ${{ github.repository }}/pull/${{ github.event.pull_request.number }}'
```
コードレビューコマンドを実行し、該当するPRをレビューします。

### オプション設定（コメントアウト済み）

#### 特定のファイルのみを対象にする
```yaml
# paths:
#   - "src/**/*.ts"
#   - "src/**/*.tsx"
#   - "src/**/*.js"
#   - "src/**/*.jsx"
```
レビュー対象のファイルパターンを指定できます。有効化すると、指定したパス配下のファイルが変更されたときのみワークフローが起動します。

#### PRの作成者でフィルタリング
```yaml
# if: |
#   github.event.pull_request.user.login == 'external-contributor' ||
#   github.event.pull_request.user.login == 'new-developer' ||
#   github.event.pull_request.author_association == 'FIRST_TIME_CONTRIBUTOR'
```
特定のユーザーや初回コントリビューターのPRのみをレビュー対象にできます。

### 使用方法
1. プルリクエストを作成または更新
2. ワークフローが自動的に起動
3. Claudeがコードレビューを実行し、結果をPRにコメント

---

## セットアップ手順

### 1. シークレットの設定
リポジトリの Settings > Secrets and variables > Actions から、以下のシークレットを追加してください：

- `CLAUDE_CODE_OAUTH_TOKEN`: [Claude Code](https://code.claude.com/)から取得したOAuthトークン

### 2. ワークフローファイルの配置
`.github/workflows/`ディレクトリに以下のファイルを配置します：

- `claude.yml`: 基本的なClaude Code機能用
- `claude-code-review.yml`: 自動コードレビュー用

### 3. 権限の確認
リポジトリの Settings > Actions > General > Workflow permissions で、以下を確認してください：

- "Read and write permissions" または必要な権限が付与されていること
- "Allow GitHub Actions to create and approve pull requests" が有効であること（必要に応じて）

---

## カスタマイズ例

### 特定のファイルのみレビュー対象にする
`claude-code-review.yml`の`paths`セクションのコメントを外し、対象パスを指定します：

```yaml
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
    paths:
      - "src/**/*.ts"
      - "src/**/*.tsx"
```

### 外部コントリビューターのPRのみレビュー
`claude-code-review.yml`の`if`条件のコメントを外します：

```yaml
jobs:
  claude-review:
    if: github.event.pull_request.author_association == 'FIRST_TIME_CONTRIBUTOR'
```

### Claude Codeの動作をカスタマイズ
`claude.yml`の`claude_args`でツールの権限などを指定します：

```yaml
claude_args: '--allowed-tools Bash(gh pr:*) --allowed-tools Read'
```

---

## トラブルシューティング

### ワークフローが起動しない
- `@claude`のメンションが正しく含まれているか確認
- リポジトリのActions設定が有効になっているか確認
- ワークフローファイルの構文エラーがないか確認

### 認証エラーが発生する
- `CLAUDE_CODE_OAUTH_TOKEN`シークレットが正しく設定されているか確認
- トークンの有効期限が切れていないか確認

### 権限エラーが発生する
- ワークフローファイルの`permissions`セクションを確認
- リポジトリのActions設定で必要な権限が付与されているか確認

---

## 参考リンク

- [Claude Code 公式サイト](https://code.claude.com/)
- [Claude Code Action GitHub リポジトリ](https://github.com/anthropics/claude-code-action)
- [使用方法ドキュメント](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md)
- [CLI リファレンス](https://code.claude.com/docs/en/cli-reference)
