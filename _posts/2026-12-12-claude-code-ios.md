---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-12"
date: 2026-12-12 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- [Claude Code Advent Calendar 2026 on Qiita が進行中（12/1〜12/25）](https://qiita.com/advent-calendar/2026/claudecode) — Qiita の Claude Code 専用アドベントカレンダーが今年も開催中。12 日時点でスキル活用・MCP 連携・iOS 開発の実践記が並んでいる。iOS 開発者にとっては年末のノウハウ棚卸しとして参照価値が高い。公式リリースは引き続き v2.1.336 が最新（12/08 既報）。

## 🛠 GitHub の動き

- [ApptitudeLabs/claude-code-ios-dev-setup](https://github.com/ApptitudeLabs/claude-code-ios-dev-setup) — MobileBuildMCP（旧 XcodeBuildMCP）と Apple 公式 xcrun mcpbridge を両方セットアップする手順をワンストップにまとめたリポジトリ。ビルド・テスト・シミュレータ操作は MobileBuildMCP、SwiftUI Preview と ドキュメント検索は mcpbridge に役割を分けた推奨構成が示されており、MCP 移行をこれから始める iOS 開発者の出発点になる。

## 📝 日本語コミュニティ

- [Claude Code に iOS シミュレータを撮らせるなら sleep をやめて「READY」の目印を待つ（Zenn / joinclass）](https://zenn.dev/joinclass/articles/claude-code-ios-simulator-ready-marker) — `sleep 2` で待ってスクリーンショットを撮る実装では、アプリが起動直後にクラッシュしていても「撮影成功」で終わるという落とし穴を指摘。解決策はアプリ側に「画面が完全に描画されたら READY を出力する」目印コードを仕込み、Claude Code のスクリプトがその出力を待ってからスクリーンショットを実行する設計。シミュレータのタイミング問題で悩んだことがある人に刺さる実践 Tip。

- [iPhoneだけで iOS アプリ開発するワークフロー（Zenn / oikon — Claude Code Meetup Tokyo 発表記事）](https://zenn.dev/oikon/articles/dev-from-mobile) — Mac を手元に置かずに **GitHub Actions + Codex Cloud + Xcode Cloud + TestFlight** の組み合わせで iOS 開発を進めるワークフローを解説。PR を Claude Code か Codex Cloud に作成させ、CodeRabbit でレビュー、Xcode Cloud でビルド、TestFlight で配布という全工程を iPhone から操作する設計。著者は「タスクを小さく保つことが iPhone 開発の生命線」と結論。リモートワークやサブ端末での作業に応用できる。

- [Claude Code 標準 Skill を iOS アプリ開発でどう使うか：公式ドキュメントを根拠に整理する（Qiita / 4q_sano）](https://qiita.com/4q_sano/items/0ecf0fc7353d751f601c) — `/code-review`・`/batch` を Swift / Objective-C 混在プロジェクトで活用するユースケースを公式ドキュメントに沿って整理した記事。`/code-review` は `--fix` オプション付きで差分の自動修正に使い、`/batch` はスクリーンショット生成などの繰り返し処理に向くという使い分けが具体的に示されている。

## 🌐 海外コミュニティ / Tips

- [3 Xcode Coding Agents Compared in 2026: Claude vs Codex vs Gemini for iOS Teams（DEV Community / mr_manushukla）](https://dev.to/mr_manushukla/3-xcode-coding-agents-compared-in-2026-claude-vs-codex-vs-gemini-for-ios-teams-3alo) — Xcode 26.3 以降でネイティブに利用できる Claude Agent・Codex・Gemini（Xcode 26.6 追加）の 3 エージェントをビルド安定性・Swift Concurrency 対応・コンテキスト量・API コストで比較したレポート。Swift での生成精度は Python や Java と比べて全エージェントで低下する傾向があるとも指摘しており、iOS チームが MCP 連携か Xcode ネイティブどちらを選ぶかの判断材料になる。

- [Best MCP Servers for iOS App Developers（2026）— Choose Capabilities, Then Minimize Authority（applaunchflow.com）](https://www.applaunchflow.com/blog/best-mcp-servers-ios-app-developers-2026) — 2026 年時点の iOS 開発向け MCP サーバーを「必要な能力だけ渡す最小権限原則」の観点で整理した比較記事。ビルド・テスト用の MobileBuildMCP、シミュレータ操作専用の ios-simulator-mcp、App Store Connect API ラッパー、Firebase MCP、Sentry MCP の役割分担を提案。サーバーを詰め込みすぎるとツール名衝突でエージェントの選択精度が下がると注意喚起しており、スリムな構成を勧めている。

## 💡 今日のおすすめ実践 Tip

**シミュレータのスクリーンショットは `sleep` を捨てて「READY マーカー」方式に移行する**

`sleep N` で待ってからスクリーンショットを撮る方式では、アプリが起動直後にクラッシュしていても「正常に撮影した」と判断されてしまう。joinclass の記事が提案する READY マーカー方式は次の 2 ステップで実装できる。

```swift
// AppDelegate または SceneDelegate の起動完了時に出力
print("READY")
```

```bash
# Claude Code スクリプト側（MCP ツールを呼ぶ前に READY を待つ）
# シミュレータのログを tail し READY が出たら撮影する疑似コード例
xcrun simctl spawn booted log stream --predicate 'eventMessage == "READY"' | head -1
xcrun simctl io booted screenshot screenshot.png
```

ポイントは Claude Code（エージェント）自身に「READY が来るまで撮影コマンドを発行しない」と CLAUDE.md に書いておくこと。これで余分な `sleep` ループをなくしながら、起動タイミングのブレをゼロにできる。

App Store スクリーンショット一括生成など多数の画面を撮るワークフローでは、今日の Qiita 記事（4q_sano）で紹介された `/batch` との組み合わせが効果的だ。バッチ処理で各画面にアクセスし、READY マーカーを受け取るたびに撮影する設計にすれば、画面数が増えても安定性を保てる。
