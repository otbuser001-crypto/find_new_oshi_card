# find_new_oshi_card

イベント「見つけよう、次の推し🎙️」の紹介カードページ（静的サイト・ビルド不要）。
find_new_oshi（参加配信者紹介ページ）と同じく GitHub Pages で配信し、自社ドメインを後から接続する想定です。

## ファイル
- `index.html` / `styles.css` / `cards.css` / `app.js` … ページ本体
- `config.js` … イベントURL・並びのランダム化・最初の表示（ならべて／横にめくる）
- `cards.js` … 掲載データ（31名）
- `assets/png/<ID>.png` … 保存用のカード画像（1600×800）、`<ID>.webp` は表示用
- `assets/cards/` … カード画像の元（提出画像を縮小したもの）
- `assets/ogp.png` … OGP 画像

## ドメイン接続のメモ
- 独自ドメインを使う場合は、リポジトリの Settings → Pages で Custom domain を設定（`CNAME` ファイルが作られます）
- `index.html` の `og:image` / `twitter:image` は相対パスです。ドメイン確定後に `https://<ドメイン>/assets/ogp.png` へ書き換えてください
- 公開まで検索避けのため `<meta name="robots" content="noindex, nofollow">` を入れています。公開時に外すか判断してください
