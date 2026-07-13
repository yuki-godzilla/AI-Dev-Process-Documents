# AI ツール設定ガイド

## 設定の分け方

個人設定とプロジェクト設定を分ける。

| 種類 | 例 | 管理方針 |
| --- | --- | --- |
| 個人設定 | `~/.codex/config.toml` | 端末ごとに管理し、リポジトリへコピーしない |
| Codex の共有候補 | `.codex/config.toml.example` | 移植可能な既定値だけを例として管理する |
| Claude Code の指示 | `CLAUDE.md` | プロジェクトの入口として管理する |
| Claude Code の設定例 | `.claude/settings.json.example` | 権限・フックなど、チームで共有できるものだけを例として管理する |
| 共通 AI ルール | `documents/ai/AI_Working_Rules.md` | ツール間で共有するルールの原本とする |

## この環境から抽出した設定

現在の `C:\Users\okuma\.codex\config.toml` には、モデル、推論強度、承認ポリシー、ワークスペース書き込みのサンドボックス、Web 検索、サービス階層、機能フラグなどの設定がある。
一般化できる値を `.codex/config.toml.example` に反映している。
モデル名は環境や契約で利用可能な値が異なるため、例では未指定にしている。

## 共有してはいけない設定

- `notify` の実行ファイルパス
- `windows` の端末固有設定
- `[projects.*]` の trust 設定
- プラグインのキャッシュ・インストールパス
- MCP のコマンド、ランタイムパス、環境変数
- API キー、トークン、認証情報

## 利用先プロジェクトへの導入

1. `AGENTS_Template.md` を `AGENTS.md` としてコピーする。
2. `CLAUDE_Template.md` を `CLAUDE.md` としてコピーする。
3. 必要な場合だけ `.codex/config.toml.example` をプロジェクト設定へ反映する。
4. 必要な場合だけ `.claude/settings.json.example` を `settings.json` の雛形として使用する。
5. 共通 AI ルールを `documents/ai/AI_Working_Rules.md` にコピーする。
6. 秘密情報と端末固有パスがないことを確認する。
