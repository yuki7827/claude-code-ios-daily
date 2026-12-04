---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-05"
date: 2026-12-05 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- [Claude for Foundation Models — Apple の Foundation Models フレームワーク用 Swift パッケージ（Anthropic）](https://www.claude.com/blog/claude-for-foundation-models) — Anthropic が公式 Swift パッケージを提供。`LanguageModelSession` に渡すだけで **オンデバイス（Apple Intelligence）とクラウド（Claude API）を同一コードで切り替え**できる。要件は iOS 27 / macOS 27 / Xcode 27（いずれも beta）。ドキュメントは [platform.claude.com](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/apple-foundation-models) で公開済み。Claude Code でこの Swift パッケージを組み込む iOS アプリを開発する際の公式リファレンスとして使える。

## 🛠 GitHub の動き

- [dpearson2699/swift-ios-skills v3.7.0](https://github.com/dpearson2699/swift-ios-skills) — iOS 26+ / Swift 6.3 に特化したエージェントスキルセット（84 スキル以上）。`apple-kit-skills` バンドルには CarPlay・PermissionKit・EnergyKit・PaperKit 対応スキルが含まれる。インストールは `npx skills add dpearson2699/swift-ios-skills --all` または `/plugin marketplace add dpearson2699/swift-ios-skills`。iOS 26 beta フレームワークを使うスキルは API 変更リスクあり（注記あり）。

## 📝 日本語コミュニティ

- 該当なし（本日時点で直近 5 投稿と重複しない iOS × Claude Code 関連の新規日本語記事は確認できず）

## 🌐 海外コミュニティ / Tips

- [Apple Foundation Models SDK with Claude Code: Building Hybrid On-Device/Cloud AI Pipelines for iOS（DEV Community / software_mvp-factory）](https://dev.to/software_mvp-factory/apple-foundation-models-sdk-with-claude-code-building-hybrid-on-devicecloud-ai-pipelines-for-ios-1493) — 分類や短いテキスト抽出などシンプルなタスクはオンデバイスモデルへ、複雑な推論は Claude API へルーティングする **2 層推論パイプライン**の実装例。`OnDeviceProvider`（`LanguageModelSession` ラッパー）と `CloudProvider`（Anthropic SDK ラッパー）を同一インターフェースで持ち替える設計が具体的に解説されている。Claude Code でこのアーキテクチャを足場として生成させる際の出発点になる。

- [An afternoon of iOS perf work, with Claude in the loop（DEV Community / carlosperc、2026-05-08）](https://dev.to/carlosperc/an-afternoon-of-ios-perf-work-with-claude-in-the-loop-42eg) — MCP 駆動のシミュレーター制御・xctrace Time Profiler・Memory Graph CLI を使い、Claude Code と組んで iOS パフォーマンス調査を 1 日で完結させた実験レポート。**初期仮説はすべて外れ**、3 つの独立した修正と 3 本の PR を作成。「キーボードを触っていた時間のほとんどは Claude がやったことのレビューだった」という一文が、エージェント駆動デバッグの実態をよく表している。

- [Essential Claude Code Skills for Mobile Developers（DEV Community / markkazakov）](https://dev.to/markkazakov/essential-claude-code-skills-for-mobile-developers-3mc5) — Principal Mobile Engineer（Toronto）が iOS・Android・KMP 開発者向けにキュレーションした Claude Code スキル選定ガイド。スキルはプロジェクトローカルにもグローバルにもインストール可能で、Claude Code・Cursor・OpenAI Codex 間で移植できる点を強調。iOS 開発者向けの Swift Development スキルを実例として取り上げており、スキル選定の基準と導入手順が分かりやすくまとまっている。

## 💡 今日のおすすめ実践 Tip

**Claude Code × Foundation Models で「オンデバイス / クラウド振り分け」機構を足場から作る**

Anthropic 公式の Claude for Foundation Models パッケージが使えるようになったことで、**同一の Swift コードでオンデバイス AI とクラウド AI を切り替える**ことが現実的になった。まず Claude Code に最小限の 2 層プロバイダーを足場として生成させ、タスクの複雑さに応じてルーティングする仕組みを段階的に育てるのがおすすめだ。

```swift
// Package.swift に追加する依存（iOS 27 / Xcode 27 beta 環境）
.package(url: "https://github.com/anthropics/claude-foundation-models-swift", from: "1.0.0")
```

CLAUDE.md に次のように書いておくと、Claude Code がコード生成時に正しいプロバイダーを選ぶ：

```markdown
## AI 推論の方針
- 分類・短いテキスト抽出・リスト整形: OnDeviceProvider（Apple Foundation Models）を使う
- 長文生成・複雑な推論・ツール呼び出し: CloudProvider（Claude API）にフォールバック
- プロバイダーを切り替える際は LanguageModelSession の model: 引数のみ変更する
- API キーは Keychain に保存し、コード・CLAUDE.md に直接書かない
```

この設計の利点は、**オンデバイスモデルが応答できないケース（iOS 26 以下端末・機密入力・API 変更）をコードを変えずにクラウドへ透過的にエスカレーションできる**点。
App Attest 対応で API キーをサーバーレスに扱う手順も公式ドキュメントに記載されており、TestFlight 配信前のチェックリストとして使える。
まず既存アプリの「サジェスト生成」など軽量タスクを `OnDeviceProvider` に切り出すだけでも API コスト削減効果が体感できる。
