# ⚡ NeuralChat — AIチャットアプリ

Claude AIと会話できるチャットWebアプリです。

## 機能

- 👤 ユーザー登録・ログイン（JWT認証）
- 💬 Claude AIとのリアルタイムチャット（ストリーミング）
- 📚 会話履歴の保存（SQLite）
- 🗂️ ユーザーごとに別の会話管理
- 🌙 ダーク・フューチャリスティックなデザイン

## セットアップ

### 1. 依存パッケージのインストール

```bash
npm install
```

### 2. 環境変数の設定

`.env` ファイルを作成するか、環境変数を設定：

```
ANTHROPIC_API_KEY=your_api_key_here
JWT_SECRET=your_random_secret_here
PORT=3000
```

**Anthropic APIキーの取得方法：**
1. https://console.anthropic.com にアクセス
2. アカウント登録・ログイン
3. 「API Keys」→「Create Key」

### 3. サーバー起動

```bash
npm start
```

http://localhost:3000 を開いてください。

## Railwayへのデプロイ

1. GitHubにリポジトリを作成してコードをプッシュ
2. Railway で「Deploy from GitHub」
3. 環境変数を設定：
   - `ANTHROPIC_API_KEY` = AnthropicのAPIキー
   - `JWT_SECRET` = ランダムな文字列（例：`openssl rand -hex 32`）

## ディレクトリ構成

```
chatapp/
├── server.js        # Express サーバー・API
├── package.json
├── chat.db          # SQLite DB（自動生成）
└── public/
    └── index.html   # フロントエンド
```
