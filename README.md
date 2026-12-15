# Rちゃん4号

どこかのサーバの誰かに何かの権限を付与する。
要Node.js

## 下準備 1

- Discordアプリケーションを作成
  - https://discord.com/developers/applications
- OAuth2タブを開いて以下を実施
  - Redirectsを設定
    - デプロイ先にあわせる
    - 例： `http://localhost/login/discord/index.html`
    - 例： `http://example.com/login/discord/index.html`
  - CLIENT IDをメモする
- Botタブを開いて以下を実施
  - Build-A-Botで「Add Bot」をクリックしてBot作成
  - TOKENを生成してメモする
  - `SERVER MEMBERS INTENT` をオンにする
- Discord botをサーバに登録
  - OAuth2 -> URL Generatorで以下をチェック
    - bot
    - Manage Roles
  - 生成されたURLでアクセスし、操作対象のサーバに招待する
  - Discordのサーバ設定で、追加されたbotのロールを、なるべく上の方に移動する
    - botより上の位置に存在するロールは、botがいじれないため

## 下準備 2 パッケージインストール

```shell
npm install
```

## 下準備 3 設定ファイル作る

- 環境変数に以下を設定

```
DISCORD_CLIENT_ID=Discord ApplicationのOAuth2のClient ID
DISCORD_SCOPE=guilds.members.read%20guilds%20identify
DISCORD_ALLOW_ROLES=操作を許可するロールのID。複数ある場合はカンマ区切り
DISCORD_GUILD_ID=操作対象のサーバID
DISCORD_TOKEN=Discord botの認証トークン
PORT=待ち受けポート番号
```

## ビルド

- ソースのビルド

```shell
npm run build
```

## 実行

- 起動したらあとはブラウザからアクセスする

```shell
npm run start
```

## 開発

- Node.js 26 系
- TypeScript 7 系
- Lint: [oxlint](https://oxc.rs/docs/guide/usage/linter) (型情報を使うルールは `oxlint-tsgolint` で実行)
- フォーマッタ: [oxfmt](https://oxc.rs/docs/guide/usage/formatter)
- 改行コードは LF に統一 (`.gitattributes` / `.editorconfig`)

```bash
npm ci                # 依存パッケージのインストール
npm run devstart      # .env を読み込んで tsx で実行
npm run build         # TypeScript(tsc)でビルド
npm run lint          # Lint
npm run lint:fix      # Lintの自動修正
npm run format        # フォーマット
npm run format:check  # フォーマットのチェック
```

## リリース

GitHub Actions の `Release` ワークフローで、タグ・GitHub Release の作成と Docker イメージの push を行う。

- 以下のどちらかで実行する
  - semver のタグ (`1.2.3` / `v1.2.3` / `1.2.3-rc.1`) を push する
  - Actions の `Release` を `workflow_dispatch` で実行し、バージョンを入力する (実行したブランチの最新コミットにタグを作成する)
- Docker イメージは `linux/amd64` と `linux/arm64` の両方をビルドし、`ghcr.io/rtainjapan/<リポジトリ名>` に以下のタグで push する
  - 正式版: `1.2.3`, `1.2`, `1` (0.x を除く), `latest`
  - プレリリース: `1.2.3-rc.1` のみ (`latest` は更新しない)
- 同じバージョンの Release が既に存在する場合はエラーになる

## Docker で起動

`compose.yaml` の環境変数を設定して起動する。

```bash
docker compose up -d
```
