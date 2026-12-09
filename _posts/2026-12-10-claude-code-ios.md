---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-10"
date: 2026-12-10 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で v2.1.336（12/08 既報）以降の新規リリースは確認できず。引き続き v2.1.336 が最新版）

## 🛠 GitHub の動き

- [keskinonur/claude-code-ios-dev-guide（2026-12-09 更新）](https://github.com/keskinonur/claude-code-ios-dev-guide) — PRD 駆動ワークフロー・extended thinking（ultrathink）・Plan Mode を組み合わせた Swift/SwiftUI iOS 開発向け Claude Code セットアップガイド。`docs/PRD.md` を起点に `docs/specs/` → `docs/tasks/` へと段階的に仕様を具体化し、**Shift+Tab で Plan Mode に入って read-only 探索 → 受け入れ後に実装**という流れを強制する設計。星 729 超・12/09 に更新されたばかり。

- [flowdeck-studio/flowdeck-plugin](https://github.com/flowdeck-studio/flowdeck-plugin) — `flowdeck build / run / test / simulator` コマンドを Claude Code エージェントに教えるスキルプラグイン。開発者とエージェントが**同一の CLI コマンドを共有**することで「エージェントが何をしているか分からない」問題を解消するのが設計思想。MobileBuildMCP の代替として Donny Wals が実践投入した結果が [donnywals.com](https://www.donnywals.com/how-i-use-flowdeck-to-let-my-ai-agent-build-and-run-my-apps/) で報告されている。

## 📝 日本語コミュニティ

- [Claude Code を使って DroidKaigi 2025 公式 iOS アプリに Contribution してみた話（Zenn / fumiyasac、Swift AdventCalendar）](https://zenn.dev/fumiyasac/articles/ba2b0a19f563f0) — kanagawa.swift Vol.2 で発表された内容の記事版。検索画面リデザインとフィルター改善（PR #487）を Claude Code で進めた記録で、**プロンプトの変更スコープを小さく区切ることが OSS コントリビューションの精度を高める**という知見が具体的に紹介されている。段階的プロンプト設計の実例として参考になる。

- [Claude Code と一緒に iOS の機能を Android に移植した話（Zenn / AppBrew）](https://zenn.dev/appbrew/articles/c97615b7cfc9a5) — 美容レビューアプリ LIPS の iOS 機能を Android に移植した実践記録。iOS・Android・サーバーの 3 リポジトリのパスを CLAUDE.md に列挙し、**クロスリポジトリのコンテキストを渡す**ことで移植精度が大幅に向上した。Opus 4.5 を使用し、既存の iOS 実装からビジネスロジックを読み取らせて Kotlin に変換する流れが解説されている。

## 🌐 海外コミュニティ / Tips

- [I Gave Claude Code a Simulator and It Started Tapping and Taking Screenshots on Its Own（DEV Community / shimo4228）](https://dev.to/shimo4228/i-gave-claude-code-a-simulator-and-it-started-tapping-and-taking-screenshots-on-its-own-57bj) — XcodeBuildMCP（現 MobileBuildMCP）経由でシミュレータを渡したところ、Claude Code が自律的にタップ→スクリーンショット→期待値との照合→バグ検出のサイクルを回した実験記録。608 テスト実行（605 成功・3 スキップ）を達成し、**「テストコードが先にある静的テスト」と「AI が画面を見て判断する動的テスト」の補完関係**を考察している。Zenn にも同一記事が掲載されている。

- [TapFlow v0.3.x — Deeplinks・Keyboard Shortcuts・Screenshot API・実験的 MCP サーバー（DEV Community / joduchan）](https://dev.to/joduchan/tapflow-v03x-deeplinks-keyboard-shortcuts-screenshot-api-and-an-experimental-mcp-server-4lg1) — iOS シミュレータ向けのデバッグダッシュボード「TapFlow」が v0.3.x で MCP サーバー（`@tapflowio/mcp-server`）を試験提供。WebSocket / REST API を 12 種の MCP ツールとして公開し、**ブラウザ UI 操作をそのまま Claude Code から呼び出せる**設計。⌘K でディープリンク・⌘S でスクリーンショット・⌘⇧Y で録画などのキーボードショートカットも追加された。

- [Setting up a delivery pipeline for your agentic iOS projects（donnywals.com、2026-02-16）](https://www.donnywals.com/setting-up-a-delivery-pipeline-for-your-agentic-ios-projects/) — Donny Wals による「エージェント駆動 iOS 開発のデリバリーパイプライン構築論」。**「CI/CD の前にまずローカルで agent を正しく動かせ」**が骨子で、`agents.md` を living document として育てながらパイプラインを段階的に整備する手順を解説。エージェントが誤動作するたびに `agents.md` を更新する運用ルールが実務的に参考になる。

## 💡 今日のおすすめ実践 Tip

**PRD 駆動 + ultrathink + Plan Mode の 3 段階で iOS 開発の「脱線」を防ぐ**

keskinonur ガイドが体系化した「PRD → 仕様 → タスク → 実装」のフローは、Claude Code が独走してコンテキストを肥大化させる問題への実践的な答えだ。CLAUDE.md に次の 3 つを書くだけで、エージェントが実装前に必ず「立ち止まる」サイクルが作れる。

```markdown
## 開発フロー（必ず守ること）
1. **PRD 参照**: 新しいタスクを始める前に docs/PRD.md を必ず読む
2. **仕様作成**: docs/specs/{feature}.md に受け入れ条件を書いてから実装に進む
3. **Plan Mode**: 大きな変更は Shift+Tab で Plan Mode に入り、読み取り専用で
   コードベースを探索したあとに実装計画を提示し、承認を待つ

## ultrathink を使うタイミング
- アーキテクチャの意思決定（例: Combine vs SwiftUI の state 管理）
- 既存コードへの影響範囲が不明な場合
- Swift Concurrency の actor boundary 設計

## 禁止事項
- .pbxproj を直接編集しない
- signing 設定を Claude Code に触らせない
```

Plan Mode（`Shift+Tab`）は Claude Code がファイルを変更できない読み取り専用モードだ。エージェントが先走って余計なファイルを書き換える前に、**人間がレビューできる計画書を出力させる**のがポイント。AppBrew 記事が示したクロスリポジトリ参照と組み合わせると、iOS と Android で共通仕様を持つ機能の移植にも同じフローが使える。
