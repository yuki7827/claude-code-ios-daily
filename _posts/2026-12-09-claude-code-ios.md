---
layout: post
title: "Claude Code × iOS キャッチアップ 2026-12-09"
date: 2026-12-09 08:00:00 +0900
categories: [daily]
tags: [claude-code, ios]
---

## 🆕 公式アップデート

- [Claude Code が AGENTS.md をフォールバックとして読み込めるようになった（InfoWorld / Anirban Ghoshal、2026-09-21）](https://infoworld.com/article/4224410/claude-code-now-also-accepts-instructions-in-openais-agents-md-format.html) — v2.1.277 以降、プロジェクトに CLAUDE.md がない場合は AGENTS.md を代わりに読む。iOS 開発者にとっては Paul Hudson が MIT で公開している SwiftAgents リポジトリの `AGENTS.md`（Swift/SwiftUI 開発ルール集）をそのまま活用できる。両ファイルが共存する場合は CLAUDE.md が優先される。Amazon Bedrock など機能フラグが取得できない環境では CLAUDE.md にフォールバックする点に注意。

## 🛠 GitHub の動き

- [199-biotechnologies/swiftui-claude-skills](https://github.com/199-biotechnologies/swiftui-claude-skills) — iOS 26 の **Liquid Glass** デザインシステム・SwiftUI アニメーション・UI パターンに特化した Claude Code スキル集。AI swarm（複数エージェント）で検証済みと説明されており、`glassEffect` / `GlassEffectContainer` などの新 API パターンと `#available(iOS 26, *)` の可用性ゲートをスキルとして収録している。まだ iOS 26 Liquid Glass 対応で既存アプリをリファクタリングしていない場合は、このスキルをベースにするのがスタート地点になる。

## 📝 日本語コミュニティ

- [Xcode MCP×Claude Codeプラグインで、iOSビルドを自動化する（Zenn / kyoichi）](https://zenn.dev/kyoichi/articles/claude-code-plugin-xcode-mcp-hybrid) — 12/06 掲載の前記事（XcodeBuildMCP 単独構成）から進化し、**Apple 公式 Xcode MCP と MobileBuildMCP を役割分担で共存させるハイブリッド構成**を解説した続編。Apple MCP は `DocumentationSearch` と SwiftUI Preview、MobileBuildMCP はビルド・テスト・シミュレータ操作を担当することで、コンテキスト汚染と API 生成精度の問題を同時に解消している。

- [Xcode 26.3の新AI機能を実務で試して分かった5つのポイント（Zenn / taishikusunose）](https://zenn.dev/taishikusunose/articles/c7df06b82ce6da) — Xcode 26.3 付属の Claude Agent・Codex・MCP を実際のプロダクト開発に投入した実証レポート。①エージェントはビルド再試行を 3 回程度で諦める設定が最適、②`.pbxproj` を自動で触らせると壊れる、③`swiftui-specialist` スキルが deprecated API 生成を最も抑制できた、などの知見がまとまっており、公式機能の素直な評価として参考になる。

## 🌐 海外コミュニティ / Tips

- [One prompt, an iPhone screenshot back in the chat, no Mac on the desk（DEV Community / xenoci_com、2026-12-06）](https://dev.to/xenoci_com/one-prompt-an-iphone-screenshot-back-in-the-chat-no-mac-on-the-desk-4hkc) — クラウド Mac 上の Claude Code に MobileBuildMCP を接続し、**ビルド→シミュレータ起動→スクリーンショット→チャットへ返送**を 1 プロンプトで完結させるワークフローを実演。シミュレータが実行中のホスト（Mac）に SSH でアタッチする仕組みのため「Mac 不要」ではなくリモート操作だが、手元に Mac を置かなくても Windows/Linux の端末から iOS UI を確認できるユースケースとして注目される。

- [Building a native iOS app with AI agents, where every rule has to fail something（DEV Community / andraderaul）](https://dev.to/andraderaul/building-a-native-ios-app-with-ai-agents-where-every-rule-has-to-fail-something-126j) — MCP 接続したエージェントが Swift Concurrency のルールを守ろうとするあまりビルドが通らなくなる事例を詳述した反省録。**「正しいことをしようとするルールが多すぎると、エージェントは身動きが取れなくなる」**という観察は CLAUDE.md 設計に直結する。ルール数を絞り、エージェントがエスカレーションできる出口を必ず 1 つ設けておくことが重要と結論している。

## 💡 今日のおすすめ実践 Tip

**iOS 26 Liquid Glass 対応を CLAUDE.md で事前にガードする**

Liquid Glass の API は `#available(iOS 26, *)` の可用性ゲートなしに書くとコンパイルエラーになる。Claude Code にガードを徹底させるには CLAUDE.md に以下を追記するだけでよい。

```markdown
## iOS 26 Liquid Glass 対応方針
- `glassEffect` / `GlassEffectContainer` を使う場合は必ず `#available(iOS 26, *)` でガードする
- iOS 25 以下向けのフォールバック UI を必ずセットで実装する（コメントではなく実装コードで）
- 複数の glassEffect ビューは GlassEffectContainer でグループ化し、個別に重ねない
- Liquid Glass を使う画面は `.xcstrings` のスクリーンショット用キーに `_liqglass` サフィックスを付けて識別する
```

さらに `199-biotechnologies/swiftui-claude-skills` を `claude plugin install 199-biotechnologies/swiftui-claude-skills` でインストールすると、スキル内に収録された Apple HIG 準拠のパターンが優先的に参照されるため、ゼロから指示するよりも一貫性の高いコードが出てくる。

CLAUDE.md ルール＋専用スキルの組み合わせは、**ルールが衝突してエージェントが止まる問題（andraderaul 記事の教訓）を避けつつ、API 誤用を防ぐ最小コスト構成**になる。
