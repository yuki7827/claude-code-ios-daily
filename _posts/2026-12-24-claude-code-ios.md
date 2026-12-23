---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-24"
date: 2026-12-24 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート
該当なし

## 🛠 GitHub の動き
- [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) — iOS / Android のシミュレータ・エミュレータ・実機を AI エージェントから操作する MCP サーバー。Claude Code などの MCP クライアントで使え、UI 確認や動作検証をエージェントに任せられる。
- [Developing-Gamer/agent-sim](https://github.com/Developing-Gamer/agent-sim) — AI エージェント向けに macOS / iOS シミュレータを Linux VM（GPU なし）上で提供する試み。macOS ランナーなしで iOS 検証を回せるかの実験として注目。
- [DIYgod/pinky](https://github.com/DIYgod/pinky) — 人間が見守りつつ、MCP 対応エージェントから iPhone / Android を操作させるツール。実機での動作確認に使える。

## 📝 日本語コミュニティ
該当なし

## 🌐 海外コミュニティ / Tips
該当なし

## 💡 今日のおすすめ実践 Tip
Simulator 操作系の MCP（mobile-mcp など）は、まず「起動 → 主要画面のスクリーンショット確認」だけを CLAUDE.md の検証手順に入れると効果が出やすいです。UI 変更のたびにエージェントが自分で見た目を確認するので、ビルド成功だけでは気づけないレイアウト崩れを早期に拾えます。
