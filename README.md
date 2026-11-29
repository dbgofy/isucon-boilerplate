# isucon-boilerplate

## 使い方

### 共通タスク

競技前の準備から競技終了後までの共通タスクを [tasks/README.md](tasks/README.md) にまとめています。
テンプレートから作成したリポジトリでは、On Created workflow がタスクを Issue 化し、親 Issue・依存関係を登録します。
自動作成が完了すると、タスク雛形と初期化処理を削除します。

### 競技中の変更

初回ベンチと採点仕様から、得点に効く処理と待ち時間を調べます。すぐ試せる変更を計測しながら、より大きな改善案も並行して進めます。
試せる状態になったら PR にし、競技環境のベンチマークと対象処理の実測で採否を判断します。 [競技中の作業ルール](AGENTS.md)

### 初期設定

#### ローカルPCでの作業

**新しいリポジトリを作成する**

- [ ] https://github.com/dbgofy/isucon-boilerplate/generate から新しいリポジトリを作成します。

**メンバーを追加する**

- [ ] https://github.com/$GITHUB_REPOSITORY/settings/access からチームメンバーを招待します。
  - 組織でデフォルト権限を設定している公開メンバーは招待不要です。
  - [Update SSH Keys](https://github.com/$GITHUB_REPOSITORY/actions/workflows/update-sshkeys.yml) を実行します。

#### 各競技サーバーでの作業

以下のコマンドを `root` ユーザーで実行します。

**SSHデプロイキーを生成・登録する**

```bash
ssh-keygen -t rsa
cat ~/.ssh/id_rsa.pub
```

出力結果をコピーし、[デプロイキー](https://github.com/$GITHUB_REPOSITORY/settings/keys/new)として登録します。

**インストールする**

```bash
cd /
git init
git remote add origin git@github.com:$GITHUB_REPOSITORY.git
git fetch origin master
git reset --hard FETCH_HEAD
make
```

デプロイキーを追加し、`git push -u origin master` を実行します。

### 監視サーバーを起動する

```bash
make monitoring
```

ブラウザーからポート3999にアクセスします。

### 設定ファイルを編集する

```bash
vim /etc/nginx/nginx.conf
```

### ソースファイルをGitの管理対象に追加する

```bash
cd /home/isucon
git add -f *.go
```
