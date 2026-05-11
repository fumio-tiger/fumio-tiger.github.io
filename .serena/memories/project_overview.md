# プロジェクト概要

## 目的
fumio-tiger.github.io は Astro フレームワークで構築された個人ブログサイトです。
GitHub Pages でホスティングされており、URL は https://fumio-tiger.github.io/

サイト名: "No Man's Land"
サイト説明: "インターネットの片隅でひっそりと暮らしたいです"

## ディレクトリ構造
```
fumio-tiger.github.io/
├── src/
│   ├── content/
│   │   └── blog/          # Markdown/MDX ブログ記事
│   ├── components/        # Astro コンポーネント
│   ├── layouts/           # レイアウトテンプレート
│   ├── pages/             # Astro ページ（ルーティング）
│   │   ├── blog/[...slug].astro
│   │   ├── tags/[tag].astro
│   │   └── index.astro
│   ├── styles/            # CSS スタイル
│   ├── assets/            # 静的アセット
│   ├── consts.ts          # サイト定数
│   └── content.config.ts  # コンテンツコレクション設定
├── public/                # 公開静的ファイル
├── openspec/              # OpenSpec スペック駆動開発システム
│   ├── project.md
│   ├── specs/
│   └── changes/
├── .github/workflows/
│   └── deploy.yml         # GitHub Actions デプロイ設定
├── astro.config.mjs       # Astro 設定
├── package.json
└── tsconfig.json
```

## デプロイ
- mainブランチへのpushで GitHub Actions が自動ビルド＆デプロイ
- GitHub Pages を使用
