---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-13"
date: 2026-12-13 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- [Claude Code Desktop — iOS Simulator ペイン（公式ドキュメント）](https://code.claude.com/docs/en/desktop-ios-simulator) — 7 月 21 日にパブリックベータとして公開された macOS 版 Claude Code Desktop 専用機能。会話ペインの隣に iOS シミュレータをライブ配信し、**コンピュータ操作（computer use）なしで**シミュレータを直接制御できる。要件は Claude Desktop v1.24012.0 以降・macOS・iOS プラットフォーム入り Xcode。対象プラン：Pro / Max / Ultra / Team / Enterprise（HIPAA 設定なし）。日本語ドキュメントも公開済み（[code.claude.com/docs/ja/desktop-ios-simulator](https://code.claude.com/docs/ja/desktop-ios-simulator)）。CLI 版はコンピュータ操作経由でシミュレータを操作するため、Desktop ペインの方がトークン効率と応答速度で有利。12/11 既報の Issue #79991 はこのペインの Xcode 27 互換問題。

- [Claude in Apple Foundation Models framework（公式ブログ・2026-06-09 ベータ）](https://claude.com/resources/articles/claude-for-foundation-models) — Apple の Foundation Models framework 経由で Claude を呼び出せる公式 Swift パッケージをベータ公開。`@Generable` で型付けしたデータをオンデバイスモデルで処理し、マルチステップ推論や Web 検索が必要な場合のみ Claude にエスカレーションする**ハイブリッドアーキテクチャ**を実現。iOS 27 / iPadOS 27 / macOS 27 / visionOS 27 / watchOS 27 対応。ストリーミング応答を SwiftUI ビューにそのまま流し込める設計で、プロダクション採用前には API キー設定・料金・データ処理ポリシーを公式ドキュメントで確認すること。

## 🛠 GitHub の動き

- [rshankras/claude-code-apple-skills](https://github.com/rshankras/claude-code-apple-skills) — iOS / macOS / iPadOS / visionOS 向け Claude Code スキルを 23 カテゴリ・計 165 本収録したプラグイン集。Generator（53 本）・App Store（12 本）・Testing（12 本）・Product（14 本）など実務直結のカテゴリが揃っており、Liquid Glass・SwiftUI アニメーション・ウィジェットのコード生成スキルも含まれる。インストールは Claude Code 内で `/plugin marketplace add rshankras/claude-code-apple-skills` → `/plugin install apple-skills@indie-apple-stack` の 2 コマンドで完結。

- [JohnTenno/claude-watchOS](https://github.com/JohnTenno/claude-watchOS) — Mac または自宅サーバー上でヘッドレス Claude Code（`claude -p`）をリレーとして動かし、**Apple Watch の SwiftUI アプリからチャットできる**プロジェクト。Claude Pro / Max サブスクリプションで動作し API キー不要。リレーはすべての Claude Code ツールを無効化しているため、Claude はコマンド実行やファイル変更なしに回答のみを返す。watchOS 開発者が Claude Code の応答をウォッチで確認しながら別作業できる用途が想定されている。

## 📝 日本語コミュニティ

- 該当なし（本日時点で新規の日本語コミュニティ記事は確認できず）

## 🌐 海外コミュニティ / Tips

- [Claude Code turned my iPhone app into a Mac app in one day（DEV Community / paste_ready_engineer、2026-12-12）](https://dev.to/paste_ready_engineer/claude-code-turned-my-iphone-app-into-a-mac-app-in-one-day-1e27) — to-do アプリを Mac Catalyst「Optimize Interface for Mac」で移植した実践録。Claude Code が 31 コミット・41 UI テストを生成し、ボトムツールバーの位置ズレ・カレンダーの月・年欠落・VoiceOver ラベル誤りなどのレイアウト問題を 1 件ずつ修正した。**サインは Xcode の自動サインを使うこと**（アドホック署名によるクラッシュ事例を紹介）、テストが全部通っても 5 分間の手動動作確認は必須、という教訓がまとまっている。

- [App Store Screenshots with Claude Code Simulator vs XCUITest + fastlane（DevelopersIO / Classmethod、2026-08-31）](https://dev.classmethod.jp/en/articles/claude-code-ios-simulator-screenshot-fastlane/) — Claude Code にシミュレータをタップさせて App Store スクリーンショットを撮ったところ、1 ロケールで Pro 5 時間枠の 38% を消費し、9 ロケールのフルランでは $44.71 の超過課金が発生した実験報告。解決策は **XCUITest + fastlane snapshot + fastlane frameit**の 3 段構成にして、Claude Code（Haiku ベースのサブエージェント）にはスクリプトの実行と失敗報告だけを担当させること。日本語 3 画面の再撮影コストを $0.95 まで下げられた。「繰り返し作業はスクリプト化し、AI はオーケストレーターに徹する」という設計原則を具体的な数字で示した好例。

## 💡 今日のおすすめ実践 Tip

**App Store スクリーンショット自動化は「Claude Code タップ方式」から卒業する**

Claude Code にシミュレータを直接タップさせる方式は、スクリーンショットごとにモデルが次の操作を推測するため、ロケール × 画面数の掛け算でコストが急増する。Classmethod の実験が示したように、9 ロケール運用では一晩で Pro 枠を使い切る。

推奨構成は次の 3 本立て：

```bash
# 1. XCUITest で画面操作をスクリプト化（Claude Code に書かせる、実行は CI）
# 2. fastlane snapshot でロケール別に自動実行
fastlane snapshot

# 3. fastlane frameit でデバイスフレームとキャプションを付与
fastlane frameit
```

CLAUDE.md に「スクリーンショット撮影はシミュレータを直接操作しない。fastlane snapshot を実行して結果を報告すること」と明記し、担当を Haiku モデルのサブエージェントに限定すると、繰り返し実行のコストを 97% 以上削減できる（Classmethod 実測値）。

ただし Mac Catalyst で Mac 移植したアプリのスクリーンショットは XCUITest の実行環境が変わるため、snapshot の `devices` リストに `mac` を追加する前に動作を確認すること（12/12 既報の paste_ready_engineer 記事参照）。
