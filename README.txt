=== iPhone 全画面＆オフライン対応 テトリス PWA ===

【含まれているファイル】
- index.html          : エフェクト強化版（HYPER FX EDITION）
- classic.html        : 通常版（/classic.html で開けます）
- manifest.json       : アプリ設定（全画面・横向き指定）
- sw.js               : オフライン保存用 Service Worker
- apple-touch-icon.png: iPhone ホーム画面アイコン (180x180)
- icon-192.png        : アプリアイコン (192x192)
- icon-512.png        : アプリアイコン (512x512)

【一番かんたんな導入手順（Netlify Drop / 無料）】
1. このZIPを展開してフォルダにします。
2. https://app.netlify.com/drop を開き、展開したフォルダをドラッグ＆ドロップします。
3. 発行された https://〜 のURLを iPhone の Safari で開きます。
4. 画面下の共有ボタン →「ホーム画面に追加」をタップします。
5. ホーム画面のアイコンから起動すると、アドレスバー無しの全画面で動き、オフライン（機内モード）でも遊べます！

【GitHub Pages で公開する場合】
1. GitHub でリポジトリを作成し、展開した中身をそのままルート直下にアップロードします。
2. Settings → Pages → Source を main ブランチ / (root) にして保存します。
3. 発行された URL を Safari で開いて「ホーム画面に追加」します。
