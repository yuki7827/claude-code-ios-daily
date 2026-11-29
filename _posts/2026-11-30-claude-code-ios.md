---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-11-30"
date: 2026-11-30 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- [Claude Opus 4.8 の Fast Mode が本日（2026-11-30）廃止（Anthropic / Claude Code Docs）](https://code.claude.com/docs/en/fast-mode) — Claude Code で `/fast` を使いながら Opus 4.8 を選択していた場合、本日以降リクエストがエラーになる。Opus 4.8 の標準速度は引き続き利用可能。**移行先は Opus 5.5**（Fast Mode 利用時は約 20% 安価）。iOS の CI/CD パイプラインや自動化スクリプトで `claude-opus-4-8` + Fast Mode を組み合わせて呼び出している箇所は今日中に `claude-opus-5-5` へ移行が必要。

## 🛠 GitHub の動き

- 該当なし（本日時点で直近 5 投稿と重複しない iOS 関連の新規 Issue / PR は確認できず）

## 📝 日本語コミュニティ

- [Claude Code標準SkillをiOSアプリ開発でどう使うか：公式ドキュメントを根拠に整理する（Qiita / 4q_sano）](https://qiita.com/4q_sano/items/0ecf0fc7353d751f601c) — `/code-review`・`/batch`・`/check` など Claude Code に組み込まれている標準スキルを iOS 開発のどのフェーズで活用するかを公式ドキュメントベースで整理した記事。Xcode ビルド前の差分レビューに `/code-review` を、複数ファイルの一括リファクタリングに `/batch` を使うフローが具体的に解説されている。

- [iPhone だけで iOS アプリ開発（Zenn / oikon）](https://zenn.dev/oikon/articles/dev-from-mobile) — Mac を持たずに iPhone と iPad だけで iOS アプリを開発・リリースするワークフローを実践した記録。Claude Code のクラウドセッション（Remote）をモバイルブラウザから操作し、ビルドと Simulator 確認は GitHub Actions に委ねるという構成。**Mac レスで App Store 申請まで完結させた体験**として参考になる異色の事例。

## 🌐 海外コミュニティ / Tips

- [Xcode 27.3 Beta 1 リリース：GitHub Copilot 統合・Swift Testing で UI テスト（MacRumors / 2026-11-04）](https://macrumors.com/2026/11/04/xcode-27-3-beta-new-features) — Xcode 27.3 Beta 1 がリリースされ、**Xcode の組み込みコーディングアシスタントに GitHub Copilot が追加**された（Xcode > Settings > Intelligence から有効化）。さらに **`XCUIAutomation` と Swift Testing を組み合わせた UI テスト**が書けるようになった（`XCTestCase` サブクラス不要で `@Test` マクロのみで記述可能）。Claude Code からのテスト自動生成にも Swift Testing 形式が使いやすくなる。正式リリースは 12 月予定（macOS Tahoe 26.6 / Swift 6.4 同梱）。

- [GitHub Copilot is now available in Xcode's coding assistant（GitHub Blog / 2026-11-04）](https://github.blog/changelog/2026-11-04-github-copilot-is-now-available-in-xcodes-coding-assistant) — GitHub 側のアナウンス。Xcode 27.3 Beta から Xcode 組み込みアシスタントで GitHub Copilot がパブリックプレビュー公開。Claude Code（`xcrun mcpbridge`）と Xcode 組み込みアシスタントは別経路だが、**Xcode の Intelligence 画面で複数エージェントを切り替えできる仕組みが整う**ため、用途に応じて Claude / Copilot / Codex を使い分けるワークフローが現実的になる。

- [Agentic AI Engineering Workflows for iOS in 2026（Level Up Coding）](https://levelup.gitconnected.com/agentic-ai-engineering-workflows-for-ios-in-2026-4150d709011d) — 2026 年現在の iOS 向けエージェント開発ワークフローを包括的にまとめた技術記事。ポイントは「**Xcode のネイティブ MCP サーバー（`xcrun mcpbridge`）と Claude Code をつなぎ、SwiftUI プレビュー画像をループ内で視覚確認させる**」という検証ループを最大の生産性向上と評価している点。複数 MCP サーバーの役割分担（前日の 11-27 記事参照）と合わせて読むと体系が整理しやすい。

## 💡 今日のおすすめ実践 Tip

**Xcode 27.3 Beta から Swift Testing + XCUIAutomation で UI テストを書いてみる**

Xcode 27.3 Beta 1 で追加された `XCUIAutomation` × Swift Testing 連携は、`XCTestCase` を継承せずに `@Test` マクロだけで UI テストを記述できる新スタイル。
Claude Code に UI テストを書かせる際に「Swift Testing 形式で書いて」と一言添えると、従来の `func testXxx()` パターンではなく `@Test` ベースのコードが生成される可能性がある。
ただし、**シミュレーター・実機でのテスト自動実行には MobileBuildMCP の `RunAllTests` を使う場合も `xcrun mcpbridge` 経由の場合も Beta 版 Xcode が必要**（現時点では Xcode 27.2 以下では利用不可）。

```swift
// 新スタイル（Xcode 27.3 Beta〜）— XCTestCase 不要
import Testing
import XCUIAutomation

@Suite("Login Flow")
struct LoginFlowTests {
    @Test func loginButtonTapsAndNavigates() async throws {
        let app = XCUIApplication()
        app.launch()
        try await app.buttons["ログイン"].tap()
        #expect(app.navigationBars["ホーム"].exists)
    }
}
```

Xcode 27.3 正式リリース（12 月予定）まではベータ環境での検証にとどめ、CI は Xcode 27.2 安定版を維持しておくのが安全。
