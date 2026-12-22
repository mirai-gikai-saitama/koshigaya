# みらい議会＠越谷市

埼玉県越谷市議会の議案などを、公式資料をもとに分かりやすくまとめる「みらい議会 Lite」版のデータリポジトリです。表示プログラム本体は [みらい議会 Lite](https://github.com/mirai-gikai-lite/local-mirai-gikai) を使い、このリポジトリには越谷市のデータと配信設定だけを置きます。

- 対象: 埼玉県越谷市議会
- 運営者: mirai-gikai-saitama（越谷市議会や政党の公式サイトではありません）
- 公開先: https://mirai-gikai-saitama.github.io/koshigaya/
- データリポジトリ: https://github.com/mirai-gikai-saitama/koshigaya
- 問い合わせ: https://github.com/mirai-gikai-saitama/koshigaya/issues
- 出典: 越谷市議会公式サイト（https://www.city.koshigaya.saitama.jp/gikai/index.html ）ほかの公式資料。各議案の解説末尾に出典リンクを付けています。資料の置き場所と見方は [docs/sources.md](docs/sources.md) にまとめています。

## 収録範囲（2026年12月22日現在）

2023年1月から2026年12月までの24会期について、議案583件の解説と議決結果を掲載しています。委員会は開催日と審査内容を確認できた24件を掲載しています。議員・会派、予算推移、テーマ別のページもあります。一般質問と録画速報は未収録です。

## 更新方法

共通手順 [AI_START.md](https://github.com/mirai-gikai-lite/local-mirai-gikai/blob/main/AI_START.md) に従います。

- 会期ごとに `data/sessions/YYYY-MM.json` を追加・更新し、`data/site.json` の `updated` を日本時間の更新日に変えます。既存のIDとslugは変えません。
- 議員・会派は `data/members.json` / `data/factions.json` を公式名簿で確認して更新します。
- 変更はプルリクエストで提出し、配信設定（`.github/workflows/pages.yml`）が `pnpm check:json` で検証します。mainへの反映で GitHub Pages へ公開されます（公開元は GitHub Actions）。
- 公開前の準備中は `data/site.json` の `preparing` を `true` にし、公開時に見直します。

## ライセンス・表示について

表示プログラムは AGPL-3.0 の [みらい議会 Lite](https://github.com/mirai-gikai-lite/local-mirai-gikai/tree/ee4184987719346f35ee0aa89f471564ed9b8b35) を使用し、稼働版のソースへのリンクをサイトのフッターに表示します。名称は「みらい議会＠越谷市」の形式とし、チームみらいのロゴは使用しません。これは政党チームみらいが運営しているものではありません。
