> 📖 **他の言語**: [English](Quick-Start-en) | [中文](Quick-Start-zh) | 日本語

# クイックスタートガイド

5分で ALICE を始めましょう！

## 前提条件

以下を確認してください:
- ✅ ALICE がインストール済み（[インストールガイド](Installation)を参照）
- ✅ LM Studio または Ollama がローカルで実行中
- ✅ LLM モデルをダウンロード済み

## ステップ1: ALICE を起動

ターミナルを開いて実行します:

```bash
alice
```

起動バナーが表示されます:

```
   █████  ██      ██  ██████ ███████ 
  ██   ██ ██      ██ ██      ██      
  ███████ ██      ██ ██      █████   
  ██   ██ ██      ██ ██      ██      
  ██   ██ ███████ ██  ██████ ███████ 
                                     
  AI-Powered CLI Assistant
```

## ステップ2: 最初の会話

質問を入力するだけです:

```bash
> You: こんにちは！何ができますか？

Alice: こんにちは！私は ALICE、あなたの AI アシスタントです。以下のことをお手伝いできます:

- 質問への回答や会話
- プロジェクト内のファイルの読み取りと検索
- 現在の時刻と日付の確認
- Git リポジトリ情報の表示
- システムコマンドの実行（許可が必要）
- その他多数！

今日は何をお手伝いしましょうか？
```

## ステップ3: ツールを使ってみる

ALICE はタスクを完了するためにツールを自動的に使用できます:

### 例1: 時刻を確認

```bash
> You: 今何時ですか？

[⏰ getCurrentDateTime] 実行中...
[✅ getCurrentDateTime] 成功

Alice: 現在は 2026年2月10日 火曜日、午後10時15分です。
タイムゾーンは Asia/Shanghai (UTC+8) です。
```

### 例2: ファイルを検索

```bash
> You: このプロジェクトには TypeScript ファイルがいくつありますか？

[🔍 searchFiles] **/*.ts を検索中...
[✅ searchFiles] 25個のファイルが見つかりました

Alice: このプロジェクトには25個の TypeScript ファイルがあり、以下に分散しています:
- src/core/: 5ファイル
- src/cli/: 8ファイル  
- src/tools/: 7ファイル
- src/utils/: 3ファイル
- src/types/: 2ファイル
```

### 例3: ファイルを読み取る

```bash
> You: package.json には何が書かれていますか？

[📄 readFile] package.json を読み取り中...
[✅ readFile] ファイルの読み取りに成功しました（1024バイト）

Alice: あなたのプロジェクトは「alice-cli」という名前で、バージョンは0.2.0です。
説明は「Function Calling サポート付きの AI 駆動オフィスアシスタント CLI」です。

主な依存関係は以下の通りです:
- ink: ^4.4.1 (CLI UI フレームワーク)
- axios: ^1.6.5 (HTTP クライアント)
- ajv: ^8.17.1 (スキーマバリデーション)
```

## ステップ4: コマンドを探索

ALICE には素早いアクションのための組み込みコマンドがあります:

```bash
# ヘルプを表示
> /help

# 現在の設定を表示
> /config

# チャット履歴をクリア
> /clear

# ALICE を終了
> /quit
```

## ステップ5: プロジェクトで作業する

ALICE はワークスペースを理解しています:

```bash
# Git ステータスを確認
> You: 現在の Git ブランチは何ですか？

[🌿 getGitInfo] Git 情報を取得中...
[✅ getGitInfo] 成功

Alice: 現在「master」ブランチにいます。
最近のコミット:
- eba23ee: docs: add v0.2.0 release notes
- a65ad43: chore: prepare for v0.2.0 release
- 6ba256b: feat: integrate tool system into main UI
```

## よくあるタスク

### タスク: 何かを見つける

```bash
> You: すべての markdown ファイルを見つけて

[🔍 searchFiles] **/*.md を検索中...
[✅ searchFiles] 8個のファイルが見つかりました

Alice: 8個の markdown ファイルが見つかりました:
- README.md
- CONTRIBUTING.md
- RELEASE_v0.2.0.md
...
```

### タスク: ディレクトリを確認

```bash
> You: 今どこにいますか？

[📂 getCurrentDirectory] 現在のディレクトリを取得中...
[✅ getCurrentDirectory] 成功

Alice: D:\projects\Alice にいます
プラットフォーム: Windows (win32)
```

### タスク: コマンドを実行

```bash
> You: ディスク使用量を表示して

[🔧 executeCommand] 実行準備中: du -sh .

⚠️  このコマンドが実行されます。続行しますか？ (y/N): y

[🔧 executeCommand] 実行中...
[✅ executeCommand] コマンド完了

Alice: 現在のディレクトリのサイズは 156M です。
```

## 最良の結果を得るためのヒント

### 1. 具体的に
❌ "ファイルを確認"
✅ "src フォルダーには JavaScript ファイルがいくつありますか？"

### 2. 自然に質問する
コマンドを覚える必要はありません。自然に質問してください:
- "package.json には何が書かれていますか？"
- "TypeScript ファイルをリストして"
- "Git ステータスを表示して"

### 3. ツールを安全に使用
ALICE は以下の操作の前に確認を求めます:
- ファイルの削除
- 危険な可能性のあるコマンドの実行
- システム変更

### 4. 履歴をナビゲート
- `↑` を押して以前の入力を呼び出す
- `↓` を押して履歴を進む

## 次のステップ

基本を理解したら:

1. **[すべてのツールを学ぶ](Available-Tools)** - 7つの組み込みツールを探索
2. **[ALICE を設定する](Configuration)** - 設定をカスタマイズ
3. **[より多くのモデルを追加](Model-Configuration)** - 複数の LLM バックエンドをセットアップ
4. **[安全性を理解する](Dangerous-Commands)** - 危険なコマンド保護について学ぶ

## ヘルプが必要ですか？

- ALICE で `/help` と入力
- [FAQ](FAQ)を確認
- [トラブルシューティング](Troubleshooting)を参照
- [Issue を開く](https://github.com/AndersHsueh/Alice/issues)

楽しいチャットを！ 🎉
