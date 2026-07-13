# <PROJECT_NAME>

<PROJECT_NAME> は、<TARGET_USER_OR_ROLE> のために <MAIN_GOAL> を実現するプロジェクトです。

本 README は、プロジェクトの要件定義兼入口です。
上位目的、要件、対象範囲を定義し、初見の人が構成や主要文書への導線を把握できるようにします。
開発者は本 README と `Project_Specification.md` を作成・更新し、レビュアーは両方を確認します。

詳細な現在仕様、機能、システム構成、外部インターフェース、実装状況、確認状況は `Project_Specification.md` に記載します。
AI セッション間の引き継ぎ情報は `PROJECT_CONTEXT.md`、AI エージェント向けの共通作業ルールは `AGENTS.md` と `CLAUDE.md` から参照できる共通 AI ルール文書に記載します。

## 1. 目的

<このプロジェクトで実現したい目的を短く記載する。>

## 2. 上位要件

この章では、プロジェクトが満たすべき上位の要件だけを記載します。
README が担う要件定義の中心となる章です。
詳細な機能仕様、実装仕様、確認状況は `Project_Specification.md` に展開します。

| ID | 要件 | 目的 / 背景 | 優先度 | 関連仕様 |
| --- | --- | --- | --- | --- |
| REQ-001 | <REQUIREMENT> | <PURPOSE> | 高 | `Project_Specification.md` |
| REQ-002 | <REQUIREMENT> | <PURPOSE> | 中 | `Project_Specification.md` |

## 3. 対象範囲

README の要件定義では、初見の人が境界を理解するための上位範囲だけを記載します。
機能単位の詳細、外部インターフェース、実装上の制約は `Project_Specification.md` に記載します。

### 3.1 対象範囲

- <IN_SCOPE_1>
- <IN_SCOPE_2>

### 3.2 対象外

- <OUT_OF_SCOPE_1>
- <OUT_OF_SCOPE_2>

## 4. プロジェクト構成の見取り図

詳細なシステム構成やモジュール構成は `Project_Specification.md` に記載します。
README では、読む順番と主要文書の関係が分かる粒度にとどめます。

![プロジェクト構成の見取り図](assets/readme-project-structure-template.svg)

上の画像は、本プロジェクトの見取り図です。
利用先プロジェクトでは、実際の構成がわかりやすいように画像を差し替えます。

## 5. 利用開始

セットアップ、実行方法、テスト実行方法の詳細は、`Project_Specification.md` またはセットアップ資料に記載します。
README では、初見の人が次に参照すべき場所を示します。

| やりたいこと | 参照先 |
| --- | --- |
| 現在仕様、機能、構成を確認する | `Project_Specification.md` |
| セットアップや実行方法を確認する | `<SETUP_DOCUMENT_OR_SECTION>` |
| AI 作業ルールを確認する | `AGENTS.md` |
| Claude Code の作業入口を確認する | `CLAUDE.md` |
| 未確定事項や次の作業を確認する | `PROJECT_CONTEXT.md` |

## 6. レビュー体制

開発者は README と `Project_Specification.md` を作成・更新します。
レビュアーは README を要件定義兼入口として確認し、上位の目的、要件、対象範囲、導線が妥当かを見ます。
`Project_Specification.md` では、README で定義した要件が詳細な現在仕様、実装状況、確認状況へ展開されているかを確認します。

| レビュー対象 | 主な確認観点 | 関連文書 |
| --- | --- | --- |
| README | 要件定義兼入口として、目的、要件、対象範囲、関連文書への導線が明確か | 本 README |
| Project 仕様書 | README の要件が現在仕様、機能、構成、確認状況へ展開されているか | `Project_Specification.md` |

自動テストモジュールを扱う場合は、必要に応じて `documents/Test_Automation_Development_Process.md` を参照します。

## 7. 関連文書

| 文書 | 役割 |
| --- | --- |
| `README.md` | 上位の目的、要件、対象範囲を定義し、主要文書への導線を示す入口 |
| `Project_Specification.md` | 現在仕様、機能、構成、外部インターフェース、実装状況、確認状況 |
| `PROJECT_CONTEXT.md` | AI セッション間で引き継ぐ判断、進捗、未解決事項、次のアクション |
| `AGENTS.md` | Codex などの AI エージェント向けの作業指示と安全ルール |
| `CLAUDE.md` | Claude Code 向けの作業入口とツール固有の補足 |
| `documents/ai/AI_Working_Rules.md` | Codex、Claude Code などで共有する共通 AI ルール |
| `<OTHER_DOCUMENT>` | `<ROLE>` |

## 8. メンテナンス方針

- 上位の目的、要件、対象範囲、主要文書への導線が変わった場合は、要件定義兼入口である README を更新する。
- 現在仕様、機能、構成、外部インターフェース、実装状況、確認状況が変わった場合は `Project_Specification.md` を更新する。
- AI セッション間で引き継ぐ判断、進捗、未解決事項、次の作業が変わった場合は `PROJECT_CONTEXT.md` を更新する。
- AI に守らせる作業ルール、禁止事項、テスト方針が変わった場合は `AGENTS.md` を更新する。
- Claude Code の作業入口やツール固有の補足が変わった場合は `CLAUDE.md` を更新する。
- Codex、Claude Code などで共有する作業ルールが変わった場合は共通 AI ルール文書を更新する。
- 秘匿情報、パスワード、トークン、個人情報はどの文書にも記載しない。
