# engilaboo.com 移行プラン: WordPress → Astro (ConoHa Wing継続)

## ゴール

- 記事データ・画像データを **すべて GitHub で管理** する
- ホスティングは **ConoHa Wing 継続**（既存契約を活かす）
- デプロイは **GitHub Actions 経由**（push したら自動で反映）
- 既存記事の URL は可能な限り維持し、SEO 影響を最小化する

## 構成

```
┌────────────────────┐    git push     ┌──────────────────┐
│ GitHub Repository  │ ──────────────► │  GitHub Actions  │
│ (記事MD + 画像)     │                  │ (Astro build)    │
└────────────────────┘                  └────────┬─────────┘
                                                 │ rsync over SSH
                                                 ▼
                                        ┌──────────────────┐
                                        │  ConoHa Wing     │
                                        │  public_html/    │
                                        │  (静的HTML配信)   │
                                        └──────────────────┘
```

## 技術スタック

| 項目              | 採用                                       |
| ----------------- | ------------------------------------------ |
| サイトジェネレータ | Astro (Content Collections + MDX)          |
| スタイリング       | Tailwind CSS（または素の CSS、後で判断）   |
| ホスティング       | ConoHa Wing (Apache + 静的配信)            |
| CI/CD             | GitHub Actions（rsync over SSH）           |
| 記事フォーマット   | Markdown / MDX + frontmatter               |
| 画像配置           | `src/assets/blog/<slug>/`（Astro Image最適化対象） |

## 事前調査（実装前に確定すべき項目）

- [ ] **WP パーマリンク構造の確認**
  WordPress 管理画面 → 設定 → パーマリンク設定 を確認。
  例: `/%postname%/` か `/?p=123` か `/%category%/%postname%/` か。
  → これによりリダイレクト設計が決まる。
- [ ] **ConoHa Wing の SSH 接続情報**
  コントロールパネル → サーバー管理 → SSH からキー登録 & ホスト/ユーザ名取得。
- [ ] **記事数の正確な確認**
  WP REST API `/wp-json/wp/v2/posts?per_page=1` のレスポンスヘッダ `X-WP-Total` で総数取得。
- [ ] **使用中プラグインの確認**
  Shortcode や独自ブロックを使っていないか（移行で壊れる可能性のあるもの）。
- [ ] **カテゴリ・タグ体系の確認**
  Astro Content Collection のスキーマ設計に直結。

## フェーズ別作業

### フェーズ 1: 記事エクスポートスクリプト（最初に着手）

**ディレクトリ**: `scripts/export/`

**入力**: WP REST API `https://www.engilaboo.com/wp-json/wp/v2/`

**出力**:
- `content/blog/<slug>/index.md` — 記事本体（frontmatter付き）
- `content/blog/<slug>/images/<filename>` — 記事に紐づく画像

**処理内容**:
1. `posts` エンドポイントから全記事取得（ページネーション対応）
2. `categories`, `tags`, `media` も取得し ID → 名前/URL のマップ作成
3. 各記事について:
   - HTML 本文を `turndown`（+ GFM プラグイン）で Markdown 化
   - 本文中の `<img src="https://www.engilaboo.com/wp-content/uploads/...">` を抽出
   - 画像をローカルにダウンロード（`content/blog/<slug>/images/` 配下）
   - 本文の画像参照パスを相対パスに書き換え
   - frontmatter を生成して `index.md` を書き出す

**frontmatter スキーマ案**:
```yaml
---
title: "記事タイトル"
slug: "post-slug"
pubDate: 2024-01-15
updatedDate: 2024-02-01
description: "記事の抜粋"
heroImage: "./images/hero.jpg"
categories:
  - tech
tags:
  - terraform
  - gcp
draft: false
wpId: 123  # 旧WP記事ID（リダイレクトマップ生成用に保持）
---
```

**使用ライブラリ候補**: `node-fetch`, `turndown`, `turndown-plugin-gfm`, `gray-matter`, `sharp`（画像最適化が必要なら）

### フェーズ 2: Astro プロジェクト構築

1. `npm create astro@latest -- --template blog` でスキャフォールド
2. `src/content/config.ts` でスキーマ定義（上記 frontmatter に対応）
3. ルーティング: `src/pages/[...slug].astro` で WP と同じパス構造を再現
4. 一覧/カテゴリ/タグ/RSS/sitemap を実装
5. デザインを engilaboo.com の見た目に近づける（または刷新）

### フェーズ 3: ConoHa Wing デプロイ検証

**先に「ハローワールド」だけで経路を通す**:
1. ConoHa Wing で SSH 鍵を登録、ローカルから接続確認
2. ダミー `index.html` を `~/public_html/` に rsync で配置
3. GitHub Actions に `.github/workflows/deploy.yml` を追加
   - `secrets.CONOHA_SSH_KEY` / `CONOHA_HOST` / `CONOHA_USER` を設定
   - 手動トリガー（`workflow_dispatch`）で疎通確認
4. ステージング用サブドメイン（例: `stg.engilaboo.com`）を ConoHa Wing で作って先に試すと安全

**ワークフロー骨子**:
```yaml
name: deploy
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run build
      - uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.CONOHA_SSH_KEY }}
      - run: |
          rsync -avz --delete \
            -e "ssh -o StrictHostKeyChecking=no" \
            dist/ ${{ secrets.CONOHA_USER }}@${{ secrets.CONOHA_HOST }}:~/public_html/
```

### フェーズ 4: リダイレクト設計と切り替え

1. **`.htaccess` の準備**
   - 旧 WP URL → 新 Astro URL の 301 リダイレクト
   - パーマリンク `/?p=123` 形式の場合: `wpId` から新 slug への変換マップを Astro ビルド時に生成し `.htaccess` に流し込む
   - 末尾スラッシュの統一
2. **本番切り替え手順**
   - WordPress を `~/public_html_wp_backup/` などに退避（DB バックアップも別途取得）
   - Astro のビルド成果物を `~/public_html/` に配置
   - 表示確認、リダイレクト確認、RSS 確認
3. **切り替え後の確認**
   - Google Search Console で sitemap 再送信
   - `Fetch as Google` で代表 URL の確認
   - アクセスログ（ConoHa Wing 提供）で 404 を監視 → 必要に応じてリダイレクト追加

## オープン項目（決めかね中）

- **MDX を使うか素の MD か**
  既存記事に独自コンポーネント（埋め込み等）がなければ MD で十分。あれば MDX。
- **コメント機能の扱い**
  WP 上にコメントがあるか確認。あれば Giscus / utterances 等の検討、もしくは廃止。
- **検索機能**
  Pagefind（ビルド時インデックス、静的サイトとの相性良）を入れるか、なしで運用するか。
- **デザインの刷新有無**
  既存 WP テーマを再現するのか、これを機にリニューアルするのか。

## 進捗トラッキング

- [ ] 事前調査の完了
- [ ] フェーズ1: エクスポートスクリプト完成
- [ ] フェーズ2: Astro プロジェクト構築
- [ ] フェーズ3: デプロイ経路の疎通確認
- [ ] フェーズ4: リダイレクト設計
- [ ] 本番切り替え
