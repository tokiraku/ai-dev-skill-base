# ai-dev-skill-base

生成AIを活用した開発全般で使えるベースのキットやスキルを蓄積していくためのリポジトリ。

Claude 系の設定や運用知見も含めつつ、特定ツールに閉じない形で AI 支援開発の資産を整理していく。

---

## ディレクトリ構成

```
ai-dev-skill-base/
├── .agents/                  # Single Source — ここを編集する
│   ├── rules/                # ルール定義
│   │   ├── architecture.md
│   │   ├── code-style.md
│   │   ├── github.md
│   │   ├── security.md
│   │   └── testing.md
│   └── skills/               # カスタムスキル
│       ├── code-review/
│       ├── create-tasks/
│       ├── generate-tests/
│       ├── github-commit-push/
│       ├── github-create-pr/
│       ├── github-pr-review/
│       ├── github-pr-review-response/
│       ├── implement-task/
│       ├── investigate-incident/
│       ├── requirements/
│       └── tech-requirements/
├── .claude/                  # 自動生成 — 直接編集しない（.agents/ から同期）
│   ├── rules/                # Claude Code が自動読み込み
│   └── skills/
├── .github/
│   └── copilot-instructions.md  # 自動生成 — GitHub Copilot が自動読み込み
├── .githooks/
│   └── pre-commit            # 同期・生成スクリプト
├── scripts/
│   └── setup.sh              # クローン後の初期セットアップ
└── personal/
    └── .claude/
        └── CLAUDE.md         # 個人用 Claude 動作指針（テンプレート）
```

---

## スキル一覧（`.agents/skills/`）

| スキル名 | 用途 |
|---|---|
| `code-review` | 品質・可読性・セキュリティ・設計の観点でコードを分析し、優先度別にフィードバックを出力 |
| `create-tasks` | 要件ドキュメントを実装レベルのタスクに分解し、`tasks/todo.md` に出力 |
| `implement-task` | `tasks/todo.md` のタスクを選択し、実装・セルフレビュー・`docs/` 更新・進捗更新まで一貫して実行 |
| `investigate-incident` | 障害内容を分析して根本原因を特定し、解決策を提示（改修は指示があるまで行わない） |
| `github-commit-push` | 変更差分を分析してコミットメッセージを自動提案し、承認後にコミット・プッシュを実行 |
| `github-create-pr` | ブランチ差分を分析して PR タイトル・説明を自動生成し、承認後に PR を作成 |
| `github-pr-review` | PR の差分・CI・コメントを統合して、バグ/リスク/回帰を優先度別に指摘 |
| `github-pr-review-response` | PR レビューコメントの妥当性・PR目的との整合性を検証し、対応判定・実装・コミット・返信までを安全に実行 |
| `generate-tests` | 仕様書から受け入れ基準に基づくテストを生成し、複数エージェントで網羅性・品質・正当性を検証 |
| `requirements` | 要求・アイデア・課題を分析し、機能要件・非機能要件・受け入れ基準を構造化して出力 |
| `tech-requirements` | インタラクティブなヒアリングで技術スタック・スコープ・制約を収集し、技術要件ドキュメントを生成 |

---

## セットアップ

クローン後に1回だけ実行してください。

```bash
bash scripts/setup.sh
```

これにより `git config core.hooksPath .githooks` が設定され、以降 `git commit` 時に同期・生成が自動実行されます。

---

## ルール（`.agents/rules/`）

コードスタイル等のルール定義。**編集は `.agents/rules/` 配下のファイルのみ行ってください。**

| ファイル | 内容 |
|---|---|
| `.agents/rules/architecture.md` | フロント/バック分離・アトミックデザイン・DDDレイヤー（コンテキスト単位）・`docs/` 標準構成（code-map / ADR / 用語集） |
| `.agents/rules/code-style.md` | 命名規則・関数設計・コメント・フォーマット等の汎用コードスタイル |
| `.agents/rules/github.md` | GitHub操作の共通ルール（MCP優先・OAuth認証・承認・ブランチ安全・投稿内容） |
| `.agents/rules/security.md` | 入力検証・認証認可・シークレット管理・暗号化・依存関係等のセキュリティルール |
| `.agents/rules/testing.md` | テストピラミッド・テスト優先（期待値を実装に合わせない）・命名・モック方針 |

---

## ファイル同期の仕組み

`.agents/` を Single Source of Truth として、各ツール向けに自動生成します。

```
.agents/rules/*.md  ←── 編集する
    ↓ git commit 時に自動実行（.githooks/pre-commit）
    ├── .claude/rules/               Claude Code が自動読み込み
    └── .github/copilot-instructions.md  GitHub Copilot が自動読み込み
```

---

## personal/

個人設定・ナレッジのテンプレート置き場。リポジトリにコミットしたい個人的な Claude 設定や運用ルールを管理する。

- `personal/.claude/CLAUDE.md` — Claude の動作指針（プランモード・サブエージェント戦略・自己改善ループなど）
