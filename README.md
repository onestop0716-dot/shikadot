# shikadot

鹿ドット（SHIKA DOT）の公式リンク集ページです。GitHub Pages で公開します。

- 公開URL: https://onestop0716-dot.github.io/shikadot/
- `index.html` … ページ本体（スタイルもこの中にあります）
- `assets/` … ロゴ、商品写真、共有用画像、アイコン

## モールの追加・リンク先の変更

`index.html` の「ふるさと納税リンク集」にある `<li>…</li>` が、ボタン1つ分です。

- 追加: `<li>…</li>` を1つコピーして、`href`・ロゴ・モール名を書き換える
- リンク先の変更: `href="…"` の中身だけを書き換える（URLの `&` は `&amp;` と書く）
- 並び順の変更: `<li>…</li>` ごと上下に入れ替える

## モールのロゴを画像にする

ロゴ画像を `assets/` に置き、`<span class="mall-logo">…</span>` を
`<img class="mall-logo" src="assets/ファイル名.png" alt="">` に置き換えます。
