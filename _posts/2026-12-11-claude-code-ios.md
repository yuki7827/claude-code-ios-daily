---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-11"
date: 2026-12-11 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で新規の公式リリースは確認できず。引き続き v2.1.336 が最新版）

## 🛠 GitHub の動き

- [superagents-lab/xcode27-skills](https://github.com/superagents-lab/xcode27-skills) — Xcode 27 に Apple が同梱した公式エージェントスキル（SwiftUI・UIKit modernization・Swift Testing・C bounds-safety・セキュリティ設定監査など）を Claude Code / Codex / Cursor 向けにパッケージ化したサードパーティミラー。`xcrun agent skills export` で自前で出力することもできるが、Xcode 27.2 では出力コマンドがハングする報告があり、このリポが代替として注目されている。

- [twostraws/Swift-Agent-Skills](https://github.com/twostraws/Swift-Agent-Skills) — Paul Hudson（Hacking with Swift）による Swift・SwiftUI 向けエージェントスキル集。公式 Xcode 27 スキルとは独立した第三者製スキルで、iOS 開発の実践的なベストプラクティスを言語化している。Claude Code で `npx skills add twostraws/Swift-Agent-Skills` でインストール可能。

- [Issue #79991: iOS Simulator pane fails when xcode-select points at Xcode 27](https://github.com/anthropics/claude-code/issues/79991) — Claude Code デスクトップアプリのシミュレータペインが `xcode-select` で Xcode 27 を指している状態では起動しないバグ報告。現状では「シミュレータペインは Xcode 26.3 で使い、Xcode 27 MCP を通じたビルドは xcrun mcpbridge 経由」という使い分けが暫定回避策として議論されている。

## 📝 日本語コミュニティ

- [Xcode 27 の公式スキルを Claude Code から使ってみた（dev.classmethod.jp、2026-09-30）](https://dev.classmethod.jp/articles/xcode-agent-skills-claude-code/) — Xcode 27 バンドルスキルを `xcrun agent plugin path --plugin-format claude` → `CLAUDE_CODE_PLUGIN_DIRS` 環境変数 に設定する手順を実証。`swiftui-whats-new-27` スキルあり/なしで ScrollView スワイプ削除実装を比較し、**スキルありで約 31 行・なしで約 160 行**という圧倒的な行数差を確認。`audit-xcode-security-settings` スキルで無効化されていたセキュリティ設定を発見・修正した例も掲載。

## 🌐 海外コミュニティ / Tips

- [Letting Claude Code Drive Xcode: Setting Up the Xcode MCP Server（MartianCraft / Cory Bohon、2026-11-04）](https://martiancraft.com/blog/2026/11/xcode-mcp-server-setup-guide/) — Xcode の Intelligence 設定で外部エージェントアクセスを有効化し、`claude mcp add --transport stdio xcode -- xcrun mcpbridge` を登録する 3 ステップのセットアップガイド。`mcpbridge` ルックアップエラーや複数 Xcode インスタンスへのターゲット指定など実践的なトラブルシュートが充実している。コンテキストウィンドウコストへの注意喚起も丁寧で、MCP 導入の最初の 1 本として読みやすい。

- [Xcode 27 Ships Agent Skills You Can Export Anywhere（blakecrosley.com、2026-06-10 / 2026-11-11 更新）](https://blakecrosley.com/blog/xcode-27-agent-skills-export) — Xcode 27.2 時点では公式スキルが **16 本**（SwiftUI・App Intents・アクセシビリティ監査・String Catalog 翻訳・Swift Testing 移行・xctrace など）に増えたことを報告。Claude Code 公式マーケットプレイスに Apple Inc. 名義の `xcode` プラグインが掲載されており、`claude plugin install xcode@claude-plugins-official` でインストールできると解説している。

- [Using Xcode 27 Skills with Any Harness（redalemeden.com、2026-06-09）](https://redalemeden.com/derived-data/2026/using-xcode-27-skills-with-any-harness/) — `xcrun agent skills export` でスキルをローカルへ書き出し、Claude Code・Codex・OpenCode などハーネスを問わず利用する方法を解説。`xcode-select` を Xcode 27 ベータに切り替えてからエクスポートするのが前提で、7 スキル（SwiftUI・UIKit モダン化・C bounds-safety・テスト移行・セキュリティ監査・デバイス操作）が出力されることを確認している。

## 💡 今日のおすすめ実践 Tip

**Xcode 27 の公式スキルを 2 コマンドで Claude Code に読み込む**

Xcode 27 には Apple が用意したエージェントスキルが同梱されており、Claude Code に読み込ませることで iOS 27 の新 API を誤用なく使える。最も確実な方法はプラグイン経由だ。

```bash
# 1. Apple 公式プラグインをインストール（Claude Code 公式マーケットプレイス経由）
claude plugin install xcode@claude-plugins-official

# 2. 確認
claude plugin list
# → xcode (Apple Inc.) — SwiftUI, App Intents, Swift Testing, ... が表示される
```

`xcrun agent skills export` によるローカルエクスポートも使えるが、Xcode 27.2 ではコマンドがハングする場合がある（GitHub issue #79991 と関連する可能性あり）。その場合は `superagents-lab/xcode27-skills` のミラーを `npx skills add superagents-lab/xcode27-skills` でインストールするのが代替策になる。

スキルを読み込んだあとは、`swiftui-whats-new-27` が有効になるため、**iOS 27 の新 API（例: `scrollTransition` の新引数・MatchedTransitionSource）が自動的に選択される**。dev.classmethod.jp の実証では同じ機能を 160 行 → 31 行に圧縮できており、コードレビューの負担軽減につながる。セキュリティ設定監査（`audit-xcode-security-settings`）も合わせて使うと、ビルド設定の問題を Claude Code がプロアクティブに指摘してくれるようになる。
