---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-02"
date: 2026-12-02 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で v2.1.332（2026-11-25）以降の新規リリースは確認できず。引き続き v2.1.332 が最新版）

## 🛠 GitHub の動き

- [[FEATURE] Desktop: approve Claude's access to several iOS simulators with one prompt（anthropics/claude-code #113374）](https://github.com/anthropics/claude-code/issues/113374) — iPhone Duo 公開ベータ（2026-11-16）以降、複数シミュレーターを並行して扱うワークフローが増えたことを背景に提出された機能リクエスト。現状では各シミュレーターへの MCP アクセス承認を 1 件ずつプロンプト表示で確認する必要があり、3〜4 台を同時起動するテストフローでは承認クリックが多発する。**まとめて 1 プロンプトで承認できる機能**の追加を求めており、CI ライクな自動化と対話型テストの中間ユースケースをカバーする。

## 📝 日本語コミュニティ

- [Xcode 27 の公式スキルを Claude Code から使ってみた（Classmethod / 2026-09-30）](https://dev.classmethod.jp/articles/xcode-agent-skills-claude-code/) — Xcode 27 に付属する Apple 公式 Agent Skills を Claude Code で有効化し、同一プロンプトで生成される SwiftUI コードを「スキルあり」vs「なし」で比較した実験記事。スキルあり版は最新の `ScrollView + LazyVStack` 構成で **31 行**で実装されたのに対し、スキルなし版は旧来の `List + ForEach` で **160 行**になった。公式スキルが Claude の知識をアップデートし、deprecated API の使用を抑制する効果が具体的な数字で確認できる点が実践的に参考になる。

## 🌐 海外コミュニティ / Tips

- [Building an iOS app with Claude Code: what actually works in 2026（storeshot.ai）](https://storeshot.ai/blog/claude-code-ios-app/) — CLAUDE.md の作成法から MobileBuildMCP の設定、コード署名・TestFlight 配信の手順まで 2026 年現在で「実際に動く」iOS アプリ開発フローをまとめた実践記事。特に **「`.pbxproj` は Claude に触らせない」「ビルド失敗は xcodebuild の生ログではなくエラー行だけ抜き出して渡す」「シミュレーターは先に手動で起動しておく」** という 3 つのルールが実務的なノウハウとして価値が高い。

- [Making Claude Code Work for iOS Development（Tate Jennings）](https://www.tatejennings.com/blog/making-claude-code-work-for-ios-development) — iOS 開発への Claude Code 適用で躓いた点と解決策を整理した技術ブログ。コード署名の制約（Claude には team ID の変更を許可しない設定を CLAUDE.md に明記）、Minimum Deployment Target を明示して旧 API 使用を防ぐ方法、`xcrun simctl` を直接呼び出すスクリプトの活用などが解説されている。ベスト・プラクティスをひとまとめにしたリファレンス的な内容で、CLAUDE.md テンプレートとしても活用しやすい。

## 💡 今日のおすすめ実践 Tip

**Xcode 27 公式スキル × CLAUDE.md で deprecated API の生成を防ぐ**

Classmethod の実験が示したとおり、Xcode 27 の公式 Agent Skills を有効にすると Claude が「最新の SwiftUI API を選ぶ」「deprecated な API を使わない」方向に強く引っ張られる。CLAUDE.md と組み合わせるとさらに効果が高まる。

```markdown
## iOS バージョン要件
- Minimum Deployment Target: iOS 17.0
- 以下の実装パターンは使用しない:
  - `UITableView` / `UICollectionView` を直接生成しない（SwiftUI 優先）
  - `List` の `UIAppearance` カスタマイズは使用しない
  - `UIScrollView` のサブクラスを手書きしない
- ScrollView + LazyVStack（または LazyHStack）を優先する
- .pbxproj ファイルは直接編集しない（XcodeGen または手動で管理する）
```

有効化の手順:

1. Xcode の **Settings > Intelligence** で Claude を選択し、公式スキルが "Available" になっていることを確認
2. `claude` CLI で `/plugin install xcode@claude-plugins-official` を実行済みであること
3. 上記の CLAUDE.md スニペットをプロジェクトのルートに追記

公式スキルは Xcode をアップデートするたびに自動的に最新版へ追従するため、メンテナンスコストがほぼゼロな点も利点。複数シミュレーターを並行テストするワークフローを組む場合は、Issue #113374 の進捗も注視しておくと今後の承認フロー改善に乗れる。
