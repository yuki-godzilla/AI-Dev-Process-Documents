# AI-Dev-Process-Documents

AI 支援開発・自動テスト開発における開発プロセス文書群です。

![AI支援開発ドキュメントの役割](assets/document-roles.svg)

開発者が README を要件定義兼入口として作成し、仕様書や AI 作業ルールとともに、文書整備、開発、レビュー、引き継ぎを支えます。

このリポジトリは、開発プロジェクトを AI と人間が継続的に扱いやすくするために、要件定義、仕様整理、AI セッション引き継ぎ、AI エージェント向け指示、自動テストモジュールの開発・レビュー体制をまとめています。
新しいプロジェクトを始めるとき、または既存プロジェクトのドキュメントを整理するときに、各テンプレートをコピーし、定められた役割とルールに沿って文書整備と開発作業を進めます。

## 目的

AI 支援開発では、チャット上の会話だけに重要な判断や前提が残ると、次回以降の作業で文脈が失われやすくなります。
自動テスト開発では、テストコードだけでなく、自動テストモジュールで実現すること、仕様、テスト観点、実行結果の確からしさを段階的に確認する必要があります。
本プロジェクトは、プロジェクトの要件定義兼入口、仕様、継続コンテキスト、AI への作業指示、自動テストの開発・レビュー体制を分けて管理することで、以下を実現することを目的とします。

- 初見の人がプロジェクトの目的と使い方を把握しやすくする
- 開発者、レビュアー、AI が同じ前提を参照できるようにする
- テンプレートとルールに沿って、文書整備、開発、レビュー、引き継ぎを進められるようにする
- 仕様、進捗、判断、未解決事項を適切な文書に分けて継続的に保守できるようにする
- AI エージェントが安全に作業するためのルールを明文化する

## このリポジトリに含まれるもの

| ファイル | 一般的な役割 | 本プロジェクトでの役割 |
| --- | --- | --- |
| [README.md](README.md) | 初見の読者に向けて、プロジェクトの目的、要件、対象範囲、使い方を示す要件定義兼入口 | この開発プロセス文書群の全体像と、各文書テンプレートの使い分けを説明する |
| [README_Template.md](README_Template.md) | プロジェクトの目的、要件、対象範囲、構成の見取り図、利用開始時の参照先を示す README のひな形 | 新しいプロジェクトで `README.md` として利用する README テンプレート |
| [Project_Specification_Template.md](Project_Specification_Template.md) | プロジェクトの現在仕様、機能、構成、外部インターフェース、実装状況、確認状況を横断的にまとめ、レビューや仕様引き継ぎに使う文書 | 新しいプロジェクトで `Project_Specification.md` として利用する仕様書テンプレート |
| [PROJECT_CONTEXT_Template.md](PROJECT_CONTEXT_Template.md) | AI セッション間で引き継ぐべき判断、前提、進捗、次のアクションを短く残す文書 | 新しいプロジェクトで `PROJECT_CONTEXT.md` として利用する継続コンテキストテンプレート |
| [AGENTS_Template.md](AGENTS_Template.md) | AI エージェントに対する作業ルール、禁止事項、参照すべき文書、変更手順を定義する文書 | 新しいプロジェクトで `AGENTS.md` として利用する AI 作業指示テンプレート |
| [CLAUDE_Template.md](CLAUDE_Template.md) | Claude Code がプロジェクト開始時に読む指示文書のひな形 | 新しいプロジェクトで `CLAUDE.md` として利用する Claude Code 向けテンプレート |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | このリポジトリ自身の AI 作業入口 | 共通ルールと本リポジトリ固有の作業方針を定義する本体文書 |
| [.codex/config.toml.example](.codex/config.toml.example) | Codex の移植可能なプロジェクト設定例 | 個人設定から端末固有値を除いて管理する設定例 |
| [.claude/settings.json.example](.claude/settings.json.example) | Claude Code の共有可能な設定例 | 権限設定などを確認するための設定例 |
| [documents/ai/AI_Working_Rules.md](documents/ai/AI_Working_Rules.md) | AI ツール間で共有する作業ルール | Codex、Claude Code などに共通するルールの原本 |
| [documents/ai/Tool_Configuration_Guide.md](documents/ai/Tool_Configuration_Guide.md) | AI ツールの個人設定とプロジェクト設定の分け方を説明する資料 | `~/.codex/config.toml` から共有候補を抽出する際の基準を示す |
| [documents/Test_Automation_Development_Process.md](documents/Test_Automation_Development_Process.md) | 自動テストモジュールの開発の流れと、要件、仕様、テストコード、テスト結果を段階的にレビューする観点を示す運用資料 | 自動テストモジュールを扱うプロジェクトで、開発・レビュー体制のたたき台として利用する |

## 各文書の位置づけ

### README.md

`README.md` はプロジェクトの要件定義兼入口です。
初めてリポジトリを開いた人が、プロジェクトの目的、上位の要件、利用方法、主要な資料への導線を短時間で理解できるようにします。
README は上位の目的、要件、対象範囲を定義し、詳細な現在仕様や実装情報へ進むための導線を示す役割を担います。

本プロジェクトでは、この README が開発プロセス文書群全体の案内役です。
各テンプレートが何を担当するのか、どの順番で利用すればよいのかを説明します。

本プロジェクトでは、`README_Template.md` として利用先プロジェクト向けの README テンプレートも提供しています。
利用先プロジェクトではこのファイルをコピーし、`README.md` として利用します。

### Project_Specification.md

`Project_Specification.md` は、プロジェクトの現在仕様を集約し、関係者レビューや仕様引き継ぎに使う文書です。
README で定義した上位の目的や要件を受けて、機能一覧、システム構成、設定と入力資産、外部インターフェース、実装状況、確認状況など、プロジェクトを理解・レビュー・引き継ぎするための現在仕様を横断的に管理します。
使い方の詳細は `README.md` やセットアップ資料、未解決事項や次のアクションは `PROJECT_CONTEXT.md`、設計判断の履歴は `PROJECT_CONTEXT.md` または関連設計資料に記録します。

本プロジェクトでは、`Project_Specification_Template.md` として提供しています。
利用先プロジェクトではこのファイルをコピーし、`Project_Specification.md` にリネームして、プレースホルダーを実際の内容へ置き換えます。

### PROJECT_CONTEXT.md

`PROJECT_CONTEXT.md` は、AI 支援開発のセッションをまたいで保持したい短いコンテキストを記録する文書です。
一時的なチャットログではなく、次回以降の AI 作業でも参照する価値がある判断、前提、進捗、既知リスク、次のアクションを残します。

本プロジェクトでは、`PROJECT_CONTEXT_Template.md` として提供しています。
利用先プロジェクトでは、AI セッション開始時に読む文書として運用し、作業後に必要な更新を反映します。

参考 URL:

- https://docs.replit.com/core-concepts/agent/replit-dot-md
  - プロジェクトの目的、構造、コーディング方針を AI エージェントへ渡す Markdown 文書の考え方の参考。
- https://www.getarchie.dev/docs
  - AI セッション間で保持する永続メモリ、現在作業、判断、既知事項を分けて管理する考え方の参考。

### AGENTS.md

`AGENTS.md` は、AI エージェントがプロジェクト内で作業するための指示書です。
参照すべき文書、コーディング方針、ドキュメント方針、テスト方針、禁止事項、Git と作業ツリーの扱いなどを明文化します。

本プロジェクトでは、`AGENTS_Template.md` として提供しています。
利用先プロジェクトではこのファイルを `AGENTS.md` として配置し、AI が作業前に読む前提ルールとして使います。

参考 URL:

- https://agents.md/
  - `AGENTS.md` を AI コーディングエージェント向けの README として扱う考え方と、基本的な記載例の参考。
- https://developers.openai.com/codex/guides/agents-md
  - Codex が `AGENTS.md` をどのように読み、プロジェクト単位の指示として扱うかの参考。

### CLAUDE.md

`CLAUDE.md` は Claude Code がプロジェクト作業時に参照する指示文書です。
`AGENTS.md` と共通 AI ルールへの導線を置き、Claude Code 固有の補足だけを記載します。
新しいプロジェクトでは `CLAUDE_Template.md` をコピーして利用します。

### AI 共通ルールとツール設定

複数の AI ツールで共有する作業ルールは `documents/ai/AI_Working_Rules.md` に集約します。
Codex の設定例は `.codex/config.toml.example`、Claude Code の設定例は `.claude/settings.json.example` に置きます。
`~/.codex/config.toml` にある端末固有の実行ファイルパス、キャッシュパス、trust 設定、MCP 設定、秘密情報は共有設定へコピーしません。
設定の詳細は `documents/ai/Tool_Configuration_Guide.md` を参照します。

## 推奨する使い方

新しいプロジェクトへ導入する場合は、次のようにテンプレートをコピーします。

```text
README_Template.md               -> README.md
Project_Specification_Template.md -> Project_Specification.md
PROJECT_CONTEXT_Template.md      -> PROJECT_CONTEXT.md
AGENTS_Template.md               -> AGENTS.md
CLAUDE_Template.md               -> CLAUDE.md
```

その後、各ファイル内の `<...>` プレースホルダーや「未記入」の項目を、対象プロジェクトの内容に置き換えます。

推奨する導入順は次のとおりです。

1. `README.md` でプロジェクトの目的、要件、対象範囲、概要、利用方法を定義する
2. `Project_Specification.md` に現在仕様、機能、構成、実装状況、確認状況をまとめながら実装を進める
3. `AGENTS.md` に AI が守るべき作業ルールを定義する
4. 必要に応じて `CLAUDE.md` と共通 AI ルールを配置する
5. `PROJECT_CONTEXT.md` に現在の判断、進捗、次のアクションを記録する

## 自動テストモジュールの開発・レビュー体制

自動テストモジュールを扱うプロジェクトでは、テストコードやテスト結果だけでなく、自動テストモジュール自体の要件と仕様もレビュー対象にします。
まず「自動テストモジュールで何を実現するのか」を明確にし、そのうえで実装、テストコード、実行結果を段階的に確認します。

自動テストモジュール開発の流れとレビュー体制の詳細は `documents/Test_Automation_Development_Process.md` に記載しています。
`README.md` には要件定義と開発・レビュー体制への入口、`Project_Specification.md` には自動テストモジュールの現在仕様、`PROJECT_CONTEXT.md` には未確定事項や次のアクション、`AGENTS.md` と `CLAUDE.md` には AI が守るべきレビュー・実装ルールへの導線を記載します。

## 文書更新の目安

| 変更内容 | 更新する文書 |
| --- | --- |
| プロジェクトの目的、上位要件、対象範囲、導入手順、主要リンクが変わった | `README.md` |
| 機能、構成、外部仕様、実装状況、確認状況が変わった | `Project_Specification.md` |
| 自動テストモジュールの開発・レビュー体制、要件レビュー、レビュー手順が変わった | `README.md` / `documents/Test_Automation_Development_Process.md` |
| 詳細な使い方、セットアップ手順、運用手順が変わった | `README.md` / セットアップ資料 |
| AI セッション間で引き継ぐべき設計判断の履歴、進捗、未解決事項、次の作業が変わった | `PROJECT_CONTEXT.md` |
| AI に守らせる作業ルール、禁止事項、テスト方針が変わった | `AGENTS.md` |
| Claude Code 向けの入口や補足ルールが変わった | `CLAUDE.md` |
| Codex / Claude Code 共通ルールが変わった | `documents/ai/AI_Working_Rules.md` |
| AI ツールの設定例や個人設定との境界が変わった | `documents/ai/Tool_Configuration_Guide.md` / `.codex/` / `.claude/` |
| レビュー、引き継ぎ、AI 作業で参照する URL が変わった | `Project_Specification.md` / `PROJECT_CONTEXT.md` / `AGENTS.md` |

## 運用方針

- 重要な判断や前提はチャットだけに残さず、該当する文書へ反映する
- 長い詳細情報は重複させず、最も適した文書に集約してリンクする
- レビュー、引き継ぎ、AI 作業で参照する URL は、タイトル付きリンクだけにせず、該当文書の参考 URL 欄に `https://example.com/...` のように URL 文字列が見える形で記録する
- `PROJECT_CONTEXT.md` には短く継続利用できる情報だけを残す
- 秘匿情報、パスワード、トークン、個人情報はどの文書にも記載しない
- テンプレートは利用先プロジェクトの実態に合わせて調整する

## 想定利用者

- AI 支援開発を行う開発者
- 自動テスト開発を行う開発者
- プロジェクトをレビューする担当者
- 複数セッションにまたがって AI と開発を進めるチーム
- 既存プロジェクトのドキュメント構成を整理したい保守担当者

## メンテナンス

テンプレートの改善時は、各文書の役割が重複しすぎないように確認します。
特に、上位の目的、要件、対象範囲、主要導線は `README.md`、現在仕様は `Project_Specification.md`、使い方は `README.md` やセットアップ資料、AI 引き継ぎ情報と未解決事項は `PROJECT_CONTEXT.md`、複数ツールで共有する AI 作業ルールは `documents/ai/AI_Working_Rules.md` に集約する方針を維持します。`AGENTS.md` と `CLAUDE.md` は、それぞれの AI ツールから共通ルールへ入るための入口として扱います。
