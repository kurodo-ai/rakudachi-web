# ラクダチ 公開ページ

## App Store Connect の掲載情報

- タイトル：ラクダチ - 友達とスマホ断ち・SNS制限
- サブタイトル：共有オアシスでスクリーンタイムを分け合う

## 公開手順

独自ドメインのルートに web/ の中身を配置。ビルド不要、HTTPS 必須。
公開前に index.html の appStoreURL に確定した App Store URL を設定する。
アプリ名を変更する場合は各 HTML と LegalSheet.swift の表記を合わせる。

- Cloudflare Pages は出力先を web に設定。_headers と _redirects を同梱する。
- Vercel は Root Directory を web に設定。vercel.json を使用する。
- GitHub Pages は .nojekyll を含めて公開。単体では /?code=ABC を使う。
  パス形式と AASA には前段のプロキシで _redirects と _headers 相当の設定が必要。

Apple Developer で Associated Domains を有効にし、署名プロファイルを更新する。
project.yml の targets.Oasis.entitlements.properties に com.apple.developer.associated-domains: ["applinks:確定ドメイン"] を追加し make project。
アプリが送る招待リンクは App/Core/InviteLinkParser.swift の page と link(code:) で決まる。独自ドメインへ移すときはここを https://確定ドメイン/j/コード に変える。
/.well-known/apple-app-site-association がリダイレクトなしで 200・application/json を返すことと、実機での参加を確認する。
App Store Connect に https://確定ドメイン/privacy.html と https://確定ドメイン/terms.html を登録する。
