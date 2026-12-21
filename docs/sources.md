# 越谷市議会 公式資料の置き場所と見方

みらい議会＠越谷市のデータ作成に使う公式資料の所在と読み方です。他の人・エージェントが引き継げるよう、URLの規則と確認済みの注意点を残します。

- 最終確認日: 2026年12月21日（令和8年12月定例会の議決結果・委員会審査結果・委員会提出議案を確認。会議録の本文取得と議会だよりは未確認）
- 議会トップ: https://www.city.koshigaya.saitama.jp/gikai/index.html
- 定例会は3月・6月・9月・12月。当初予算は3月定例会です。議案番号は年通しです（例: 令和8年12月定例会は第102号から）。

## 会期日程

- 一覧: https://www.city.koshigaya.saitama.jp/gikai/singi/kaiki/kaiki/index.html
- 会期ごとのページは `kaiki/kaikiyoteian<年2桁><月2桁>.html` 等（命名は年により揺れがあるため一覧から辿るのが確実）。例: 令和8年12月定例会 https://www.city.koshigaya.saitama.jp/gikai/singi/kaiki/kaiki/kaikiyoteian812.html （2026年12月1日〜12月18日の18日間、日程PDF添付あり）
- 日程表は日次ごとに摘要が入り、複数日にまたがる行（委員会など）は後ろの日付の摘要欄が空欄になります。空欄の日を「休会」と断定しないでください。

## 議案

- 入口: https://www.city.koshigaya.saitama.jp/gikai/singi/gian/index.html
- 市長提出議案は会期ごとに `gian/sityo/sityogian<年2桁><月2桁>.html`。議案番号・議案名・概要がHTML表で載ります。例: 令和8年12月定例会 https://www.city.koshigaya.saitama.jp/gikai/singi/gian/sityo/sityogian812.html （第102〜127号の26件）
  - 添付PDFは「議案目次（印刷用）」（`files/shichougian812.pdf`）で、議案書本文のPDFではありません。条例改正の条文や金額の詳細はHTML概要にない場合があり、その場合は解説に「未確認」と明記します。
  - 補正予算がある会期は「補正予算書及び補正予算説明書」PDF（例: `files/hosei0812.pdf`、約20MB・140ページ）と「事業別補正予算説明書」PDF、「病院事業会計補正予算書」PDFが添付されます。補正予算書は画像PDFでテキスト抽出ができないため、総則・第1表のページを画像として目視確認します。病院事業会計のPDFはテキスト抽出できます。
  - HTML表には誤字があり得ます（例: 第102号議案名「教育員会委員」、第123号概要「7憶」）。議案名は議案目次PDFと照合してください。
- 議員提出議案 `gian/giin/`、委員会提出議案 `gian/iinkai/` は別ページで、提出があった会期だけ一覧に現れます。令和8年12月定例会分は委員会提出議案が1件（委第3号議案、https://www.city.koshigaya.saitama.jp/gikai/singi/gian/iinkai/iinkaigian812.html ）掲載され、議員提出議案の掲載はありません（2026年12月21日確認）。
- 議案付託表 `gian/futaku/gianfutaku<年2桁><月2桁>.html`（12月は `gianfutaku8012.html` と桁数が違うので一覧から辿ること）。付託先委員会が議案番号順に載り、委員会名は各委員会の先頭行だけに入ります。人事案件（同意・意見を求める議案）は付託表に載りません。
- 委員会審査結果 `gian/sinsakekka/` は会期ごとに掲載されます。令和8年12月定例会分は https://www.city.koshigaya.saitama.jp/gikai/singi/gian/sinsakekka/iinkaikekka812.html に掲載済みで、付託24件（第104〜127号）はいずれも「原案可決」表記でした（2026年12月21日確認）。委員会開催日は委員会日程 https://www.city.koshigaya.saitama.jp/gikai/singi/kaiki/iinkai/iinkainittei812.html （民生・環境経済・建設は12月14日、総務・こども・教育は12月15日、予算決算全体会は12月11日・18日）。

## 議決結果（会議の結果）

- 一覧: https://www.city.koshigaya.saitama.jp/gikai/singi/gian/giketsu/index.html
- 会期ごとに `giketsu/gikaikekka<年2桁><月2桁>.html`。令和8年12月定例会分は https://www.city.koshigaya.saitama.jp/gikai/singi/gian/giketsu/gikaikekka0812.html に掲載済みです（添付の審議結果PDF `files/gikaikekka81218.pdf` に議案ごとの結果。第102・103号は同意可決、その他市長提出24件と委第3号は原案可決。第104・107・108・109・110・115号は賛成多数、その他は全員一致。2026年12月21日確認）。議員別賛否は含まれていませんでした。

## 一般質問

- 通告一覧は `gikai/singi/tukok/ippan<年2桁><月2桁>.html`。質問日・開始予定時刻・発言順・議席番号・質問者と、質問事項の題名が表で載ります。例: 令和8年12月定例会 https://www.city.koshigaya.saitama.jp/gikai/singi/tukok/ippan812.html （12月7〜10日の4日間、21人）
- 通告だけでは答弁は分かりません。一般質問の収録は会議録の公開後に行い、通告から答弁を推測しないでください。

## 会議録・中継録画

- 会議録検索: https://ssp.kaigiroku.net/tenant/koshigaya/pg/index.html （JavaScript画面。収録一覧と本文の取得方法は未確認。一般質問の正式版収録の前に検証が必要です）
- 議会中継・録画: https://koshigaya.gijiroku.com/

## 議員・会派・委員会

- 議員名簿（議席番号順）: https://www.city.koshigaya.saitama.jp/gikai/giin/meibo.html （氏名・議席番号・会派名・住所（連絡所）・電話・メール。データには氏名と会派だけを収録し、住所・電話・メールは入れません。2026年12月15日確認時点で31人、議席23番は空席）
- 会派名簿: https://www.city.koshigaya.saitama.jp/gikai/giin/kaiha.html （会派名・人数・議員名。無所属は会派として数えず、議員の `faction_id` を省略します。2026年12月15日確認時点で7会派＋無所属2人）
- 委員会等名簿: https://www.city.koshigaya.saitama.jp/gikai/giin/iinkai.html （総務・民生・環境経済・建設・こども・教育・予算決算の各常任委員会ほか）

## 予算・決算

- 予算: https://www.city.koshigaya.saitama.jp/kurashi_shisei/shisei/yosankessan/yosan/index.html
- 決算: https://www.city.koshigaya.saitama.jp/kurashi_shisei/shisei/yosankessan/kessan/jikobetumeisai/index.html
- 予算推移（`data/budgets.json`、2023〜2026年度収録済み）: 各年度の「当初予算の概要」ページ（総額と目的別内訳）で照合し、千円単位の款別金額は各年度の「当初予算 査定状況」ページの「一般会計 款別査定状況（歳入・歳出）」表（表示単位：千円）で確認する。費目は民生費・教育費・衛生費・総務費・土木費・公債費・消防費・商工費＋「その他」（議会費・労働費・農林水産業費・災害復旧費・諸支出金・予備費の合計）で、合計が総額と一致すること。年度は新しい順に並べる。令和6年度の概要ページはファイル名がr5だが内容は令和6年度（yosan/R06/koshigaya_contents_r5toushogaiyo.html）。

## 過去会期の収録（2023年〜2026年9月、2026年12月20日確認）

- 2023年3月〜2026年9月の定例会15会期と臨時会8回（各年1月・4月または5月）を収録済み。市長提出議案番号は年通しで欠番なし（2023年第1〜127号、2024年第1〜148号、2025年第1〜159号、2026年第1〜127号）。
- URL規則の実測: 市長提出 `sityogian<令和年><月2桁>.html`（2023年1・3・12月は404で議会だより審議結果を代替原資料とした）、議員提出 `giingian<令和年><月2桁>.html`、委員会提出 `iinkaigian<令和年><月2桁>.html`、委員会審査結果 `iinkaikekka<令和年><月2桁>.html`、会議の結果は年により `gikaikekka<令和年><月2桁>.html`／`gikaikekka0<令和年><月2桁>.html`（2025年12月・2026年9月は0付き）、会期日程は主に `kaikinittei<令和年><月2桁>.html`、委員会日程 `iinkainittei<令和年><月2桁>.html`、通告 `ippan<令和年><月2桁>.html`（2026年3月は `daihyouippan803`）。命名に揺れがあるため一覧ページから辿るのが確実。
- 議決結果は会議の結果ページの文章と審議結果PDF（原案可決／同意可決／認定可決等）で確認する。人権擁護委員候補者の意見案は「同意可決」→ `consented`、専決処分承認案は `ratified`、利益処分及び決算認定は `certified`（解説に「原案可決及び認定可決」を明記）。
- 一般質問・代表質問は全会期とも未収録（保留）。会議録検索システムはJavaScript画面で本文リンクを取得できず、自動収集の制限もあるため。通告人数のみ記録済み。議会だよりには答弁要旨の一部があるが、対応付けの確実性から収録していない。
- 委員会は開催日が特定できた2024年3・6・12月と2025年12月のみ収録（計19件）。他会期は日程が複数日にまたがる等の理由で議案審査日を特定できず保留。
- 令和6年4月臨時会は会議の結果ページのURLを確認できず、可決として収録し解説に賛否内訳未確認と明記した。
- 議会だより（`gikai/dayori/<年>/<号>-2-3.html` 等）が審議結果・代表質問人数の代替原資料になる。

## 未確認項目（2026年12月21日時点）

- 令和8年12月定例会の一般質問21人の会議録公開（未公開のため未収録。公開後に収録予定）
- 会議録検索システムの収録範囲と本文取得方法、議会だよりの所在と賛否表の有無
- 議案書本文（条例改正の条文・金額詳細）の公式入手先。HTML概要にない詳細（第104号の定数人数、第107〜111号の給与・期末手当の変更幅、第112号の移転先、第115号の敬老祝金の金額・対象など）は未確認として解説に明記済み
