---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-22"
date: 2026-12-22 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート
該当なし

## 🛠 GitHub の動き
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) — ユーザーペルソナを持つ Claude Code エージェントを、GitHub Actions 上の iOS Simulator / Android エミュレータで並列実行するテンプレート（MIT）。壊れた導線・翻訳・レイアウト・アクセシビリティの不具合を報告。iOS は AXe を使用し、macOS ランナーなので private リポでは課金枠を 10 倍消費する点に注意。
- [KettuAI/ios](https://github.com/KettuAI/ios) — Claude Code など複数のコーディングエージェントを iPhone / iPad から E2E 暗号化で監視・操作する SwiftUI 製アプリ。Swift 6 / iOS 18+、Liquid Glass、Live Activities、ウィジェット、Share Extension、Keychain 管理など、実装例として読み応えあり。

## 📝 日本語コミュニティ
該当なし

## 🌐 海外コミュニティ / Tips
該当なし

## 💡 今日のおすすめ実践 Tip
mobile-agent-testers のように「ペルソナ付きエージェントで Simulator を並列に触らせる」方式は、リリース前の回帰確認に使えます。ただし macOS ランナーは課金係数が高いので、まずは主要導線 1〜2 本・少数ペルソナに絞って試すのがおすすめです。
