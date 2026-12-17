# HIRObill v2.2 公開・運用手順書

## 同梱ファイル
- `index.html` : HIRObill v2.2 アプリ本体（承認制ログイン・権限管理・画像含むマルチデバイス同期・店舗/インボイス一覧・AI OCR・Shift_JIS/UTF-8 CSV・Excel3シート・API連携・前期比較・通知・操作ログ）
- `manifest.json` / `sw.js` : PWA・オフライン対応設定
- `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` : HIROシリーズ統一アイコン
- `firebase-config.example.js` : Firebase Realtime Database URL設定テンプレート
- `docs/` : 設計・要件定義仕様書一式

## 1. GitHub Pages 公開手順
1. GitHubでリポジトリ（例：`hirobill`）を作成。
2. このZIPの中身をすべてアップロード。
3. **Settings → Pages** で `main` / `/(root)` を選択して保存。
4. 発行されたURLをiPhoneのSafariで開き「ホーム画面に追加」すると、HIROシリーズと同じアイコンで起動します。

## 2. マルチデバイス同期・承認制・税理士閲覧アカウントの運用
1. 初回は「管理者PIN」タブから初期PIN `HIRO2026` でログインします。
2. 「設定」→「Firebase Realtime Database URL」にURLを入力して保存します（全デバイス共通にする場合は `firebase-config.example.js` を `firebase-config.js` にリネームしてURLを記入してください）。
3. 利用者は「新規利用申請」からID・パスワードを申請します。
4. 管理者が「設定 → 承認・ユーザー管理」で **承認** し、権限を **「一般（登録・編集可）」** または **「閲覧専用（税理士向け・閲覧＆出力のみ）」** に設定します。
5. 撮影した領収書画像も自動で軽量圧縮されてクラウド同期されるため、別のスマホ・PCからでも写真を確認できます。
