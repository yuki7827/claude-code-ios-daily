---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-03"
date: 2026-12-03 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で v2.1.332（2026-11-25）以降の新規リリースは確認できず。引き続き v2.1.332 が最新版）

## 🛠 GitHub の動き

- [getsentry/XcodeBuildMCP v2.7.0](https://github.com/getsentry/XcodeBuildMCP/releases) — ビルドツールが **ポータブルな `.xctestproducts` パッケージを出力**できるようになり、テストツール側はそのパッケージ（または `.xctestrun` ファイル）を受け取って**リビルドなしに新鮮な `.xcresult` を生成**できるようになった。CI で「ビルド済みアーティファクトを使い回してテストだけ再実行する」フローが Claude Code 経由でも組みやすくなる。なお、v3 スキーマに更新されたためバリデーターを v2 でピン止めしている場合は更新が必要。

## 📝 日本語コミュニティ

- [Claude Code にシミュレーターを渡したら勝手にタップ・スクリーンショットを始めた（dev.to / shimo4228）](https://dev.to/shimo4228/i-gave-claude-code-a-simulator-and-it-started-tapping-and-taking-screenshots-on-its-own-57bj) — XcodeBuildMCP を設定したところ、Claude Code がビルド→起動→タップ→スクリーンショット確認→バグ検出のループを**ステップ指示なしに自律実行**し始めたという実験記事。608 テスト中 605 通過・3 スキップ・0 失敗という結果も報告しており、エージェント駆動 iOS テストの手応えを具体的な数字で示している点が参考になる。

## 🌐 海外コミュニティ / Tips

- [Claude Can't See Xcode Previews — Here's How We Fixed It（Grindr Engineering Blog）](https://www.grindr.com/blog/claude-cant-see-xcode-previews----heres-how-we-fixed-it) — Grindr のエンジニアリングチームが「Claude は SwiftUI プレビューを見られないまま UI コードを書き続ける」という問題に正面から取り組んだ記事（2026-06-01）。**Xcode を開かずに Claude にプレビュー結果を渡す仕組み**を自作し、スキルとして組み込んだ過程が解説されている。

- [Claude Couldn't See Its Print Statements Without Xcode — Here's How We Fixed It（Grindr Engineering Blog）](https://www.grindr.com/blog/claude-couldnt-see-its-print-statements-without-xcode---heres-how-we-fixed-it) — 上記の続報（2026-06-14）。今度は `print()` 出力が Xcode のコンソールにしか流れず Claude が確認できない問題を取り上げており、**デバッグ出力をエージェントに見せるための架け橋**を構築した手法をまとめている。Grindr の 2 本の記事を合わせて読むと「Xcode の壁」をどう崩すかの設計思想が体系的に理解できる。

- [Testing iOS Apps with Claude Code: 81% Context Reduction（ai-muninn.com）](https://ai-muninn.com/en/blog/claude-code-ios-testing-bpstracker) — CLAUDE.md のルールをスクリーンショット優先からアクセシビリティツリー優先に切り替えることで、テスト時のコンテキスト使用量が **81% 削減**（81,290 KB → 15,215 KB）され、実行も安定したという実験レポート。スクリーンショットはレイアウトバグ・カラー・アニメーション・アクセシビリティラベル漏れの確認に特化し、UI 状態の判定はテキストベースのアクセシビリティ属性で行う役割分担が核心。

## 💡 今日のおすすめ実践 Tip

**アクセシビリティツリーファーストで iOS テストを書くと Claude のコンテキスト消費を大幅に抑えられる**

ai-muninn.com のレポートが示した 81% 削減のカギは、CLAUDE.md への一行追記だ。

```markdown
## テスト・UI 確認の方針
- UI の状態確認は **アクセシビリティラベル / XCUIElement のテキスト属性** を優先する
- スクリーンショットは以下の場合のみ使う:
  - レイアウトの視覚的崩れ
  - 色やアニメーションの検証
  - アクセシビリティラベルが設定されているかの確認
- 上記以外でスクリーンショットを要求しない
```

XcodeBuildMCP の `accessibility_tree` ツールや `get_element_attribute` を使えば、Claude はシミュレーターの現在状態をテキストとして取得できる。画像より情報密度が高く、トークン消費が格段に少ない。

副次効果として、アクセシビリティツリーを常にチェックする癖が付くと**アクセシビリティ対応漏れ（ラベル未設定のボタン等）を Claude が自動検出**するようになる点も嬉しい。まず既存プロジェクトのテスト失敗時に「スクリーンショットではなくアクセシビリティツリーで確認して」と一言足してみると効果を実感できる。
