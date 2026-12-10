わたしの街 ― 自分のURLで公開して、iPhoneで全画面で遊ぶための一式

■ 中身
  index.html            ゲーム本体（Claudeで公開しているものと同じ）
  manifest.webmanifest  ホーム画面に追加したときの設定（全画面・横向き）
  icon-180/192/512.png  ホーム画面のアイコン

■ GitHub Pages で公開する例
  1. GitHub で新しいリポジトリを作る（例：my-town、Public）
  2. このフォルダの中身をそのままアップロード（Add file → Upload files）
  3. Settings → Pages → Branch を main / (root) にして Save
  4. 数分後に https://<ユーザー名>.github.io/my-town/ で開けます
  ※ HTTPS の場所ならどこでも動きます（S3 + CloudFront、Netlify なども可）

■ iPhone で全画面にする
  1. 上のURLを Safari で開く
  2. 共有ボタン → 「ホーム画面に追加」
  3. ホーム画面のアイコンから開くと、Safari のバーなしの全画面で起動します
  4. スマホを横向きにして遊んでください

■ 注意
  ・セーブデータは開いた場所ごとに別々です。Claudeの画面で作った街は引き継がれません
  ・通信が必要です（3D エンジンを cdn.jsdelivr.net から読み込みます）
