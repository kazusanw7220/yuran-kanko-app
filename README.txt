遊覧観光株式会社 見積もりアプリ（PWAパッケージ）

【含まれるもの】
- index.html：アプリ本体
- manifest.webmanifest：ホーム画面追加用設定
- service-worker.js：アプリ画面のキャッシュ
- icon-192.png / icon-512.png：アプリアイコン

【公開方法の例：GitHub Pages】
1. GitHubにログインし、新しいRepositoryを作成（Public）。
2. このZIPを解凍し、中の5ファイルをRepositoryの最上位へアップロード。
3. Repositoryの Settings → Pages → Deploy from a branch → main / (root) を選択して保存。
4. 表示された https://ユーザー名.github.io/リポジトリ名/ をiPhoneのSafariで開く。
5. Safariの共有ボタン →「ホーム画面に追加」。

【プライバシー】
見積もり履歴はブラウザのlocalStorageに保存する設計です。写真はブラウザ内でOCR処理し、写真ファイルをこの静的サイトへアップロードする処理はありません。
ただし、初回のOCRライブラリ・日本語学習データは外部CDNから取得します。インターネット通信自体を一切行わない構成ではありません。
SafariのWebサイトデータ削除や端末変更で履歴が消える可能性があります。重要な見積もりはCSV等でバックアップしてください。

【注意】
これは試作版です。正式運賃の端数処理・最低運賃・時間距離の適用条件・夜間割増・交替運転者の扱い等は、届出運賃の条件を確認してから確定実装してください。
