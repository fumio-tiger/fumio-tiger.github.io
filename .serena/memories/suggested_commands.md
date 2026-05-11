# 開発コマンド一覧

## 日常的な開発コマンド
```bash
# 依存関係のインストール
npm install

# 開発サーバー起動（localhost:4321）
npm run dev

# プロダクションビルド（./dist/ に出力）
npm run build

# ビルドのプレビュー
npm run preview

# Astro CLI コマンドの実行
npm run astro -- <command>
```

## Astro CLI コマンド
```bash
# 利用可能なコマンドを確認
npm run astro -- --help

# インテグレーションの追加
npm run astro -- add <integration>

# 型チェック
npm run astro -- check
```

## OpenSpec コマンド（仕様駆動開発）
```bash
# アクティブな変更一覧
openspec list

# 仕様一覧
openspec list --specs

# 変更・仕様の詳細表示
openspec show <item>

# 検証
openspec validate <item> --strict

# 変更のアーカイブ
openspec archive <change-id> --yes
```

## システムユーティリティ（Darwin/macOS）
```bash
# ファイル検索
find . -name "*.astro"
rg -n "pattern" src/    # ripgrep による全文検索

# Git
git status
git log --oneline
git diff
```

## 注意事項
- テストフレームワークは未設定（設定なし）
- リンター・フォーマッターは未設定
- 仮想環境は不要（Node.js プロジェクト）
