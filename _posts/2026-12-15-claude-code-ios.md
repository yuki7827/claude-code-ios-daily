---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-15"
date: 2026-12-15 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- [v2.1.346 — Xcode / Swift テスト結果の誤判定を修正（2026-12-11）](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) — `xcpretty` 等のコマンドにパイプで繋いでいると、Xcode / Swift / Android Gradle のテスト失敗が「成功」と判定されていたバグを修正。CI で `xcodebuild test | xcpretty` している場合は最新版へ更新を推奨。

- [v2.1.340 — Auto モードでのシミュレータ操作をセーフティチェック対象に追加（2026-12-08）](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) — Auto モード実行時、MCP サーバーからのブラウザ・シミュレータ操作がセーフティチェックでブロックされるようになった。XcodeBuildMCP + Auto モードの組み合わせで操作が止まる場合はこの変更が原因の可能性がある。

## 🛠 GitHub の動き

- [dsprogramming/claude-code-swiftui-ddd-restaurant-reservation（2026-12-14 更新）](https://github.com/dsprogramming/claude-code-swiftui-ddd-restaurant-reservation) — SwiftUI + 戦術的 DDD（5 レイヤー）+ Swift 6.0 + 厳格な concurrency で書かれたレストラン予約 iOS サンプルアプリ。`.claude/` に `CLAUDE.md`・スキル 2 本（`decision-log`・`screen`）・`dod-check` サブエージェント・SwiftLint フック・レイヤー境界違反を検出するストップフックを含む。Swift Testing 332 本 + XCUITest 2 本も付属。**「Claude Code をプロジェクトにどう組み込むか」の実装例**として参照価値が高い。

- [CarolaneLFBV/apple-framework-skills（2026-12-11 更新）](https://github.com/CarolaneLFBV/apple-framework-skills) — Xcode 27 形式対応の Apple フレームワーク向けコミュニティスキル 27 本。AI・データ同期・マネタイズ・センサー/メディア・UI の 5 カテゴリに分類。2026 年 12 月（Xcode 27.2）時点の内容で整備されており、公式スキルの補完に使える。

## 📝 日本語コミュニティ

- [レースの集計アプリを純度100%AIでiOSネイティブアプリにした話（Qiita / tkmbn）](https://qiita.com/tkmbn/items/2e6ec9af3f8e240572fd) — Swift / iOS 未経験の開発者が Claude Code だけでモトクロス計時 Web アプリを SwiftUI ネイティブ iPad/iPhone アプリに移植した記録。オフライン信頼性確保（ラップ記録 → 同期キュー）を動機に、AI のコード提案をほぼそのまま採用する「純度 100% AI」スタイルで完成させた体験談。

- [AIにiPhoneの実機検証を任せてみた（Qiita / tanashin3333、Bitkey Inc.）](https://qiita.com/tanashin3333/items/0ce484ee3f7876df9076) — Claude Code + Appium + WebDriverAgent を組み合わせ、スマートロック交換時の実機検証を Claude に自動実行させた事例。物理センサーの操作は人間が担当し、画面操作・バグ検出・Notion バグチケット起票は Claude が担当する役割分担が詳述されている。

- [リグレッションテストほぼ自動化したやで（Zenn / Kauche）](https://zenn.dev/kauche/articles/8bf74bb11e73085) — iOS シミュレータ（と Android）のリグレッションテストを Claude Code で自動化し、手動工数を 1 回あたり 30 分未満に圧縮した事例報告。フル自動実行は 3〜4 時間かかるが CI トリガーへの移行を計画中。Maestro E2E との組み合わせも検討されている。

## 🌐 海外コミュニティ / Tips

- [Setting Up the Xcode MCP Server with xcrun mcpbridge（MartianCraft Blog、2026-11-04）](https://martiancraft.com/blog/2026/11/xcode-mcp-server-setup-guide/) — `xcrun mcpbridge` を使った Xcode MCP サーバーのセットアップ手順を詳述。SwiftUI Preview ループ・Xcode 27 拡張ツール群・コンテキストバジェット管理のベストプラクティスが一冊にまとまっており、MCP 移行の出発点として有用。

- [pinak3748/mobile-app-checks](https://github.com/pinak3748/mobile-app-checks) — App Store 審査却下対策に特化した 3 本の無料 Claude Code スキル（`accessibility-check`・`security-check`・`settings-check`）。ネイティブ Swift iOS に対応。審査前チェックリストの自動化に使える。

## 💡 今日のおすすめ実践 Tip

**「DDD × Claude Code」サンプルリポで `.claude/` の構成をまるごと盗む**

`dsprogramming/claude-code-swiftui-ddd-restaurant-reservation` が特に参考になるのは、コードそのものより `.claude/` ディレクトリの設計だ。フックを 2 種類（SwiftLint 自動実行・レイヤー境界違反でエージェントを止めるストップフック）組み合わせ、スキルとサブエージェントで「次のステップ提案」と「完了基準チェック」を分離している。

```
.claude/
├── CLAUDE.md              # プロジェクト固有のルール
├── skills/
│   ├── decision-log.md    # 設計決定を記録するスキル
│   └── screen.md          # 画面仕様参照スキル
├── agents/
│   └── dod-check.md       # 完了定義チェックサブエージェント
└── settings.json          # SwiftLint フック + レイヤー境界ストップフック
```

ポイントは**ストップフック**で「やってはいけないこと」をコードで強制している点。「CLAUDE.md に書いても Claude が従わない」という問題を、フックで機械的に遮断することで解決する設計思想はどの iOS プロジェクトにも転用できる。今日の Qiita 記事（tanashin3333）が示したように、Claude Code に「何を任せて何を人間が担当するか」を明示的に設計するほど安定度が上がる。
