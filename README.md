# みらい議会＠越谷市

埼玉県越谷市議会の議案などを、公式資料をもとに分かりやすくまとめる「みらい議会 Lite」版のデータリポジトリです。表示プログラム本体は [みらい議会 Lite](https://github.com/mirai-gikai-lite/local-mirai-gikai) を使い、このリポジトリには越谷市のデータと配信設定だけを置きます。

- 対象: 埼玉県越谷市議会
- 運営者: mirai-gikai-saitama（越谷市議会や政党の公式サイトではありません）
- 公開先（予定）: https://mirai-gikai-saitama.github.io/koshigaya/
- データリポジトリ（予定）: https://github.com/mirai-gikai-saitama/koshigaya
- 問い合わせ: https://github.com/mirai-gikai-saitama/koshigaya/issues
- 出典: 越谷市議会公式サイト（https://www.city.koshigaya.saitama.jp/gikai/index.html ）ほかの公式資料。各議案の解説末尾に出典リンクを付けています。資料の置き場所と見方は [docs/sources.md](docs/sources.md) にまとめています。

## 収録範囲（2026年12月15日時点）

- 令和8年12月定例会（2026年12月1日〜12月18日）の市長提出議案26件（第102号〜第127号）と、その解説（通常版のみ）
- 議員31人・会派7つ（公式名簿による。無所属議員2人は会派なしとして収録）
- 議決結果は会期中のため未収録です。議案の状態は2026年12月15日時点（第102・103号は提出済み、第104〜127号は委員会付託中）で、閉会後の公式発表で更新します。
- 一般質問は通告一覧（21人）を確認済みですが、答弁を推測しないため、会議録の公開後に収録します。
- 予算推移・テーマ別・録画速報・画像は初回は入れていません。

解説はAIを使って作成し、金額・施行日・対象者は公式の議案概要や補正予算書で照合しています。公式概要に詳細がなく確認できなかった項目は、その旨を解説に明記しています。正確な内容は出典の公式資料で確認してください。

## 更新方法

共通手順 [AI_START.md](https://github.com/mirai-gikai-lite/local-mirai-gikai/blob/main/AI_START.md) に従います。

- 会期ごとに `data/sessions/YYYY-MM.json` を追加・更新し、`data/site.json` の `updated` を日本時間の更新日に変えます。既存のIDとslugは変えません。
- 議員・会派は `data/members.json` / `data/factions.json` を公式名簿で確認して更新します。
- 変更はプルリクエストで提出し、配信設定（`.github/workflows/pages.yml`）が `pnpm check:json` で検証します。mainへの反映で GitHub Pages へ公開されます（公開元は GitHub Actions）。
- 公開前の準備中は `data/site.json` の `preparing` を `true` にし、公開時に見直します。

## ライセンス・表示について

表示プログラムは AGPL-3.0 の [みらい議会 Lite](https://github.com/mirai-gikai-lite/local-mirai-gikai/tree/159dcd0fbd4fd171681a145326585766499fc2dc) を使用し、稼働版のソースへのリンクをサイトのフッターに表示します。名称は「みらい議会＠越谷市」の形式とし、チームみらいのロゴは使用しません。これは政党チームみらいが運営しているものではありません。
