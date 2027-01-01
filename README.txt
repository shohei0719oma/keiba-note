# KEIBA NOTE（個人用Webアプリ）

## できること
- 馬連・3連複・ワイド・馬単・3連単の買い目計算
- 買い目の均等買い（100円単位で端数切り捨て）
- レース別の購入額・払戻額・メモの記録
- 通算収支・回収率・券種別・競馬場別の集計
- JSONバックアップの書き出し・読み込み
- PWA対応（HTTPSで公開するとホーム画面追加・一部オフライン利用が可能）

## 公開方法（GitHub Pages）
1. GitHubにログインし、新しいPublicリポジトリを作成（例: keiba-note）。
2. このZIPを解凍し、`index.html` `manifest.webmanifest` `sw.js` `icon.svg` をリポジトリ直下にアップロード。
3. GitHubのリポジトリで Settings → Pages を開く。
4. Build and deployment を「Deploy from a branch」、Branchを「main」、Folderを「/(root)」にして Save。
5. 公開された `https://ユーザー名.github.io/keiba-note/` をiPhoneのSafariで開く。
6. Safariの共有ボタン →「ホーム画面に追加」→「追加」。

## 大切な注意
- 記録データは利用中の端末・ブラウザのlocalStorageに保存されます。サーバーには同期されません。
- SafariのWebサイトデータを消すと記録が消える可能性があります。分析画面の「データを書き出す」で定期バックアップしてください。
- 端末間同期・アカウントログイン・自動オッズ取得は未実装です。
- GitHub Pagesで公開するリポジトリをPublicにすると、アプリのソースコードは公開されます。ただし、localStorageの記録内容自体はGitHubには送信されません。
