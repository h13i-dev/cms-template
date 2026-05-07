# Sample Blog

ヘッドレスCMS連携を学習するための、HTML + CSS（最小限のJS）で構築された静的テンプレート。

## ファイル構成

```
sample/
├── index.html                      # トップページ
├── news/
│   ├── index.html                  # お知らせ一覧（年別タブ＋カテゴリ絞込）
│   ├── category-info.html          # カテゴリ別: お知らせ
│   ├── category-product.html       # カテゴリ別: 製品
│   ├── category-event.html         # カテゴリ別: イベント
│   └── article-detail.html         # 記事詳細テンプレート
├── tag/
│   └── tag-sample.html             # タグ別一覧テンプレート
├── assets/
│   └── css/
│       ├── reset.css               # 最小CSSリセット
│       ├── base.css                # カラー変数・タイポグラフィ
│       ├── layout.css              # header / footer / container
│       └── components.css          # card / badge / year-tab / pagination
└── README.md
```

## 動作確認

ローカルサーバを立てるか、ブラウザで `index.html` を直接開いて確認できる。

```bash
# 例: 任意のローカルサーバ
npx serve .
```

## ヘッドレスCMSスキーマ想定

このテンプレートをCMSに接続する際の想定スキーマ。

### Article（記事）

| フィールド    | 型              | 備考                          |
| ------------- | --------------- | ----------------------------- |
| `title`       | string          | 記事タイトル                  |
| `slug`        | string          | URL用識別子                   |
| `publishedAt` | datetime        | 公開日時                      |
| `body`        | richText / HTML | 本文                          |
| `category`    | ref(Category)   | 単一参照                      |
| `tags`        | ref(Tag)[]      | 複数参照                      |
| `thumbnail`   | image           | サムネイル画像                |

### Category

| フィールド | 型     | 値の例                    |
| ---------- | ------ | ------------------------- |
| `name`     | string | お知らせ / 製品 / イベント |
| `slug`     | string | info / product / event    |

### Tag

| フィールド | 型     | 値の例                                                       |
| ---------- | ------ | ------------------------------------------------------------ |
| `name`     | string | 新製品 / アップデート / セミナー / 重要 / メンテナンス       |
| `slug`     | string | new-product / update / seminar / important / maintenance     |

## 主要機能

| 機能                       | 実装場所                              | 動作                                                         |
| -------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| 年別タブ切替               | `news/index.html` のJS                | `data-year` 属性で記事をフィルタ                             |
| カテゴリ絞込               | `news/index.html` のJS                | `data-cat` 属性で記事をフィルタ                              |
| カテゴリ別ページ           | `news/category-*.html`                | 各カテゴリ専用の一覧ページ                                   |
| タグ別ページ               | `tag/tag-*.html`                      | 同タグの記事を表示                                           |
| 記事詳細                   | `news/article-detail.html`            | 本文・タグ・前後ナビを含む                                   |

## CMS連携時のヒント

- 静的HTMLの繰り返し部分（`<li class="article-item">`）をテンプレート化し、CMSのAPIから取得した記事配列をループ展開する
- カテゴリbadgeは `badge--{slug}` の形でクラスを動的に組み立てる
- 年別タブはAPIで取得した `publishedAt` の年を `Set` でユニーク化して動的に生成可能
- タグページはタグの `slug` をURLパラメータにして、API側でフィルタした記事を表示する設計が一般的

## カラーパレット

| 用途           | 値        |
| -------------- | --------- |
| 本文テキスト   | `#1a1a1a` |
| 補助テキスト   | `#6b7280` |
| ボーダー       | `#e5e7eb` |
| アクセント     | `#1f3a5f` |
| アクセント淡色 | `#f4f7fb` |
