# Subrin

React Native + Expo + TypeScript で構築したサブスク管理アプリです。

## Environment Variables

`.env` を作成してください。Expo クライアントで使う値は `EXPO_PUBLIC_` プレフィックス付きで定義します。

```env
EXPO_PUBLIC_APP_NAME=
EXPO_PUBLIC_EXCHANGE_RATE_API_URL=
EXPO_PUBLIC_EXCHANGE_RATE_FALLBACK_API_URL=
EXPO_PUBLIC_SUBRIN_NOTIFICATION_API_URL=
EMAIL_PROVIDER=
RESEND_API_KEY=
EMAIL_FROM=
SUBRIN_CRON_SECRET=
```

用途:

- `EXPO_PUBLIC_APP_NAME`: アプリ内表示名
- `EXPO_PUBLIC_EXCHANGE_RATE_API_URL`: 為替レート取得 API
- `EXPO_PUBLIC_EXCHANGE_RATE_FALLBACK_API_URL`: 為替レートのフォールバック API
- `EXPO_PUBLIC_SUBRIN_NOTIFICATION_API_URL`: 通知同期 API のベース URL
- `EMAIL_PROVIDER`: バックエンドのメール送信プロバイダ
- `RESEND_API_KEY`: Resend のサーバー側 API キー
- `EMAIL_FROM`: 通知メール送信元
- `SUBRIN_CRON_SECRET`: バックエンドの定期実行保護用シークレット

注意:

- `EXPO_PUBLIC_` 付きの値はアプリに公開されます。秘密情報は入れないでください。
- `RESEND_API_KEY` や `SUBRIN_CRON_SECRET` はモバイルアプリでは使わず、バックエンド側でのみ利用してください。
- 実運用では `.env.example` をコピーして `.env` を作成してください。

## Setup

```bash
npm install
npx expo start
```

キャッシュを消して起動する場合:

```bash
npx expo start -c
```

## GitHub 公開前チェック

- `.env` が Git 管理対象外になっていること
- `.env.example` だけが公開されること
- API キーやトークンがコード内に直書きされていないこと
- `node_modules`, `.expo`, `dist`, `web-build` が追跡されていないこと
- SQLite のローカル DB ファイルが追跡されていないこと

# Subrin Privacy Policy

Last Updated: June 24, 2026

Privacy Policy

Thank you for using Subrin.

Subrin respects your privacy and is committed to protecting user information.

Information Collection

Subrin does not collect, store, transmit, or share personal information.

Subscription Data

Subscription information entered by users is stored locally on the user’s device.

This data is not transmitted to the developer or any third party.

Analytics and Advertising

Subrin does not use:

* Analytics services
* Advertising networks
* Tracking technologies
* Third-party marketing tools

Third-Party Services

Subrin does not share user data with third parties.

Data Security

Because user data is stored locally on the device, users are responsible for maintaining the security of their own devices.

Children’s Privacy

Subrin does not knowingly collect personal information from children.

Changes to This Privacy Policy

This Privacy Policy may be updated from time to time. Any changes will be reflected on this page.

Contact

If you have any questions regarding this Privacy Policy, please contact:

x: https://x.com/wjvtrteysucbrkh?s=11

Japanese Version

プライバシーポリシー

Subrinをご利用いただきありがとうございます。

Subrinは、ユーザーのプライバシーを尊重し、個人情報の保護に努めています。

情報の収集について

Subrinは、ユーザーの個人情報を収集、保存、送信、共有しません。

サブスクリプション情報について

ユーザーが入力したサブスクリプション情報は、ユーザー端末内にのみ保存されます。

これらの情報が開発者や第三者へ送信されることはありません。

解析ツール・広告について

Subrinは以下を利用していません。

* アクセス解析サービス
* 広告ネットワーク
* トラッキング技術
* マーケティング目的の第三者サービス

第三者提供について

ユーザーデータを第三者へ提供することはありません。

セキュリティについて

データはユーザー端末内に保存されるため、端末の管理および保護はユーザー自身の責任となります。

子どものプライバシー

Subrinは、意図的に子どもの個人情報を収集しません。

ポリシーの変更

本ポリシーは必要に応じて改定される場合があります。変更後の内容は本ページに掲載します。

問い合わせ

x: https://x.com/wjvtrteysucbrkh?s=11# SuBrin
