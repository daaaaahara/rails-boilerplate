# Rails Boilerplate

## セットアップと使い分け

このプロジェクトでは、Docker Composeファイルを2種類用意しています。

### 1. 新規Railsアプリ生成用 (`docker-compose.init.yml`)

Railsアプリを最初から作り直したい場合や、初期化したい場合に使用します。

```sh
# 新規APIアプリ生成（既存ファイルは上書きされます）
docker-compose -f docker-compose.init.yml up --build
```

### 2. 開発用 (`docker-compose.yml`)

普段の開発はこちらを使います。

```sh
# 開発サーバ起動
docker-compose up --build
```

- http://localhost:3000 でAPIサーバが起動します。
- GemやSQLiteのデータはボリュームで永続化されます。

---

#### .envファイルについて

`RAILS_MASTER_KEY` などの環境変数は `.env` ファイルに記載してください。

```
RAILS_MASTER_KEY=xxxxxx
```

---

何か困ったことがあれば、`docker-compose logs` などでログを確認してください。
