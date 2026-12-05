---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-06"
date: 2026-12-06 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- 該当なし（本日時点で v2.1.332（2026-11-25）以降の新規リリースは確認できず。引き続き v2.1.332 が最新版）

## 🛠 GitHub の動き

- [claude-code-server-side-swift-skills（melissa-pereira-deel）](https://github.com/melissa-pereira-deel/claude-code-server-side-swift-skills) — Swift フォーラムで 2026-04-07 に公開された、**Vapor・Hummingbird・Fluent 向け 15 本のオープンソーススキル集**（[Swift Forums 告知](https://forums.swift.org/t/claude-code-skills-for-server-side-swift-xcode-cloud-15-open-source-skill-files-for-vapor-hummingbird-and-ci-cd/85851)）。Xcode Cloud CI/CD ワークフローのスキルも含まれており、TestFlight 自動配信・カスタムビルドスクリプト・タグ連動リリースを Claude Code から指示できる。iOS アプリのバックエンドや Xcode Cloud パイプラインを Claude Code で管理したい場合のリファレンスになる。

## 📝 日本語コミュニティ

- [Claude CodeからXcodeが提供するMCPに接続する方法（Zenn / pepabo、2026-02-06）](https://zenn.dev/pepabo/articles/4c0d1019ac1f7d) — Xcode 26.3 RC 以降に付属する Apple 公式 `mcpbridge` を `claude mcp add` コマンドで登録し、Claude Code CLI からビルド・テスト・SwiftUI Preview を呼び出す手順を解説。**`DocumentationSearch` ツールを活用することで、ナレッジカットオフ起因の古い API 生成を抑制**できる点も紹介しており、Xcode 純正 MCP を使い始める最初の一歩として参考になる。

- [XcodeBuildMCP×Claude Codeスキルシステムで、iOSビルドを自動化する（Zenn / kyoichi、2026-03-15）](https://zenn.dev/kyoichi/articles/claude-code-xcodebuildmcp-ios-build) — Xcode 公式 MCP ではビルド周りの自律制御に限界があると判断し、OSS の **XcodeBuildMCP にビルド処理を一本化**した実践記録。XcodeBuildMCP は Xcode の起動を必要とせず、スキーム切り替えや設定の永続化が可能。サブエージェントにビルド処理を閉じ込めることで、ビルドログによるメインコンテキストの肥大化を防ぐ設計も紹介されている。

## 🌐 海外コミュニティ / Tips

- [Vibe Coding for Senior iOS Developers: 6 Takeaways after Shipping 10 Apps in 4 Months（DEV Community / dragos_roua、2026-05-27）](https://dev.to/dragos_roua/vibe-coding-for-senior-ios-developers-6-takeaways-after-shipping-10-apps-in-4-months-4la0) — 2026 年 2 月から 5 月末にかけて iOS アプリを 10 本リリースした経験から導かれた 6 つの知見。エキスパート向けの核心は「**生成が速くなるほど検証に時間を割くべき**」という逆説で、著者の体感コスト配分は「仕様 30% / 生成 20% / 検証 50%」。他に「主タスクとバックアップの 2 モデルを使い分ける」「詳細な仕様書への事前投資が品質の鍵」「マーケティングはアプリ開発と並行して始める」「各アプリを実験として扱う」が挙げられ、スケールよりも継続改善を重視するスタンスが実務的に参考になる。

- [How I Shipped 5 iOS Apps in 30 Days as a Solo Dev (Claude Code + Fastlane + ASC API)（DEV Community / snake_sun、2026-05-17）](https://dev.to/snake_sun/how-i-shipped-5-ios-apps-in-30-days-as-a-solo-dev-claude-code-fastlane-asc-api-31kd) — Windows マシン（Mac なし）から Claude Code + fastlane + App Store Connect API を組み合わせ、30 日間で複数の iOS アプリを TestFlight / App Store まで届けた実践報告。fastlane `match` による証明書管理と ASC API キー認証の `beta` レーンを GitHub Actions の macOS ランナーで動かし、Claude Code はペアプログラミングとして活用している。**Mac を持たずにリリースパイプラインを構築する**際の具体的な構成として注目される。

## 💡 今日のおすすめ実践 Tip

**「生成 20%・検証 50%」を前提にした iOS 開発 CLAUDE.md の書き方**

dragos_roua の知見が示す「検証コストは生成コストの 2.5 倍」という非対称性は、CLAUDE.md の設計にも直接反映できる。Claude Code に「生成」だけでなく「検証プロセス」まで指示しておくと、手放しで安心できるサイクルが回る。

```markdown
## 開発フローの優先順位
1. **仕様を先に固める**: 実装開始前に UI フローと受け入れ条件を箇条書きで書くこと
2. **生成は最小単位で**: 一度に変更するファイルは 3 つ以内
3. **検証を必ずセットで**: コードを変更したら以下を必ず実行してから次へ進む
   - `xcodebuild test` でユニットテストをパス
   - シミュレータで対象フローを目視確認（READY ログ待ち方式）
   - `xcrun simctl ui booted accessibility` でアクセシビリティラベルを確認

## ビルド担当の役割分離
- ビルド・テスト・シミュレータ操作: XcodeBuildMCP（Xcode 起動不要）
- API 仕様参照: Xcode 公式 MCP の DocumentationSearch ツール
- .pbxproj・signing 設定: Claude Code に変更させない（手動管理）
```

Xcode 公式 MCP（pepabo 記事）と XcodeBuildMCP（kyoichi 記事）を役割分担で共存させると、**API 参照は Apple ドキュメント直結・ビルド実行はコンテキスト効率最優先**という理想的な分業ができる。まず既存プロジェクトの `README.md` にビルド手順が書いてあるか確認し、ない場合は CLAUDE.md に追記することから始めると Claude Code の判断ミスが大幅に減る。
