# TidyPaste — Landing Page

**TidyPaste**（v1.0.0）の公式ランディングページです。

- Word・ウェブの選択・PDF ビューアからコピーした文を、読める Markdown として貼る
- `.doc` / `.docx` / `.pdf` は開かない。ページ全体の Clipper でもない
- 日本語 / English 切り替え、Buy Me a Coffee

このフォルダは静的サイトです（`index.html` 1枚 + 補助ファイル）。フレームワークは使いません。

## ステータス

GitHub リポジトリ `tidy-paste-lp`。Vercel 公開 URL は https://tidy-paste-lp.vercel.app/ （デプロイ後）。

GA4 は **未設定**。公開前に専用プロパティを作り、`index.html` にその `G-` だけを入れる。会社HPの `G-774DT6CW0W` は使わない。正本: `01Google/運用_GA4サイト管理.md`。

## ローカルで見る

```bash
cd TidyPaste_LP
python3 -m http.server 8080
```

ブラウザで http://localhost:8080 を開きます。

## 公開先

| 項目 | 値 |
|------|-----|
| GitHub リポジトリ | https://github.com/crossbeat461-a11y/tidy-paste-lp |
| Vercel | https://tidy-paste-lp.vercel.app/ |
| GA4 測定 ID | 未設定（専用プロパティ作成後に記入） |
| Search Console 確認ファイル | `google8a8913465dda62dd.html`（他 LP と同一トークン） |

## OG 画像

`og.svg` を用意しています（1200×630 相当のベクター）。

## バージョンを上げるとき

`index.html` の現在の版番号を置換:

- `<title>` と meta / JSON-LD
- ヒーローの `#version-badge`
- フッター
- `#changelog` の先頭に `.release` を追加（`latest` クラスを新しい方へ）

`og.svg` と `sitemap.xml` の日付も必要なら更新します。

## リンク

- プラグイン本体: https://github.com/crossbeat461-a11y/tidy-paste
- Community plugins: https://obsidian.md/plugins?id=tidy-paste
- Releases: https://github.com/crossbeat461-a11y/tidy-paste/releases/latest
- K-Tech Studio: https://k-tech-lab.vercel.app/
- Buy Me a Coffee: https://buymeacoffee.com/k_tech_studio
