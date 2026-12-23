# realtimedeutsch
# リアルタイムドイツ語 - デプロイ用Webアプリ一式

ドイツ語の単語・成句・文章を1文字ごとにリアルタイム解析（意味・性・格・逐語訳・予想単語）するスタンドアロンPWAです。

## 同梱ファイル
- `index.html`: アプリ本体（内蔵辞書743語＋825活用形＋37成句、個人端末BYOK方式のGemini API / Google翻訳API連携機能付き）
- `manifest.webmanifest`: スマホの「ホーム画面に追加」対応（PWAマニフェスト）
- `sw.js`: オフラインキャッシュ用 Service Worker（外部API通信はキャッシュ対象外）
- `icon.svg`: アプリアイコン

## Webアプリとして公開（ロンチ）する手順

### 方法A: Netlify Drop（最短・無料・コマンド不要）
1. このZIPファイルを解凍し、中身のフォルダ（`index.html` が直下にあるフォルダ）を用意する。
2. ブラウザで Netlify Drop (`https://app.netlify.com/drop`) を開く。
3. フォルダをそのままドラッグ＆ドロップすると、数秒でHTTPSの公開URLが発行される。
4. 発行されたURLをスマホのSafari / Chromeで開き、「共有」→「ホーム画面に追加」でアプリ化完了。

### 方法B: GitHub Pages（無料・継続更新しやすい）
1. GitHubで新しいパブリックリポジトリを作成し、このフォルダ内の4ファイル（`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`）をアップロードする。
2. リポジトリの `Settings` → `Pages` → `Branch` で `main` / `/ (root)` を選んで保存する。
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される。

## 個人端末でのAI（Gemini API）接続手順
1. 公開したURLを開き、右上の「AI設定」をタップする。
2. 画面内のリンク（`https://aistudio.google.com/api-keys`）から各自が発行した Gemini APIキーを入力する（キーは各自のブラウザ `localStorage` にのみ保存され、他の人とは共有されません）。
3. 「✨ 無料枠で使えるモデルを自動選択」を押すと、応答する無料枠対応モデルを自動探索して保存します。
