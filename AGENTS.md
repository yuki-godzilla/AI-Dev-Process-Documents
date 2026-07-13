# AGENTS.md

このリポジトリは、AI 支援開発と自動テスト開発のプロセス文書・テンプレートを管理する。
共通の作業方針は [`documents/ai/AI_Working_Rules.md`](documents/ai/AI_Working_Rules.md) に定義する。

## 作業前に読む文書

- `README.md`
- `documents/ai/AI_Working_Rules.md`
- 変更対象に関係する `documents/` 配下の資料
- テンプレートを変更する場合は、対応するテンプレートの役割と導入手順

## このリポジトリ固有のルール

- ルートの `*_Template.md` は利用先プロジェクトへコピーするためのテンプレートである。
- 本体文書とテンプレートの役割を混同しない。テンプレートの導入先は README に明記する。
- AI ツール固有の指示は `CLAUDE.md` などに重複させず、共通ルールへの導線を保つ。
- `.codex/config.toml.example` と `.claude/settings.json.example` は設定例であり、端末固有値を記載しない。
- `README.md` に文書一覧、構成、導入手順を反映する。

## 変更と検証

- 文書変更でも、リンク、パス、Markdown のコードブロック、設定例の構文を確認する。
- `config.toml` の設定例を更新した場合は、個人設定由来のパスや秘密情報が混入していないか確認する。
- 変更後に `git diff --check` と `git status --short` を実行する。
