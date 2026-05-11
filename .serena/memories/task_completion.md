# タスク完了時にすべきこと

## 通常の開発タスク完了時
1. `npm run build` でビルドエラーがないことを確認
2. `npm run dev` で開発サーバーを起動し、変更が正しく反映されているか確認
3. Git でコミット・プッシュ（mainブランチへのpushで自動デプロイ）

## ブログ記事追加時
1. `src/content/blog/` に Markdown/MDX ファイルを作成
2. フロントマターに必須フィールド（title, description, pubDate, tags）を記述
3. `npm run build` でビルドエラーがないことを確認
4. main ブランチにプッシュ → GitHub Actions が自動デプロイ

## 仕様変更を伴う大きな変更の場合（OpenSpec ワークフロー）
1. `openspec list` で既存の変更と競合がないか確認
2. `openspec/changes/<change-id>/` にプロポーザルを作成
3. `openspec validate <change-id> --strict` で検証
4. 実装後、`openspec archive <change-id> --yes` でアーカイブ

## テスト・リント
- テストフレームワーク: 未設定（テストなし）
- リンター: 未設定
- 型チェック: `npm run astro -- check`（必要に応じて）

## 注意事項
- プロジェクトに仮想環境は不要（Node.js プロジェクト）
- テスト・リンターがないため、ビルドが通ることが品質確認の基準
