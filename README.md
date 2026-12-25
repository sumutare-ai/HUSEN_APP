# ペタッと半月ボード（PWA）

横軸が半月（1日〜15日 / 16日〜月末）、縦軸が重要度の付箋ボードです。
付箋のデータは端末の `localStorage` に自動保存され、外部サーバーには送信されません。

## GitHub Pages で公開する手順

1. GitHubで新しいリポジトリを作成する（Public推奨。名前は例: `sticky-board`）
2. このフォルダの中身（`index.html`, `manifest.json`, `sw.js`, `icons/`）をすべてアップロードする
3. リポジトリの **Settings** → **Pages** を開く
4. **Source** を `Deploy from a branch`、**Branch** を `main` / `/ (root)` にして **Save**
5. 1〜2分待つと `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます

## iPad のホーム画面に追加する手順

1. iPad の **Safari** で上記のURLを開く
2. 右上の **共有ボタン** → **ホーム画面に追加** をタップ
3. ホーム画面の「半月ボード」から起動すると、オフラインでもアプリのように使えます
