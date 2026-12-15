---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-16"
date: 2026-12-16 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート
- 最新リリースは引き続き v2.1.346（12/11 既報）。12/16 時点で新規 Claude Code リリースは確認されず。
- iOS 27.3 RC が 12/7 にリリース。コード内に Conversational Apps フラグが確認され、**Claude と ChatGPT が HomeView（Apple の $299 スマートディスプレイ）に対応する可能性**が浮上（[iOS 27.3 code points to ChatGPT and Claude coming to Apple's HomeView — mlq.ai、2026-12-07](https://mlq.ai/news/ios-273-code-points-to-chatgpt-and-claude-coming-to-apples-homeview/)）。iOS 26.4 で CarPlay 向けに開放された Conversational Apps カテゴリを再利用する設計で、Apple は未公表。iOS 開発者にとっては HomeView 対応を見据えた音声 UI 設計の先行検討タイミングかもしれない。

## 🛠 GitHub の動き
- [mcs-cli/ios](https://github.com/mcs-cli/ios) — MobileBuildMCP をバックエンドに据えた iOS 向け Claude Code テックパック。`mcs sync` で `.xcodeproj`/`.xcworkspace` を自動検出し、セッション開始時にブート済みシミュレータの UUID を Hook で通知する設計。Apple ドキュメント検索には Sosumi MCP を利用。`xcodebuild` / `simctl` の直接呼び出しを禁止し、MobileBuildMCP 経由に統一するルールをプロジェクトテンプレートに明文化している点が特徴。`mcs doctor` でセットアップ状況を一括確認できる。
- [iostephano/ios-claude-plugins](https://github.com/iostephano/ios-claude-plugins) — **Swift concurrency・SwiftUI パフォーマンス・アクセシビリティ・セキュリティ**の 4 観点を 1 本の `review-ios` スキルにまとめた iOS レビュープラグイン。git 操作はすべて読み取り専用に制限されており、外部 diff ドライバーも無効化。評価フィクスチャと実行結果サンプルが付属し、プラグイン品質の検証が可能。MIT ライセンス。
- [apexbymanish/claude-ai-agents-ios](https://github.com/apexbymanish/claude-ai-agents-ios) — アーキテクチャ・テスト・メモリ/パフォーマンス・UX・セキュリティ・App Store 審査・Tuist など **15 専門サブエージェント**と 11 スキルを束ねた iOS 特化エージェント集。要求内容から Claude Code が自動的にエージェントを選択する設計。報告書には `ASSUMPTION`〜`HUMAN_VERIFICATION` の 7 段階根拠タクソノミーが付与され、「修正済み」「高速化」などの主張に証拠を紐付ける仕組みが組み込まれている。Maestro・AXe を使うランタイムエージェント 4 本はシミュレータ上で実際にアプリを動かして計測する。

## 📝 日本語コミュニティ
- 該当なし（12/16 時点で新規の Zenn / Qiita 記事を確認できず）

## 🌐 海外コミュニティ / Tips
- [Claude Code on Linux driving a cloud iPhone simulator: the call trace and two misses（DEV Community / mobilebox、2026-12-15）](https://dev.to/mobilebox/claude-code-on-linux-driving-a-cloud-iphone-simulator-the-call-trace-and-two-misses-2888) — Mac なし Linux 環境から hosted MCP 経由でクラウド iOS シミュレータ（iOS 26.5、iPhone 17e）を操作した全行程レポート。1 ランク $0.044 / 約 1 分 28 秒。**Miss 1**: Safari コールドスタートが `wait_for` 20 秒をオーバーしタイムアウト。**Miss 2**: TodoMVC 入力フィールドへのテキスト入力がサイレント失敗。UIElement の observe は座標ではなくラベル番号で動作するため tap 精度は高い一方、`type` 操作のリトライが必要な場面が残ると指摘。著者は Mobilebox の開発者のため価格比較は参考程度に。
- [I Vibe-Coded an iOS Debug Tool That Lets Claude Code Drive My App（DEV Community / foxgem、2026-07-29）](https://dev.to/foxgem/i-vibe-coded-an-ios-debug-tool-that-lets-claude-code-drive-my-app-2295) — Claude Code → FastMCP サーバー → `iproxy` USB トンネル → アプリ内 `AppDebugServer`（Network.framework 製 HTTP サーバー）という 4 段チェーンで実機 iOS アプリを操作するアーキテクチャ実装録。iOS では `NWListener` がループバックにしかバインドできないため USB トンネルが必須。要素特定は座標タップではなく `.debugAction(...)` レジストリ方式（表示中のビューのみ登録）を採用し精度向上。全 iOS コードは `#if DEBUG` 内に閉じており本番ビルドにサーバーは含まれない。

## 💡 今日のおすすめ実践 Tip
**実機をクラウドシミュレータより優先し、タイムアウトには段階的 retry を設定する**

クラウド iOS シミュレータでは Safari コールドスタートや SwiftUI テキストフィールドへの `type` 操作がサイレント失敗することが DEV Community の実験で確認されている。CLAUDE.md に `wait_for` のデフォルトタイムアウトを「アプリ起動 ≥ 15s は observe+retry に切り替える」と明示しておくと、無駄な再実行を減らせる。実機検証が可能な場合は foxgem の USB トンネル方式（`iproxy` + FastMCP + 実機内 HTTP サーバー）が精度面で優位。すべてのデバッグ用サーバーコードは `#if DEBUG` に閉じることを忘れずに。
