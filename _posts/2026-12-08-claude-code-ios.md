---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-08"
date: 2026-12-08 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- [Claude Code v2.1.336（2026-12-03）](https://claudekit.io/en/updates/claude-code-2-1-336/) — Enterprise Admin Console からフック・ステータスラインの設定を Claude Code に一括適用できるようになった。Bedrock sign-in にも対応し、182 件の変更・114 件のバグ修正を含む大型リリース。iOS チームで Enterprise プランを利用している場合、個々の Mac で `.claude/settings.json` を配布する手間を組織側で一元管理できる。

## 🛠 GitHub の動き

- [getsentry/MobileBuildMCP v2.7.1](https://github.com/getsentry/MobileBuildMCP/releases/tag/v2.7.1) — XcodeBuildMCP が **MobileBuildMCP に正式改名**（2026-09-23）。npm パッケージ名は `mobilebuildmcp`、環境変数プレフィックスは `MOBILEBUILDMCP_*`、設定ディレクトリは `.mobilebuildmcp/config.yaml` にそれぞれ変更された。旧 `xcodebuildmcp` パッケージは v2.7.0 でフリーズ済みなので、以降の修正を受け取るには移行が必須。`claude mcp remove xcodebuildmcp` → `npx -y mobilebuildmcp@latest mcp` への切り替えが推奨手順。

## 📝 日本語コミュニティ

- [Xcode 27 の公式スキルを Claude Code から使ってみた（DevelopersIO / Classmethod、2026-09-30）](https://dev.classmethod.jp/articles/xcode-agent-skills-claude-code/) — Xcode 27 に同梱された公式 Agent Skills を Claude Code プラグインとして読み込む手順を検証。環境変数を設定するだけで起動時に自動ロードされ、`swiftui-whats-new-27` スキルを使うと iOS 27 の新 API パターンが優先的に生成される点が実例付きで紹介されている。12/07 掲載の Qiita/BlueEventHorizon 記事と合わせて読むと評価軸が揃う。

- [Claude Code の Agent Skills で iOS アプリの多言語対応を自動化する（DevelopersIO / Classmethod）](https://dev.classmethod.jp/articles/xcstrings-ai-localization-with-claude-code/) — `.xcstrings` ファイルを XLIFF にエクスポートし、スキル経由で Claude Code に AI 翻訳させて差分だけインポートするフローを解説。TestFlight ローカライズ前のチェックリスト自動化にも応用でき、**翻訳コスト削減と品質維持を両立させる CI パイプライン**の設計例として参考になる。

## 🌐 海外コミュニティ / Tips

- [I Vibe-Coded an iOS Debug Tool That Lets Claude Code Drive My App（DEV Community / foxgem）](https://dev.to/foxgem/i-vibe-coded-an-ios-debug-tool-that-lets-claude-code-drive-my-app-2295) — Claude Code の MCP ツール呼び出し → macOS 上の MCP サーバー → HTTP リクエスト → iproxy 経由 USB → iPhone 内の軽量 HTTP サーバーという**実機をリモート操作するデバッグツール**をほぼ全コード Claude Code に書かせた実験記事。iOS 側のコードはすべて `#if DEBUG` ブロックに閉じ込めており、本番バイナリに影響しない設計が参考になる。

- [How I Shipped a Production iOS App Solo with Claude（DEV Community / sahil_kat）](https://dev.to/sahil_kat/how-i-shipped-a-production-ios-app-solo-with-claude-26l3) — CLAUDE.md に「iOS 17+ ターゲット」「Swift 6.0」「SwiftUI ファースト」などのプロジェクト文脈を明記し、さらに「意見を述べること」と指示することで Claude Code の回答が大きく改善したと報告。**決断回避な応答はプロジェクト文脈不足のサイン**という視点は、iOS 専用 CLAUDE.md を書く際の基準になる。

## 💡 今日のおすすめ実践 Tip

**XcodeBuildMCP を使っているなら今すぐ MobileBuildMCP へ移行する**

旧 `xcodebuildmcp` パッケージは v2.7.0 でフリーズされており、今後のバグ修正・新機能はすべて `mobilebuildmcp` にのみ入る。移行手順は次の 3 ステップで完結する。

```bash
# 1. 旧パッケージをアンインストール
npm uninstall -g xcodebuildmcp

# 2. 新パッケージをインストール
npm install -g mobilebuildmcp@latest

# 3. Claude Code の MCP 設定を更新
claude mcp remove xcodebuildmcp
claude mcp add mobilebuildmcp -- npx -y mobilebuildmcp@latest mcp
```

`.claude/settings.json` に環境変数を書いている場合は `XCODEBUILDMCP_*` を `MOBILEBUILDMCP_*` に変更する。プロジェクト設定ファイルも `.xcodebuildmcp/config.yaml` から `.mobilebuildmcp/config.yaml` に移動が必要。

旧名のまま参照しているスキルやフックがあれば合わせて更新する。まず `grep -r "xcodebuildmcp" .claude/` で残骸を検索すると抜け漏れが防げる。
