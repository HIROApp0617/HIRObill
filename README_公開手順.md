# HIRObill v2.8 公開・運用手順書

## 同梱ファイル（全18ファイル）
- `index.html` : HIRObill v2.8 アプリ本体（AI OCR爆速化［MINIMAL/LOW思考モード制御・接続済みモデルキャッシュ・無駄な事前通信廃止・4G向け1100px軽量高画質送信・処理秒数表示］・管理者PINログイン直後からフル利用可能・ユーザーID別データ完全分離・アプリ利用承認制・自動ログイン・停止/削除時の自動ログアウト・マルチデバイス同期・CSV/Excel出力）
- `firebase-config.js` : Firebase Realtime Database 自動接続設定済みファイル
- `firebase-config.example.js` : Firebase接続設定テンプレート
- `manifest.json` / `sw.js` : PWA・オフライン対応＆最新ファイル優先取得（Network-First / v2.8.0）
- `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` : HIROシリーズ統一アイコン
- `docs/` : 設計・要件定義仕様書一式

## 1. GitHub Pages 公開・更新手順
1. GitHubリポジトリ（例：`hirobill`）にこのZIPの中身をすべてアップロード（既存ファイルは上書き）し、**Commit changes** を実行します。
2. 1〜2分後にPC・タブレット・スマホでHIRObillを開き直すと v2.8 が反映されます（ホーム画面アプリに古い表示が残る場合は一度アプリを完全終了して開き直してください）。

## 2. AI OCR（高速自動読み取り）の設定と使い分け
1. 「設定」タブの **「AI OCRモデル」** は通常 **「自動（最速モデル優先・おすすめ）」** のままで最速の `gemini-3.5-flash-lite`（MINIMAL思考）または `gemini-3.6-flash` が自動選択されます。
2. 手書き領収書など読み取りにくい書類が多いときだけ、モデルを **「Gemini 3.8 Flash（高精度・手書き向け）」** に切り替えられます。
3. 読み取り完了後、プレビュー下に処理秒数（例：`1.8秒`）と使用モデルが表示されます。
