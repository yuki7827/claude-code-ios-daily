---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-14"
date: 2026-12-14 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で新規の公式アップデートは確認できず）

## 🛠 GitHub の動き

- [AbleVarghese/ios-claude-toolkit](https://github.com/AbleVarghese/ios-claude-toolkit) — iOS/Swift 向けに特化した 22 本の Claude Code スキル集。TDD ゲート（Red-Green-Refactor 強制）・Stripe/Supabase 連携・OWASP 10 カテゴリのセキュリティレビューを含む「実戦投入済み」と謳う構成。MIT ライセンス。iOS セキュリティ要件が厳しいプロジェクトで OWASP 観点のコードレビューを自動化したい場合の出発点になる。

- [tarunyadav1/ios-app-lifecycle](https://github.com/tarunyadav1/ios-app-lifecycle) — SwiftUI / Xcode / TestFlight / App Store / ASO / RevenueCat をカバーする 16 本のスキル + XcodeBuildMCP をセットにしたプラグイン集。スキルとビルド MCP を 1 つのリポジトリにまとめた「全工程まとめて入れる」設計で、フルサイクル自動化を試みる個人開発者向け。Claude Code と Codex の両方に対応している。

- [johnrogers/claude-swift-engineering](https://github.com/johnrogers/claude-swift-engineering) — Swift 6.2 + TCA（The Composable Architecture）+ SwiftUI のコードベースを対象に、設計・実装・ドキュメント・テストを担当するエージェントとスキルのコレクション。AI ツールが古い TCA パターンを生成しがちな問題に対し、TCA 1.7 以降の書き方に限定する制約を明示的にスキル定義に組み込んでいる点が特徴。

## 📝 日本語コミュニティ

- [Claude Code + Cursor で iOS モバイルアプリ開発環境を整える（Zenn / solar）](https://zenn.dev/solar/articles/6a2c9ffaf9fe16) — Xcode 連携から CLAUDE.md 設計、Cursor との役割分担まで iOS 開発環境のセットアップ手順をまとめた記事。MCP ブリッジを使わずに `xcodebuild` コマンド直接呼び出しで Claude Code にビルドさせるシンプルな構成から始め、必要に応じて MCP に移行するステップアップ型の解説になっている。

## 🌐 海外コミュニティ / Tips

- [Testing iOS Apps with Claude Code: 81% Context Reduction（ai-muninn.com）](https://ai-muninn.com/en/blog/claude-code-ios-testing-bpstracker) — BPS Tracker アプリのテストで、スクリーンショット優先から**アクセシビリティツリー（ui_describe_all）優先**に切り替えたところ、コンテキスト使用量を 81% 削減（81,290 KB → 15,215 KB）しながら速度と安定性も向上したという実践報告。ボタンの活性状態・ラベル値・モーダル表示確認などの**状態検証**はテキスト記述で十分であり、スクリーンショットはレイアウトバグ・色・アニメーション・アクセシビリティラベル欠落の確認時に限定するという使い分けを CLAUDE.md で明文化するのが肝。

- [An afternoon of iOS perf work with Claude in the loop（DEV Community / carlosperc）](https://dev.to/carlosperc/an-afternoon-of-ios-perf-work-with-claude-in-the-loop-42eg) — MCP でシミュレータを制御しながら Claude Code に Time Profiler・Memory Graph CLI を操作させ、iOS アプリのパフォーマンス調査をエンドツーエンドで行った実践記。Instruments を手動で起動する代わりに、Claude Code に「フレームドロップが出る画面まで自分でタップして計測してまとめろ」と指示する手法が紹介されている。再現性のある問題には有効だが、ランダムなメモリスパイクなど非決定的な問題は Claude Code のループ検出が誤動作するリスクがあると注意喚起している。

## 💡 今日のおすすめ実践 Tip

**iOS テストは「スクリーンショット禁止・アクセシビリティツリー優先」をデフォルトにする**

ai-muninn の実験が示したように、ボタンのタップ可否・テキストラベルの値・モーダルの有無といった状態検証であれば、スクリーンショットではなくアクセシビリティツリーの取得で十分な情報が得られる。画像解析はテキスト解析の数十倍のコンテキストを消費するため、テスト実行のたびにコストが積み上がる。

CLAUDE.md に次の 1 行を追加するだけで大幅なコスト削減が期待できる：

```
# Testing
UI state verification（button enabled/disabled, label text, modal presence）は
スクリーンショットではなく ui_describe_all または xcrun simctl ui で取得すること。
スクリーンショットはビジュアルレイアウト確認・色・アニメーション・
アクセシビリティラベル欠落の確認時のみ使用する。
```

TCA を使ったアプリでは今日紹介した `johnrogers/claude-swift-engineering` のスキルと組み合わせることで、「古い TCA パターン生成」と「テストコストの膨張」という 2 つの典型的な問題を同時に抑制できる。
