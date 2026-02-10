# ALICE Wiki ホーム

**ALICE** (AI Language Command-line Interface & Executive) は、完全な関数呼び出しサポートを備えた最新の AI 駆動型 CLI アシスタントです。

[![バージョン](https://img.shields.io/badge/version-0.2.0-blue.svg)](https://github.com/AndersHsueh/Alice)
[![ライセンス](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)

> 📖 **他の言語**: [English](Home-en) | [中文](Home-zh) | 日本語

## 🚀 クイックスタート

- **[インストールガイド](Installation-ja)** - ALICE のインストール方法
- **[クイックスタート](Quick-Start-ja)** - 5 分で始める
- **[設定](Configuration)** - ニーズに合わせて ALICE を設定

## 📚 ドキュメント

### ユーザーガイド
- **[ツールシステム](Tool-System)** - 関数呼び出しツールの理解
- **[利用可能なツール](Available-Tools)** - 7 つの組み込みツールの説明

### 設定
- **[設定ファイル](Configuration)** - settings.jsonc の完全なリファレンス

### 高度な使い方
- **[危険なコマンド](Dangerous-Commands)** - 安全機能の説明
- **[トラブルシューティング](Troubleshooting)** - よくある問題と解決策

## 🔧 v0.2.0 の新機能

### 関数呼び出しツールシステム
ALICE は完全な関数呼び出し機能をサポートするようになりました：

- ✅ **7 つの組み込みツール** - ファイル操作、システム情報、コマンド実行
- ✅ **スマートツール選択** - AI が自動的に適切なツールを選択
- ✅ **リアルタイムステータス** - ツール実行の進行状況を表示
- ✅ **安全第一** - 危険なコマンドには確認が必要
- ✅ **クロスプラットフォーム** - Windows、macOS、Linux で動作

### 例
```bash
> You: 今何時ですか？

[⏰ getCurrentDateTime] 実行中...
[✅ getCurrentDateTime] 成功

Alice: 現在は 2026 年 2 月 10 日、火曜日、午後 3 時 15 分です。
タイムゾーン: Asia/Tokyo (UTC+9)

> You: このプロジェクトには TypeScript ファイルがいくつありますか？

[🔍 searchFiles] **/*.ts を検索中
[✅ searchFiles] 25 個のファイルが見つかりました

Alice: このプロジェクトには 25 個の TypeScript ファイルがあります：
- src/index.ts
- src/cli/app.tsx
- src/core/llm.ts
...
```

## ✨ 主な機能

- **🤖 対話型 AI** - 自然言語インターフェース
- **🔧 関数呼び出し** - 実世界のタスクを実行
- **🛠️ 7 つの組み込みツール** - ファイルシステム、Git、コマンドなど
- **🛡️ 安全な実行** - 危険なコマンドの保護
- **⚡ ストリーミング** - リアルタイムレスポンスレンダリング
- **🌐 クロスプラットフォーム** - Windows、macOS、Linux
- **🏠 ローカル LLM サポート** - LM Studio でオフライン動作

## 📦 インストール

### クイックインストール (npm)

```bash
npm install -g alice-cli
alice
```

### ソースからインストール

```bash
git clone https://github.com/AndersHsueh/Alice.git
cd Alice
npm install
npm run dev
```

[詳細なインストールガイドを見る →](Installation-ja)

## 🛠️ 利用可能なツール

ALICE には 7 つのクロスプラットフォームツールが組み込まれています：

| ツール | カテゴリ | 説明 |
|--------|----------|------|
| **readFile** | ファイルシステム | ファイルの内容を読み取る |
| **listFiles** | ファイルシステム | ディレクトリの内容を一覧表示 |
| **searchFiles** | ファイルシステム | パターンでファイルを検索 |
| **getCurrentDirectory** | ワークスペース | 現在の作業ディレクトリを取得 |
| **getGitInfo** | ワークスペース | Git リポジトリ情報を取得 |
| **getCurrentDateTime** | システム | 現在の日時を取得 |
| **executeCommand** | システム | シェルコマンドを実行 ⚠️ |

⚠️ = 危険な操作にはユーザー確認が必要

[すべてのツールの詳細ドキュメントを見る →](Available-Tools)

## 📖 学習リソース

### 初めての方
1. **[ALICE をインストール](Installation-ja)** - システムにインストール
2. **[クイックスタート](Quick-Start-ja)** - 最初の会話
3. **[設定](Configuration)** - カスタム設定

### 詳しく学ぶ
- **[ツールシステム](Tool-System)** - ツールの仕組み
- **[危険なコマンド](Dangerous-Commands)** - 安全メカニズム
- **[開発ガイド](Development-Guide)** - コードの貢献

### 問題が発生しましたか？
- **[よくある質問](FAQ-ja)** - よくある質問と回答
- **[トラブルシューティング](Troubleshooting)** - よくあるエラーと解決策
- **[GitHub Issues](https://github.com/AndersHsueh/Alice/issues)** - バグ報告

## 🔗 リンク

- **GitHub**: https://github.com/AndersHsueh/Alice
- **問題報告**: https://github.com/AndersHsueh/Alice/issues
- **ディスカッション**: https://github.com/AndersHsueh/Alice/discussions
- **最新リリース**: [v0.2.0](https://github.com/AndersHsueh/Alice/releases/tag/v0.2.0)

## 📄 ライセンス

MIT ライセンス - 詳細は [LICENSE](https://github.com/AndersHsueh/Alice/blob/master/LICENSE) を参照

---

**始める準備はできましたか？** → [インストールガイド](Installation-ja) | [クイックスタート](Quick-Start-ja)
