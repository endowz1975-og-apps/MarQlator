# MarQlator（マーカレーター）

アルミフレームなどにケガキ線を入れる位置を計算するブラウザアプリです。図面のピッチを順に入れるだけで、基準からの累積寸法が出るので、コンベックスを引きながら電卓を叩かなくて済みます。

- 使う: https://marqlator.endowz1975.workers.dev/
- 使い方: https://marqlator.endowz1975.workers.dev/manual.html
- インストール不要。スマホ・PCのブラウザで動き、ホーム画面に追加すればオフラインでも使えます。

![MarQlator の画面](https://oreslab.endowz1975.workers.dev/img/marqlator.png)

## できること

- **5種類の計算**：累積ピッチ・等ピッチ・円周割り・座標・対角を、シートで切り替えます（スマホは左右フリック）。
- **結果は表と図**で表示します。対角寸法や角度、実測との差もわかります。
- **入力しやすいキー**：PC は浮動テンキー、スマホは ± ＋ − × の補助キー付き。
- **ファイルで持ち運び**：全シートを `.mqnyar` ファイルに保存・読み込みできます。インストールすれば、PC ではダブルクリックで開けます。

## ファイル（.mqnyar）

俺のアプリ（Ore-Apps）共通の保存形式です。中身は ZIP で、どのアプリのデータかを示す札（`mimetype`）と、データ本体（`manifest.json`）が入っています。アプリごとに拡張子が分かれていて（ProMa-C.A.T は `.pmnyar` など）、ほかのアプリのファイルを開こうとすると「○○用のデータです」と表示して、そのアプリへの案内を出します。読み書きの部品は `app/nyar.js` で、どのアプリも同じものを使っています。

## 作り方（開発者向け）

- ビルドは不要です。アプリ本体は `app/index.html`、ファイルの読み書きは `app/nyar.js`（全アプリ共通）。
- 手元で確認: `py -m http.server 8080 --directory app` → http://localhost:8080/
- 公開（Cloudflare）: `npx wrangler deploy`（`app/` を配信）
- 中身を変えたら、`app/sw.js` の先頭の版（`kegaki-calc-v…`）を上げてください（オフライン用の保存が入れ替わります）。

## ライセンス・クレジット

- コード: MIT License（`LICENSE`）
- 猫の画像（`assets/`・`app/cat.webp`）: 転用・再配布はご遠慮ください。
- プログラムを書くのは、Anthropic 社の Claude 君に丸ごとぶん投げました。
