# PROJECT_CONTEXT.md Template

このファイルは、AI セッション間でプロジェクトの継続コンテキストを引き継ぐための共通テンプレートである。
新しいプロジェクトでは本ファイルを `PROJECT_CONTEXT.md` としてコピーし、`<...>` のプレースホルダーをプロジェクト固有の内容へ置き換える。

`PROJECT_CONTEXT.md` は一時的なチャットログではなく、次回以降の AI セッションでも参照する価値がある判断、前提、進捗、未解決事項、次のアクションを短く記録する。
上位の目的、要件、対象範囲、主要文書への導線は `README.md`、現在仕様や機能の横断整理は `Project_Specification.md`、使い方の詳細は `README.md` やセットアップ資料に記載し、本ファイルには作業継続に必要な要約だけを残す。

---

## 1. Purpose / 目的

This document is the persistent project context for AI-assisted development sessions.  
It stores current decisions, assumptions, progress, known issues, and next actions that should be carried across sessions.

本ドキュメントは、AI 支援開発セッション間で共有するプロジェクトの継続コンテキストである。  
現在の判断内容、前提条件、進捗状況、既知課題、次のアクションを記録し、次回セッションへ引き継ぐ。

---

## 2. How To Use / 運用ルール

- Read this file at the start of each AI session.
  各 AI セッション開始時に読む。

- Update this file when durable decisions, assumptions, project status, or next actions change.
  継続的に参照する判断、前提、進捗状況、次のアクションが変わったら更新する。

- Keep entries short, factual, and easy to scan.
  内容は短く、事実ベースで読みやすく保つ。

- Do not store temporary chat details, raw logs, or long design explanations here.
  一時的な会話内容、生ログ、長い設計説明はここに残さない。

- Put cross-cutting current specifications and feature descriptions in `Project_Specification.md`.
  横断的な現在仕様と機能説明は `Project_Specification.md` に記載する。

- Put high-level purpose, requirements, scope, and entry links in `README.md`.
  上位の目的、要件、対象範囲、主要文書への導線は `README.md` に記載する。

- Put detailed setup and operational procedures in `README.md` or setup documents.
  詳細なセットアップ、運用手順は `README.md` またはセットアップ資料に記載する。

- Put detailed design notes in the relevant document under `documents/`.
  詳細設計は `documents/` 配下の関連文書に記載する。

- Do not include secrets, passwords, tokens, or personal information.
  秘匿情報、パスワード、トークン、個人情報は記載しない。

Language policy:
言語方針:

- `<LANGUAGE_POLICY>`
  - Example: Keep this file bilingual in English and Japanese.
  - 例: 本ファイルは英日併記で管理する。

---

## 3. Current Project Summary / 現在のプロジェクト概要

- Project: `<PROJECT_NAME>`
- Main goal: `<MAIN_GOAL>`
- Default configuration: `<DEFAULT_CONFIGURATION>`
- Initial scope: `<INITIAL_SCOPE>`

- プロジェクト: `<PROJECT_NAME_JA>`
- 主目的: `<MAIN_GOAL_JA>`
- 標準構成: `<DEFAULT_CONFIGURATION_JA>`
- 初期スコープ: `<INITIAL_SCOPE_JA>`

Related core documents:
主要関連文書:

- `AGENTS.md`
- `CLAUDE.md` (if Claude Code is used)
- `Project_Specification.md`
- `README.md`
- `documents/ai/AI_Working_Rules.md` (if shared AI rules are used)
- `<OTHER_DOCUMENT>`

Reference URLs:
参考 URL:

Record URLs that are useful for the next AI session, review, or handoff.
次回の AI セッション、レビュー、引き継ぎで参照するとよい URL を記録する。

Do not include URLs that expose secrets, tokens, personal information, or temporary session-only resources.
秘密情報、トークン、個人情報、一時的なセッション専用 URL を含めない。

| Name | URL | Purpose | Last checked | Notes |
| --- | --- | --- | --- | --- |
| `<REFERENCE_NAME>` | `<REFERENCE_URL>` | `<PURPOSE>` | `<YYYY-MM-DD>` | `<NOTES>` |

---

## 4. Fixed Decisions / 現時点の確定事項

Record stable decisions that future sessions should not rediscover.
次回以降のセッションで再確認しなくてよい安定した判断を記録する。

- `<DECISION_1>`
  `<DECISION_1_JA>`

- `<DECISION_2>`
  `<DECISION_2_JA>`

---

## 5. Current Status And In-Progress Items / 現在の状況と進行中事項

Record what currently exists, what is being designed, and what is actively in progress.
現在存在するもの、設計中のもの、進行中のものを記録する。

- `<STATUS_ITEM_1>`
  `<STATUS_ITEM_1_JA>`

- `<STATUS_ITEM_2>`
  `<STATUS_ITEM_2_JA>`

Implementation status summary:
実装状況サマリ:

| Area | Status | Notes |
| --- | --- | --- |
| `<AREA_1>` | `<STATUS>` | `<NOTES>` |
| `<AREA_2>` | `<STATUS>` | `<NOTES>` |

Recommended status values:
推奨ステータス:

- Not started / 未着手
- Designing / 設計中
- In progress / 実装中
- Implemented / 実装済み
- Verified / 確認済み
- Blocked / 停止中
- Deferred / 保留

---

## 6. Open Questions / 未確定事項

Record unresolved questions that affect implementation, testing, operation, or documentation.
実装、テスト、運用、文書に影響する未解決事項を記録する。

- `<QUESTION_1>`
  `<QUESTION_1_JA>`

- `<QUESTION_2>`
  `<QUESTION_2_JA>`

---

## 7. Known Risks And Constraints / 既知リスクと制約

Record constraints, risks, or caveats that future sessions should keep in mind.
次回以降のセッションで考慮すべき制約、リスク、注意点を記録する。

- `<RISK_OR_CONSTRAINT_1>`
  `<RISK_OR_CONSTRAINT_1_JA>`

- `<RISK_OR_CONSTRAINT_2>`
  `<RISK_OR_CONSTRAINT_2_JA>`

---

## 8. Next Recommended Actions / 次に進めるとよい事項

Record the next useful actions in priority order when possible.
可能であれば優先順に、次に進めるとよい作業を記録する。

- `<NEXT_ACTION_1>`
  `<NEXT_ACTION_1_JA>`

- `<NEXT_ACTION_2>`
  `<NEXT_ACTION_2_JA>`

---

## 9. Review And Handoff Notes / レビュー・引き継ぎメモ

Record short notes that help reviewers or future maintainers understand the current state.
レビュアーや将来の保守担当者が現在状況を理解するための短いメモを記録する。

- `<NOTE_1>`
  `<NOTE_1_JA>`

---

## 10. Update Log / 更新メモ

Keep a concise log of durable context updates.
継続コンテキストとして意味のある更新を簡潔に記録する。

- `<YYYY-MM-DD>`: `<UPDATE_SUMMARY>`
  `<YYYY-MM-DD>`: `<UPDATE_SUMMARY_JA>`

---

## 11. Maintenance Checklist / メンテナンスチェックリスト

Use this checklist when ending a session or after making important changes.
セッション終了時や重要な変更後に、このチェックリストを確認する。

- [ ] `Project_Specification.md` is updated if current specifications, features, interfaces, configuration, implementation status, or verification status changed.
      現在仕様、機能、インターフェース、構成、実装状況、確認状況が変わった場合、`Project_Specification.md` を更新した。

- [ ] `README.md` is updated if high-level purpose, requirements, scope, or entry links changed.
      上位の目的、要件、対象範囲、主要文書への導線が変わった場合、`README.md` を更新した。

- [ ] `README.md` or setup documents are updated if detailed setup or operational procedures changed.
      詳細なセットアップ、運用手順が変わった場合、`README.md` またはセットアップ資料を更新した。

- [ ] Relevant detailed design documents are updated if detailed behavior changed.
      詳細な振る舞いが変わった場合、関連する詳細設計書を更新した。

- [ ] This file is updated if durable AI handoff context changed.
      AI 引き継ぎ用の継続情報が変わった場合、本ファイルを更新した。

- [ ] Decision history, open questions, and next actions are recorded here instead of being kept only in the specification.
      設計判断の履歴、未確定事項、次のアクションを仕様書だけに残さず、本ファイルに記録した。

- [ ] Temporary notes, logs, and secrets are not included.
      一時メモ、生ログ、秘匿情報を含めていない。

- [ ] Next actions and open questions are still accurate.
      次のアクションと未確定事項が現在状況と一致している。

- [ ] Reference URLs are still useful and do not expose secrets or personal information.
      参考 URL が現在も有用であり、秘匿情報や個人情報を含んでいない。
