---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-11-29"
date: 2026-11-29 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で直近 5 投稿と重複しない新規公式リリース・ブログ投稿は確認できず）

## 🛠 GitHub の動き

- [[BUG] disableSideloadFlags breaks Xcode's built-in Claude agent（anthropics/claude-code #111773）](https://github.com/anthropics/claude-code/issues/111773) — **Enterprise/Team 環境で `disableSideloadFlags: true` を設定すると、Xcode の Coding Assistant が新規会話を開始できなくなる**バグ（2026-11-23 報告）。Xcode は起動時に `--plugin-dir` と `--mcp-config` フラグを付けて Claude CLI を呼び出すが、このフラグがポリシーに引っかかりエージェントが即座に終了する。既存セッションは影響を受けないが新規会話はすべて失敗する。報告者はホストアプリ（署名済み Xcode.app）からの `--plugin-dir` を例外として信頼する仕組みの追加を提案している。**オフィシャルな回避策はなく、管理設定でフラグを解除するか Apple にも報告が必要**。

- [[BUG] Open in editor with Xcode ignores the file and line — only opens the workspace（anthropics/claude-code #110132）](https://github.com/anthropics/claude-code/issues/110132) — Claude デスクトップアプリで「Xcode で開く」を選ぶと、ファイルと行番号が無視されてワークスペースが開くだけになるバグ（2026-11-15 報告、根本原因の詳細解析付き）。ソース内の `LocalSessions_$_openInEditor` Xcode ブランチが `shell.openPath(projectFile)` を呼び出して即リターンしており、ファイルパスも行番号も捨てられている。報告者は **`xed -p <projectFile> -l <line> <file>`** で手動実行すると正しく動作することを確認し、このコマンドを使う修正案を提示。現状の回避策は Claude から出力されたパス:行番号を手動でコピーして `xed` で開くこと。

- [[BUG] Desktop app Code tab: MCP tool calls cut at 60s ignoring per-server timeout; with Xcode 27 build is cancelled（anthropics/claude-code #105524）](https://github.com/anthropics/claude-code/issues/105524) — Claude デスクトップアプリの Code タブで `xcrun mcpbridge` を使うと、**`timeout` 設定を無視してすべての MCP ツール呼び出しが 60 秒でカットされる**問題（2026-10-27 報告、2026-11-26 更新）。さらに Xcode 27.1 以降は `mcpbridge` が MCP キャンセル信号を尊重するため、**60 秒経過時点でビルドやテストラン自体が Xcode 側でキャンセル**される深刻な影響が追加された。大規模 iOS アプリのビルドや XCTest はほぼ確実に 1 分を超えるため `BuildProject` / `RunAllTests` が実質使用不可。現状の回避策は **ターミナルの `claude` CLI から実行する**（CLI では `timeout` 設定が尊重される）か、ビルドを手動で起動して結果を `.xcresult` バンドルから読ませる方法のみ。

## 📝 日本語コミュニティ

- 該当なし（本日時点で直近 5 投稿と重複しない iOS 関連の新規日本語記事は確認できず）

## 🌐 海外コミュニティ / Tips

- [MobileBuildMCP（旧 XcodeBuildMCP）Changelog — v2.7.1 でプロジェクト名変更（GitHub / getsentry）](https://raw.githubusercontent.com/getsentry/MobileBuildMCP/main/CHANGELOG.md) — **npm パッケージ名・CLI バイナリ・環境変数がすべて `mobilebuildmcp` に改名**。v2.7.1 では加えてビルド／テスト結果のスキーマが v2 → v3 に変更されており、バリデーターを固定している CI スクリプトがある場合は v3 への対応が必要（v2 との並行サポートを推奨）。インストールコマンドが `npx -y xcodebuildmcp@latest mcp` から `npx -y mobilebuildmcp@latest mcp` に変わっているため、既存の Claude Code 設定ファイルの確認を推奨。なお `claude mcp add XcodeBuildMCP` のエントリ名は任意のため変更不要。

## 💡 今日のおすすめ実践 Tip

**Desktop app の 60 秒 MCP タイムアウト問題を回避する：ビルド・テストはターミナルの CLI で**

Issue #105524 で報告されているとおり、Claude デスクトップアプリの Code タブでは `xcrun mcpbridge` の `timeout` 設定が無視され、60 秒でツール呼び出しがカットされる。Xcode 27.1 以降はこのカットがビルドのキャンセルにも繋がる。

**回避策は明快で、ビルドや長時間テストは `claude` CLI（ターミナル）から実行する**こと。CLI では `~/.claude.json` の `timeout` 設定が正しく機能する。

```jsonc
// ~/.claude.json
{
  "mcpServers": {
    "xcode": {
      "type": "stdio",
      "command": "xcrun",
      "args": ["mcpbridge"],
      "timeout": 1800000  // CLI ではこの設定が尊重される（30分）
    }
  }
}
```

用途ごとの推奨インターフェース：

| 操作 | 推奨インターフェース |
|------|---------------------|
| フルビルド・テストラン | ターミナルの `claude` CLI |
| SwiftUI プレビュー取得・設定変更 | デスクトップアプリ Code タブ（短時間操作なら OK） |
| `disableSideloadFlags` 環境での利用 | 管理者対応待ち or CLI のみ |

根本修正は Anthropic 側が Code タブのタイムアウトパスを修正するまで待つしかないが、`RunCodeSnippet` のような短時間ツールはデスクトップアプリでも問題なく動作する。
