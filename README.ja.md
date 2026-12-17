# Bazutte Plugins

[English](README.md) | [日本語](README.ja.md)

AIに聞くだけで、日本のYouTube市場がわかるプラグインです。[Bazutte](https://bazutte.com)が毎日更新している日本のYouTubeのデータをもとに、実際の再生数と登録者数で答えます。Claude・Claude Code・CodexをBazutteのMCPサーバー（`https://bazutte.com/mcp`）へつなぎ、調査用のskillを加えます。

## 導入

MCPを自分で追加できるAI（Codex・Claude Codeなど）に、次の1行を送ります。

```text
https://info.bazutte.com/mcp を読んで、Bazutteを導入して
```

開いたブラウザでBazutteにログインすれば完了です。

**Claude**（有料プラン）: **カスタマイズ → プラグイン**で**マーケットプレイスを追加**を選び、`https://github.com/bazutte/bazutte-plugins`を入力して**Bazutte**を追加します。続けて**コネクタ**で**接続**を選びます。Team・Enterpriseでは先にオーナーがコネクタを追加します。

**ChatGPT**: カスタムMCPサーバーとして、URL `https://bazutte.com/mcp`・認証OAuthで追加します。

AIごとの詳しい手順: [info.bazutte.com/mcp](https://info.bazutte.com/mcp)

## 質問の例

```text
Bazutteで昨日公開された動画を再生数の多い順に10本探して
Bazutteでこのチャンネルを直近30日で競合と比べて
Bazutteでキャンプのショートに参入するか、投稿例をもとに判断して
Bazutteでこのチャンネルの推定BANリスクとBAN・復旧の履歴を調べて
```

動画ランキング、伸びている動画、公開後の初速、動画の概要欄、競合・類似チャンネル、視聴者が見ている他のチャンネル、チャンネルの推移・投稿の時間帯・BANリスク、直近の投稿、キーワードの流行と期間のまとめ、チャンネル名の変更、BANの履歴を調べられます。チャンネルはURL・@handle・ID・チャンネル名（完全一致）のどれでも指定できます。Bazutteの画面で保存した絞り込みの条件も使えます。ツールはすべて読み取り専用です。

## 認証とデータ

MCP Appsに対応したAIでは、文章に加えて動画一覧やチャンネルカード、推移グラフを表示できます。未対応のAIでも文章で結果を読めます。調査には接続先のAIで共通のBazutteクレジットを使います。視聴者層はチャンネル単位の推定です。

利用者ごとにOAuthでBazutteへログインします。配布物にAPIキーやアカウントのデータは含みません。ツールの引数（キーワード・チャンネルのURLなど）はBazutteへ送られ、結果は利用中のAIクライアントへ渡ります。[プライバシーポリシー](https://info.bazutte.com/privacy)と[利用規約](https://info.bazutte.com/terms)を確認してください。

データの収集元にYouTube API Servicesを含むため、[YouTube利用規約](https://www.youtube.com/t/terms)と[Googleプライバシーポリシー](https://policies.google.com/privacy)も適用されます。YouTubeの公式プラグインではありません。YouTubeはGoogle LLCの商標です。

## サポート

[お問い合わせフォーム](https://forms.gle/L9ZQ757jkqdDA4dJ8) · [更新履歴（英語）](CHANGELOG.md)

## ライセンス

[Apache License 2.0](LICENSE)。Bazutteの名前とロゴを使う権利は含みません。Bazutteのサービスの利用には[利用規約](https://info.bazutte.com/terms)が適用されます。
