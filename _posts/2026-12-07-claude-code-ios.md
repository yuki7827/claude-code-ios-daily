---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-07"
date: 2026-12-07 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- [Claude in Xcode — Apple 公式 Xcode プラグインが Claude Code マーケットプレイスに登録（2026-11-06）](https://anthropic.com/news/claude-in-xcode) — Anthropic の公式 Claude プラグインリストに Apple 製 Xcode プラグインが追加された。`/plugin install xcode@claude-plugins-official` でインストールでき、Xcode プロジェクトのビルド・テスト・SwiftUI プレビュー・シミュレータ操作・ビルドログ確認が Claude Code から行えるようになる。プラグインの実体はユーザーの Mac 上で `xcrun agent plugin path --plugin-format claude` を呼び出すコマンドで、Xcode 側の MCP サーバーを介して動作する。

## 🛠 GitHub の動き

- [greenstevester/fastlane-skill](https://github.com/greenstevester/fastlane-skill) — fastlane のセットアップ・Match による証明書管理・TestFlight への beta アップロード・App Store リリース・スクリーンショット撮影を自動化する Claude Code スキル集。`/beta`・`/release`・`/match`・`/setup-fastlane`・`/snapshot` の各コマンドが用意されており、fastlane 導入済みプロジェクトへのワンライン統合を想定している。macOS + Xcode CLI tools + Homebrew + fastlane が前提。[fastlane 本家の GitHub Discussions（2026-01-03）](https://github.com/fastlane/fastlane/discussions/29838) でも著者が紹介している。

- [tarunyadav1/ios-app-lifecycle](https://github.com/tarunyadav1/ios-app-lifecycle) — SwiftUI・Xcode・Simulator・testing・TestFlight・App Store・ASO・RevenueCat 対応の **16 スキル + XcodeBuildMCP 統合**をひとまとめにした Claude Code / Codex 対応プラグイン。リリーススキルには pre-flight チェックリスト・fastlane アーカイブ・TestFlight 提出・App Review 申請のステップが含まれており、iOS アプリのライフサイクル全体をカバーする設計になっている。

## 📝 日本語コミュニティ

- [Xcode26.3 でMCPが追加されClaude CodeからSwiftUIのレンダリングができるようになった（Zenn / zaico）](https://zenn.dev/zaico/articles/98a1528d07d195) — Xcode 26.3 付属の MCP サーバー（`xcrun mcpbridge`）を Claude Code に登録することで、CLI から SwiftUI Preview をレンダリングしてスナップショット取得が可能になった手順を解説。開発中の画面をターミナルを離れずに視覚確認できるため、UI 修正サイクルが大幅に短縮される。ペッパボ記事（12/06 掲載）と組み合わせると接続から活用まで一通り理解できる。

- [Xcode 同梱の Apple 公式スキル: 評価と使いどころ（Qiita / BlueEventHorizon）](https://qiita.com/BlueEventHorizon/items/e2874980d3c9c416adc5) — Xcode 27.2 に付属する Apple 公式 Agent Skills を Claude Code で実際に使い、スキルごとに有用性を評価した実践レポート。`swiftui-specialist` スキルが SwiftUI コーディング支援として特に高評価で、最新の API パターン生成と deprecated API 抑制効果が顕著とのこと。スキルの選択基準と実務で有効なユースケースが具体的にまとめられている。

- [App Store用スクリーンショットをClaude Codeのシミュレーター直接操作で作るのは不経済だったのでスクリプト化で解決した（DevelopersIO / Classmethod）](https://dev.classmethod.jp/articles/claude-code-ios-simulator-screenshot-fastlane/) — Claude Code Desktop でシミュレータを直接操作して App Store 向けスクリーンショットを 1 ロケール分生成しただけで **Claude Pro の 5 時間上限の約 38%** を消費したことを報告した実験記事。解決策は XCUITest + 処理スクリプトによるサブエージェント化で、シミュレータ操作をインタラクティブに行わずバッチ処理に切り替えた。デバイスフレームの自動合成とタグライン追加まで含めた一連の流れも紹介されている。

## 🌐 海外コミュニティ / Tips

- [Apple's Xcode Plugin Joins Claude Code's 317-Plugin Lineup（FourWeekMBA）](https://fourweekmba.com/ai-apples-xcode-plugin-joins-claude-codes-317-plugin-lineup/) — Apple 公式 Xcode プラグインの Claude Code マーケットプレイス登録を受けたまとめ記事。プラグインの仕組み（`xcrun agent plugin path` 経由で Xcode の MCP サーバーを呼び出す）と、コミュニティ製の xClaude Plugin や XcodeBuildMCP との使い分けについて整理されている。

- [Apple releases official Xcode plugin for Claude Code: build and test iPhone apps from the agent（iPhoneWired）](https://iphonewired.com/news/1200319/) — 一般ユーザー向けに Apple の Xcode プラグイン追加を速報した記事。インストール手順（`/plugin install xcode@claude-plugins-official`）と対応機能（ビルド・テスト・SwiftUI プレビュー・シミュレータ操作）をわかりやすく解説しており、Claude Code を使っていても「プラグインで何が変わるか」を素早く把握するのに適している。

## 💡 今日のおすすめ実践 Tip

**App Store スクリーンショット生成は「直接操作」より「スクリプト化」がコスト効率◎**

Classmethod の実験が示したように、Claude Code Desktop からシミュレータをインタラクティブに操作してスクリーンショットを撮るのは **トークン消費が非常に高い**（1 ロケール分でプランの 38%）。多言語・多端末サイズのスクリーンショットを定期的に撮る場合は、最初から XCUITest + fastlane の `snapshot` コマンドをスクリプト化し、Claude Code にはその実行と成果物確認だけを任せる設計が現実的だ。

```markdown
## スクリーンショット生成の方針（CLAUDE.md）
- 開発中の UI 確認: Claude Code Desktop のシミュレータ直接操作（1〜2 画面まで）
- App Store 提出用の全スクリーンショット: fastlane snapshot + サブエージェントで自動バッチ実行
  - snapshot コマンドは xcrun simctl の直接操作より最大 90% コスト削減
  - デバイスフレーム合成は fastlane frameit または ImageMagick スクリプトで行う
- スクリーンショット生成は必ず専用スクリプトを経由し、Claude に UI を直接タップさせない
```

新たに登録された Apple 公式 Xcode プラグイン（`/plugin install xcode@claude-plugins-official`）はビルド・テスト・プレビュー確認で活躍するが、App Store 向け大量スクリーンショットには greenstevester/fastlane-skill の `/snapshot` コマンドと組み合わせるのがベストプラクティスになりそうだ。まず既存プロジェクトで `fastlane snapshot init` を実行し、ベースラインの Snapfile を Claude Code に整備させるところから始めると導入コストが低い。
