---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-01"
date: 2026-12-01 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で v2.1.332（2026-11-25）以降の新規リリースは確認できず。引き続き v2.1.332 が最新版）

## 🛠 GitHub の動き

- 該当なし（本日時点で直近 5 投稿と重複しない iOS 関連の新規 Issue / PR は確認できず）

## 📝 日本語コミュニティ

- [Claude Code の Agent Skills で iOS アプリの多言語対応を自動化する（xcstrings → XLIFF → AI翻訳）（Classmethod）](https://dev.classmethod.jp/articles/xcstrings-ai-localization-with-claude-code/) — `xcstrings-localize` スキルを自作し、**xcstrings エクスポート → AI 翻訳 → XLIFF インポート**のループを Claude Code から自動実行する手法を紹介。スキルの制約設計として「`<source>` 要素・`id`・`original` 属性は変更禁止」「`%@` などフォーマット指定子は原文そのまま」をプロンプトに埋め込み、Xcode インポート時のエラーを防ぐ工夫が実践的。多言語対応の手作業コストを大幅削減できるフローとして参考になる。

## 🌐 海外コミュニティ / Tips

- [Automating Multilingual Support for iOS Apps with Claude Code's Agent Skills（Classmethod）](https://dev.classmethod.jp/en/articles/xcstrings-ai-localization-with-claude-code/) — 上記の英語版。同記事の調査過程で **`xcstrings-mcp`（Rust 製 MCP サーバー、crates.io で v1.3.1 公開）** も発見。XLIFF エクスポート・インポートをツールとして公開し、Claude Code からのロケール操作リクエストを自動トリガーする設計。スキルではなく MCP 経由での多言語対応自動化という別アプローチとして注目できる。

- [Claude Code Desktop でシミュレーターを操作して App Store スクショを撮ったらトークン消費が大変だった（Classmethod / 2026-08-31）](https://dev.classmethod.jp/en/articles/claude-code-ios-simulator-screenshot-fastlane/) — Claude Code Desktop からシミュレーターを直接インタラクティブ操作してスクリーンショットを撮影したところ、**1 ロケール分だけで Claude Pro の 5 時間上限の約 38% を消費**。解決策として、撮影は XCUITest + シェルスクリプトに任せ、フレーム合成と文字入れは `fastlane frameit` で行うハイブリッド構成に移行。インタラクティブ操作は「試行錯誤型の UI バグ修正」に特化させ、定型スクリーンショット撮影はスクリプト化する役割分担が実務的アドバイス。Desktop での操作コストを意識した設計の参考事例。

- [Apple Sets an April 2027 SDK Deadline for iOS, iPadOS, tvOS, visionOS and watchOS（MacObserver）](https://www.macobserver.com/news/april-2027-sdk-requirement-five-platforms/) — Apple が **2027 年 4 月以降は Xcode 27 SDK（iOS 27 以上）でビルドされたアプリのみ App Store Connect へのアップロードを受け付ける**と正式発表。macOS は現時点で対象外。Claude Code + MobileBuildMCP / `xcrun mcpbridge` を使った CI/CD パイプラインでは、ビルドホストの Xcode を 27.2 以上（12 月リリース予定の 27.3 正式版も候補）に移行しておく計画が必要になる。

## 💡 今日のおすすめ実践 Tip

**`xcstrings-mcp` + Claude Code スキルで iOS ローカライズを 1 コマンド自動化する**

Classmethod 記事が紹介した `xcstrings-localize` スキルと `xcstrings-mcp`（Rust 製 MCP サーバー）を組み合わせると、ローカライズの主要工程をほぼ自動化できる。

基本フロー：

1. Claude Code に「`Localizable.xcstrings` を日本語・フランス語・スペイン語に翻訳して」と自然言語で指示
2. `xcstrings-mcp` が Xcode の XLIFF エクスポートを自動実行し、翻訳対象テキストを抽出
3. Claude がアプリの文脈を踏まえた翻訳を生成（CLAUDE.md にアプリの概要を書いておくと精度向上）
4. `xcstrings-mcp` が翻訳済み XLIFF を Xcode にインポートして完了

**スキル or CLAUDE.md に明記すべき制約（Xcode インポートエラー防止）:**
- `<source>` 要素と `id`・`original` 属性は変更しない
- `%@`・`%1$@`・`%d` などのフォーマット指定子は原文をそのまま保持する
- URL・商標・メールアドレスは翻訳しない

```jsonc
// .claude/settings.json の設定例
{
  "skills": ["xcstrings-localize"],
  "mcpServers": {
    "xcstrings": {
      "type": "stdio",
      "command": "xcstrings-mcp",
      "args": ["--project", "./MyApp.xcodeproj"]
    }
  }
}
```

2027 年 4 月の Xcode 27 SDK 必須化を前に、既存アプリのロケール追加も Claude Code で効率化しておくと移行コストを抑えられる。
