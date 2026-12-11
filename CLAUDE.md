# CLAUDE.md

## 役割

公開 `worklog` CLI の実装と開発規約のみを管理する。予定・優先順位・進捗・引き継ぎは業務管理リポジトリで扱う。

## ビルドとテストの規約

- CLI の実動作確認には `go build -o worklog .` でバイナリを再ビルドする。
- **project 層の単体テスト**: storage の 3 interface にモックを注入し、`t.Run()` サブテスト形式で書く (テーブル駆動テストは使わない。典型例: `internal/project/manager_test.go`)。
- **cmd 層のテスト**: `ExecOptions.Writer` に `bytes.Buffer` を注入して出力を検証する (`json_test.go` / `timeline_test.go` 参照)。
- **統合テスト**: `main_test.go` は `os.Args` を直接書き換えてルートの `run()` をスモークテストする。

## アーキテクチャ規約

- 依存の組み立て (DI) は `main.go` に一本化し、各層は interface 経由で疎結合にする。
  - `cmd` → `project.ProjectManager` (interface)、`ui`
  - `project` → `storage.{Current,Log,Tag}Storage` (interface)、`domain`
  - `storage` / `ui` → `domain`
- `storage.LogEntry` は `domain.LogEntry` の型エイリアス (`=`) とする。
- 時刻を扱う操作は `NewAt` / `SwitchAt` / `StopAt` の `At` 版に一本化し、cmd 層から `time.Now()` を渡す (`New` / `Switch` / `Stop` は置かない)。
- プロジェクト名・タグ名のバリデーション (パストラバーサル対策・長さ制限を含む) は `internal/storage/validation.go` に置き、cmd 層から呼ぶ。
- UI 層はカラー出力を使わない。ボックス描画・`FormatDuration`・`GetTerminalWidth`・レスポンシブ幅 (`minContentWidth=44`〜`maxContentWidth=80`)・ダッシュボードの 2 カラム分割は `internal/ui/display.go` に集約する。

## データフォーマット

- **current ファイル** (`~/.local/state/worklog/YYYY/MM/DD/current`): タブ区切り `ProjectName\tTagID`。`internal/project/manager.go` の `parseCurrent()` で解析する。
- **ログファイル** (同ディレクトリの `ProjectName.log`): `YYYY/MM/DD HH:MM:SS\tstart|stop\tTagID`。アクションは `start` / `stop` のみで、`calculateSessions()` でセッションを集計する。
- **tags.json**: `{"tags":[{"id":1,"name":"開発"}],"nextID":2}`。パス解決の優先順は `WORKLOG_TAGS_FILE` > `XDG_CONFIG_HOME/worklog/tags.json` > `~/.config/worklog/tags.json`。

## グローバルフラグと JSON モード

```bash
worklog --json <command>            # JSON/NDJSON 出力 (--no-interactive も自動有効化)
worklog --no-interactive <command>  # 対話 UI を無効化 (引数不足時はエラー)
```

- パースは `internal/cmd/options.go` の `ParseGlobalFlags(args)` が担い、`ExecOptions{JSONMode, NoInteractive, Args}` を各ハンドラへ渡す。
- `--json` 時の出力形式 (`internal/cmd/json_output.go`):
  - `status`: `{"status": {...}, "summaries": [...]}` (単一 JSON)
  - `list` / `timeline`: 1 行 1 件の NDJSON
  - `new` / `switch` / `stop`: `{"action": "...", "project": "...", ...}`
  - エラー: `{"error": "ERROR_CODE", "message": "..."}`
- **`HandledError` パターン**: cmd 層が JSON エラーを出力済みの場合は `HandledError{}` を返す。`main.go` はこの型を受け取っても stderr へ重複出力しない。

## コマンド追加手順

1. `internal/cmd/<command>.go` にハンドラ (`handle<Command>(manager, opts ExecOptions) error`) を追加する。
2. `internal/cmd/root.go` の `switch` 文に `case "<command>"` を追加する。
3. 表示が必要なら `internal/ui/render_<command>.go` を追加し、`display.go` の共有ヘルパーを使う。
4. JSON 出力が必要なら `internal/cmd/json_output.go` に変換関数を追加する。
5. `internal/ui/render_misc.go` の `RenderHelp` にコマンド説明を追記する。
