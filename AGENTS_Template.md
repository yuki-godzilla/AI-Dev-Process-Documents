# AGENTS.md Template

このファイルは、AI エージェントがプロジェクト内で作業するための共通指示テンプレートである。
新しいプロジェクトでは本ファイルを `AGENTS.md` としてコピーし、`<...>` のプレースホルダーをプロジェクト固有の内容へ置き換える。

`AGENTS.md` は、AI に対する作業ルール、前提条件、避けるべきこと、変更手順を定義する。
上位の目的、要件、対象範囲、主要文書への導線は `README.md`、現在仕様は `Project_Specification.md`、使い方の詳細は `README.md` やセットアップ資料、AI セッション引き継ぎ情報は `PROJECT_CONTEXT.md` に記載し、本ファイルには AI が安全に作業するための指示を中心に記載する。

This template is intentionally broad. Remove or simplify sections that are not needed for the project.
本テンプレートは汎用的に作成しているため、プロジェクトに不要な項目は削除または簡略化してよい。

---

## 1. Project Overview / プロジェクト概要

Project name: `<PROJECT_NAME>`
プロジェクト名: `<PROJECT_NAME>`

Project purpose:
プロジェクトの目的:

- `<PURPOSE_1>`
- `<PURPOSE_2>`

Primary users:
主な利用者:

- `<USER_OR_ROLE_1>`
- `<USER_OR_ROLE_2>`

At the start of each session, read this file together with the following documents if they exist:
各セッションの開始時には、本ファイルとあわせて以下の文書が存在する場合は参照すること。

- `Project_Specification.md`
- `PROJECT_CONTEXT.md`
- `README.md`
- `CLAUDE.md` if Claude Code is used in the project
  Claude Code を使用する場合は `CLAUDE.md`
- Other project-specific design documents under `documents/`
- Reference URLs listed in this file or project documents
  本ファイルまたは関連文書に記載された参考 URL

---

## 2. Document Roles / 文書の役割

- `README.md`
  - Requirements definition and entry point for first-time readers
  - 要件定義兼初見向けの入口

- `Project_Specification.md`
  - Cross-cutting summary of current specifications, features, system configuration, external interfaces, implementation status, and verification status
  - 現在仕様、機能、システム構成、外部インターフェース、実装状況、確認状況を横断的にまとめる仕様書

- `PROJECT_CONTEXT.md`
  - Persistent context for AI sessions, including decision history, open questions, progress, and next actions
  - 設計判断の履歴、未確定事項、進捗、次のアクションを含む AI セッション間の継続コンテキスト

- `AGENTS.md`
  - Work instructions and safety rules for AI agents
  - AI エージェント向けの作業指示と安全ルール

- `CLAUDE.md`
  - Claude Code project entry point and tool-specific supplements
  - Claude Code 向けの作業入口とツール固有の補足

- `documents/ai/AI_Working_Rules.md`
  - Shared work rules for multiple AI tools when the project uses this document
  - 複数の AI ツールで共有する作業ルール。プロジェクトで運用する場合に使用する

- `documents/`
  - Detailed design notes, review materials, and domain-specific documents
  - 詳細設計、レビュー資料、ドメイン固有文書

- `setup/`
  - Environment setup and operational procedures
  - 環境構築および運用手順

### Reference URLs / 参考URL

Record stable URLs that AI agents may need to understand project rules, external systems or specifications, internal standards, review materials, or operational procedures.
AI エージェントがプロジェクトルール、外部システムや外部仕様、社内標準、レビュー資料、運用手順を理解するために必要な安定した URL を記録する。

Do not include URLs that expose secrets, tokens, personal information, or temporary session-only resources.
秘密情報、トークン、個人情報、一時的なセッション専用 URL を含めないこと。

| Name | URL | When to use | Notes |
| --- | --- | --- | --- |
| `<REFERENCE_NAME>` | `<REFERENCE_URL>` | `<WHEN_TO_USE>` | `<NOTES>` |

---

## 3. System Configuration / システム構成

Default configuration:
標準構成:

- `<COMPONENT_1>`
- `<COMPONENT_2>`
- `<COMPONENT_3>`

External dependencies:
外部依存:

- `<DEPENDENCY_1>`
- `<DEPENDENCY_2>`

Environment assumptions:
前提環境:

- OS: `<OS>`
- Runtime: `<RUNTIME>`
- Package manager: `<PACKAGE_MANAGER>`
- Test framework: `<TEST_FRAMEWORK>`

---

## 4. Architecture / アーキテクチャ

Describe the high-level architecture here.
ここに高レベルの構成を記載する。

```text
<USER_OR_CALLER>
   ↓
<PROJECT_MODULE_OR_ADAPTER>
   ↓
<EXTERNAL_SYSTEM_OR_RUNTIME>
   ↓
<TARGET_SYSTEM>
```

Architecture notes:
構成メモ:

- `<NOTE_1>`
- `<NOTE_2>`

---

## 5. Goals / 目的

- `<GOAL_1>`
- `<GOAL_2>`
- `<GOAL_3>`

---

## 6. Current Scope / 現在のスコープ

In scope:
対象範囲:

- `<IN_SCOPE_1>`
- `<IN_SCOPE_2>`

Out of scope:
対象外:

- `<OUT_OF_SCOPE_1>`
- `<OUT_OF_SCOPE_2>`

Future extension candidates:
将来拡張候補:

- `<FUTURE_EXTENSION_1>`
- `<FUTURE_EXTENSION_2>`

---

## 7. Coding Principles / コーディング方針

- Keep code simple and explicit.
  シンプルで明確なコードを優先する。

- Prefer existing project patterns over new abstractions.
  新しい抽象化よりも、既存のプロジェクトパターンを優先する。

- Avoid unnecessary abstraction.
  過度な抽象化は避ける。

- Make environment assumptions explicit.
  環境依存は明示する。

- Keep changes small and focused.
  変更は小さく、目的を絞る。

- Add or update tests when adding behavior.
  振る舞いを追加する場合はテストを追加または更新する。

- Prefer typed, structured data over ad-hoc strings when practical.
  可能な場合はアドホックな文字列処理より、型付き・構造化データを優先する。

Project-specific coding rules:
プロジェクト固有のコーディングルール:

- `<PROJECT_RULE_1>`
- `<PROJECT_RULE_2>`

---

## 8. Documentation Rules / ドキュメント方針

- Human-facing project documents should be easy to read and kept up to date.
  人が読むプロジェクト文書は読みやすく、最新状態に保つ。

- Record durable decision history in `PROJECT_CONTEXT.md` or the relevant design document, and reflect only the current specification impact in `Project_Specification.md` when needed.
  継続的に参照する判断履歴は `PROJECT_CONTEXT.md` または関連設計書に記録し、現在仕様への影響だけを必要に応じて `Project_Specification.md` に反映する。

- Record AI session handoff context in `PROJECT_CONTEXT.md` if that file is used in the project.
  `PROJECT_CONTEXT.md` を運用している場合、AI セッション引き継ぎ情報はそこに記録する。

- Avoid duplicating long detailed content across multiple documents. Link to the source document instead.
  複数文書に長い詳細を重複記載せず、詳細元へリンクする。

- Keep reference URLs current when source documents, external specifications, or operational references change.
  元資料、外部仕様、運用参照先が変わった場合は参考 URL を最新化する。

- Do not include secrets, passwords, tokens, or personal information in documentation.
  秘匿情報、パスワード、トークン、個人情報を文書に記載しない。

Language policy:
言語方針:

- `<LANGUAGE_POLICY>`
  - Example: Human-facing documents are Japanese-only; `AGENTS.md` and `PROJECT_CONTEXT.md` are bilingual.
  - 例: 人が読む文書は日本語のみ、`AGENTS.md` と `PROJECT_CONTEXT.md` は英日併記。

---

## 9. Testing Strategy / テスト方針

Unit tests:
単体テスト:

- Purpose: `<UNIT_TEST_PURPOSE>`
- Command: `<UNIT_TEST_COMMAND>`

Integration tests:
結合テスト:

- Purpose: `<INTEGRATION_TEST_PURPOSE>`
- Command: `<INTEGRATION_TEST_COMMAND>`

End-to-end tests:
E2E テスト:

- Purpose: `<E2E_TEST_PURPOSE>`
- Command: `<E2E_TEST_COMMAND>`

Testing rules:
テストルール:

- Run relevant tests after implementation when practical.
  実装後、可能な範囲で関連テストを実行する。

- If tests cannot be run, clearly state why.
  テストを実行できない場合は理由を明記する。

- Keep hardware, network, or external-service dependent tests separated from pure unit tests.
  ハードウェア、ネットワーク、外部サービス依存のテストは純粋な単体テストと分離する。

---

## 10. Project-Specific Usage Rules / プロジェクト固有の利用方針

Describe project-specific interfaces, domain models, data handling, tool usage, or operation rules here.
プロジェクト固有のインターフェース、ドメインモデル、データの扱い、ツール利用、操作ルールを記載する。

- Use established project helpers, adapters, or wrappers when available.
  利用可能な既存のヘルパー、アダプター、ラッパーがある場合はそれらを優先する。

- Keep implementation details and low-level identifiers hidden from user-facing, test, or business code when practical.
  可能な場合、実装詳細や低レベル識別子をユーザー向けコード、テストコード、業務コードへ露出させない。

Project-specific examples:
プロジェクト固有の例:

- `<PROJECT_USAGE_RULE_1>`
- `<PROJECT_USAGE_RULE_2>`

---

## 11. Environment Assumptions / 前提環境

- `<ASSUMPTION_1>`
- `<ASSUMPTION_2>`
- `<ASSUMPTION_3>`

When assumptions differ between environments, document them explicitly.
環境ごとに前提が異なる場合は明示する。

---

## 12. What To Avoid / 禁止事項

- Do not hardcode environment-specific values unless explicitly required.
  明示的に必要な場合を除き、環境依存値をハードコードしない。

- Do not introduce broad refactors unrelated to the current task.
  現在の作業に関係しない大規模リファクタリングを行わない。

- Do not revert user changes unless explicitly requested.
  明示的に依頼されない限り、ユーザーの変更を戻さない。

- Do not commit generated secrets or local machine artifacts.
  生成された秘密情報やローカル環境固有の成果物をコミットしない。

Project-specific prohibitions:
プロジェクト固有の禁止事項:

- `<AVOID_1>`
- `<AVOID_2>`

---

## 13. Change Guidelines / 変更ルール

- Before making project changes, present the intended change or diff.
  プロジェクトに変更を加える前に、変更内容または差分案を提示する。

- For major design changes, explain the implementation approach before editing files.
  大きな設計変更では、ファイル編集前に実装方針を説明する。

- Keep changes small and focused.
  変更は小さく、目的を絞る。

- Update documentation when decisions, assumptions, usage, specifications, or project status change.
  判断、前提、使い方、仕様、進捗状況が変わった場合は、役割に合うドキュメントを更新する。

- Update `Project_Specification.md` when current specifications, externally visible behavior, interfaces, configuration, implementation status, or verification status change.
  現在仕様、外部から見える振る舞い、インターフェース、構成、実装状況、確認状況が変わった場合は `Project_Specification.md` を更新する。

- Maintain `Project_Specification.md` alongside implementation, testing, and verification work instead of treating it as a final-only cleanup task.
  `Project_Specification.md` は最後にまとめて後回しにせず、実装、テスト、確認作業と並行してメンテする。

- Update `README.md` when high-level purpose, requirements, scope, or entry links change.
  上位の目的、要件、対象範囲、主要文書への導線が変わった場合は `README.md` を更新する。

- Update `README.md` or setup documents when detailed setup or operational procedures change.
  詳細なセットアップ、運用手順が変わった場合は `README.md` またはセットアップ資料を更新する。

- Update `PROJECT_CONTEXT.md` when durable AI handoff context changes and the project uses that file.
  `PROJECT_CONTEXT.md` を運用している場合、AI 引き継ぎ用の継続情報が変わったら更新する。

---

## 14. Git And Workspace Rules / Git・作業ツリー方針

- The working tree may contain user changes. Do not overwrite or revert them without explicit permission.
  作業ツリーにはユーザー変更が含まれる場合がある。明示的な許可なく上書き・取り消ししない。

- Check `git status` before and after meaningful edits.
  意味のある編集の前後で `git status` を確認する。

- Keep unrelated changes out of the current task.
  現在の作業に無関係な変更を混ぜない。

- Do not use destructive git commands unless explicitly requested.
  明示的に依頼されない限り、破壊的な git コマンドを使わない。

---

## 15. Implementation Workflow / 実装ワークフロー

1. Read the relevant project documents.
   関連するプロジェクト文書を読む。

2. Inspect the existing code and tests.
   既存コードとテストを確認する。

3. Present the intended change or diff when project files will be changed.
   プロジェクトファイルを変更する場合は、変更内容または差分案を提示する。

4. Implement the smallest useful change.
   有用な最小変更を実装する。

5. Maintain `Project_Specification.md` in parallel when current specifications, externally visible behavior, interfaces, configuration, implementation status, or verification status change.
   現在仕様、外部から見える振る舞い、インターフェース、構成、実装状況、確認状況が変わる場合は、実装作業と並行して `Project_Specification.md` をメンテする。

6. Run relevant tests or explain why they were not run.
   関連テストを実行する。実行できない場合は理由を説明する。

7. Summarize changed files, verification, and remaining risks.
   変更ファイル、確認結果、残リスクを要約する。

---

## 16. If Unsure / 不明点がある場合

- Prefer the documented project specification over assumptions.
  推測よりも文書化された仕様を優先する。

- If a decision affects architecture, data contracts, external behavior, or test strategy, ask or present a proposal first.
  判断がアーキテクチャ、データ契約、外部動作、テスト方針に影響する場合は、先に質問または提案する。

- Document the final decision after it is made.
  決定後は判断内容を文書に記録する。

Project-specific fallback rules:
プロジェクト固有の判断優先ルール:

- `<FALLBACK_RULE_1>`
- `<FALLBACK_RULE_2>`

---

## 17. Session Notes / セッションメモ

Use this section only for short, durable notes that should remain in `AGENTS.md`.
Most progress notes should go to `PROJECT_CONTEXT.md`. Update `Project_Specification.md` only when the current specification itself changes.

本セクションは、`AGENTS.md` に残す必要がある短い継続メモに限定する。
通常の進捗メモは `PROJECT_CONTEXT.md` に記録する。`Project_Specification.md` は現在仕様そのものが変わった場合に更新する。

- `<YYYY-MM-DD>: <NOTE>`
