# ブログ記事の規約

## ファイル配置
- ブログ記事は `src/content/blog/` に Markdown（.md）または MDX（.mdx）で作成
- ファイル名は日本語でも可（例: `Astroの導入メモ.md`）

## フロントマター（必須・任意フィールド）
```yaml
---
title: '記事タイトル'          # 必須: string
description: '記事の説明'      # 必須: string
pubDate: '2026/3/1'           # 必須: 日付（YYYY/M/D 形式）
updatedDate: '2026/3/5'       # 任意: 更新日
tags: ['Astro', 'TypeScript'] # 必須: タグの配列（少なくとも1つ）
draft: false                  # 任意: true にすると非公開（デフォルト: false）
---
```

## コンテンツ規約
- 本文は日本語で記述
- Markdown の標準構文が使用可能
- 画像は `/images/` パスで参照（public/ ディレクトリ以下に配置）

## コードスタイル
- インデント: タブ（.astro/.ts ファイル）
- 言語: TypeScript（型定義あり）
- コメント: 日本語で記述

## ルーティング
- ブログ記事: `/blog/<slug>` （スラッグはファイル名から自動生成）
- タグページ: `/tags/<tag>`
- RSS フィード: `/rss.xml`
