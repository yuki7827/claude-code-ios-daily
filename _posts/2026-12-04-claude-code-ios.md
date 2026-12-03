---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-04"
date: 2026-12-04 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で v2.1.332（2026-11-25）以降の新規リリースは確認できず。引き続き v2.1.332 が最新版）

## 🛠 GitHub の動き

- [keskinonur/claude-code-ios-dev-guide](https://github.com/keskinonur/claude-code-ios-dev-guide) — PRD 駆動・extended thinking（ultrathink）・プランニングモードを組み合わせた Swift/SwiftUI iOS 開発向けの包括的セットアップガイド。CLAUDE.md テンプレート、iOS プロジェクト固有のプロンプト設計パターン、開発フロー全体を体系的にまとめたリファレンスリポジトリ。自分のプロジェクトの CLAUDE.md を整備する際のひな型として活用できる。

- [rshankras/claude-code-apple-skills](https://github.com/rshankras/claude-code-apple-skills) — iOS・macOS・watchOS・visionOS の開発に特化した Claude Code スキル集（132 コミット、スキル総数 180 超）。iOS カテゴリには「コードレビュー」「UI レビュー」「ナビゲーション設計」「アクセシビリティ監査」「シミュレーター/デバイス実行」など 10 スキルが含まれ、Apple Intelligence（Foundation Models・Visual Intelligence・App Intents）向けの 3 スキルも収録。`claude plugin install rshankras/claude-code-apple-skills` でワンコマンド導入できる。

## 📝 日本語コミュニティ

- [Claude CodeにiOSシミュレータを撮らせるなら sleep をやめて「READY」の目印を待つ（Zenn / JOINCLASS, 2026-11-23）](https://zenn.dev/joinclass/articles/claude-code-ios-simulator-ready-marker) — 起動後に固定 `sleep` で待ってスクリーンショットを撮ると、アプリがクラッシュしても「成功」と見なされてしまう問題を、**アプリ側が画面表示時に `READY: 画面名` を標準出力するロギング規約**で解決した実践記事。`simctl launch --stdout` でログをリアルタイム受信し、`READY` 行が来た瞬間に撮影する。タイムアウト時はクラッシュログを Claude Code に渡して原因特定・リトライを自動化できる。端末指定は名前ではなく UDID で行うことなど、ハマりどころも詳述。macOS 15.7・Xcode 26.2・iOS 26.2 シミュレータで検証済み。

## 🌐 海外コミュニティ / Tips

- [15 Days of Skill Sprawl in Claude Code — Lessons from 3 Audits（DEV Community / shimo4228）](https://dev.to/shimo4228/15-days-of-skill-sprawl-in-claude-code-lessons-from-3-audits-27em) — iOS アプリ（baki-quiz-ios, SwiftUI）を含む 6 プロジェクトを 15 日間並行開発したところスキルが 16 → 48 件に膨張し、3 回の監査でやっと制御できた体験談。iOS 固有の教訓として「`protocol-di-testing`・`swift-actor-persistence` など Swift パターンスキルをグローバル配置すると Python プロジェクトの Discovery 枠を食い潰す」ことが判明。解決策は **スキルをプロジェクトフォルダ直下（`.claude/skills/learned/`）に置いてスコープを絞ること**。管理のコツは「1 層が 10 件を超えたら監査する」という閾値ルール。

- [Anthropic quietly made half my MCP servers obsolete — here's the 6-skill setup that replaced them（Level Up Coding）](https://levelup.gitconnected.com/anthropic-quietly-made-half-my-mcp-servers-obsolete-heres-the-6-skill-setup-that-replaced-them-32eb7e16f538) — 14 MCP サーバー・300 ツールのセットアップを廃棄し、6 スキルに置き換えたら「コンテキスト 70% 削減・エージェントの判断精度向上・設定ファイルが 70% スリム化」になったという実践報告。iOS リリースフロー（git → GitHub → Slack → TestFlight）を 1 スキルに集約した例が紹介されており、**「よく再説明していることを 30 行スキルにする」**という導入の最初の一歩が具体的。MCP サーバー過多に悩む iOS 開発者の整理整頓に参考になる。

## 💡 今日のおすすめ実践 Tip

**シミュレータ撮影は `sleep` より「READY」ログ待ちに切り替える**

JOINCLASS の記事が示したパターンは、`AppDelegate`・`SceneDelegate`・SwiftUI の `.onAppear` でたった 2 行追加するだけで実装できる。

```swift
// 最初の画面の .onAppear、または AppDelegate.application(_:didFinishLaunchingWithOptions:) 内
print("READY: HomeView")
fflush(stdout)   // ← これがないと simctl --stdout に届かない
```

撮影スクリプト（CLAUDE.md からのコマンドとして登録する）：

```bash
#!/bin/bash
UDID=$(xcrun simctl list devices booted -j | \
  python3 -c "import sys,json; d=json.load(sys.stdin); \
    print(next(v[0]['udid'] for v in d['devices'].values() if v), end='')")
TIMEOUT=15
START=$(date +%s)
xcrun simctl launch --stdout "$UDID" com.example.MyApp | while IFS= read -r line; do
    echo "$line"
    if echo "$line" | grep -q "^READY:"; then
        xcrun simctl io "$UDID" screenshot screenshot.png && exit 0
    fi
    NOW=$(date +%s)
    (( NOW - START > TIMEOUT )) && { echo "TIMEOUT: クラッシュの可能性あり"; exit 1; }
done
```

CLAUDE.md に「スクリーンショット撮影は `./scripts/capture.sh` を使い、エラー時はログから原因を直して最大 3 回まで再試行する」と書いておくと、Claude Code がビルド→起動→確認→修正ループを自律的に回してくれる。

端末名指定（`-destination "platform=iOS Simulator,name=iPhone 16"`）はビルド失敗の原因になるため、UDID 指定を徹底すること。
