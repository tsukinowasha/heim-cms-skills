<!-- heim-cms の app/internal/app/docs/pages/cli.md から scripts/skill-export.py で作ったもの。ここは直さない -->

# CLIリファレンス

`@tsukinowa/heim-cms`は、PagesにデプロイするためのCLIです。依存パッケージはなく、Node.js 20以上で動作します。

```sh
npx --yes @tsukinowa/heim-cms@0.1.2 --help
```

バージョンは`@0.1.2`のように固定して書いてください。意図せず新しいバージョンが実行されるのを防ぐためです。

## トークン

トークンは環境変数でのみ受け取ります。引数には書けません（プロセスの一覧やログに表示されないようにするため）。

```sh
export HEIM_DEPLOY_TOKEN=hcmsd_...
```

デプロイ用のトークン（`hcmsd_`で始まるもの）は、トークンの画面で用途「Pagesのデプロイ」を選んで発行します（[最初のデプロイ](first-deploy.md)）。トークンはサイトと環境ごとです。本番とステージングの両方にデプロイするなら、2つ発行します。

2つのトークンを環境ごとの名前で設定しておくと、`--env`を変えるだけでデプロイ先を切り替えられます（トークンを入れ替える必要はありません）。

```sh
export HEIM_DEPLOY_TOKEN_PRODUCTION=hcmsd_...   # 本番のトークン
export HEIM_DEPLOY_TOKEN_STAGING=hcmsd_...      # ステージングのトークン
npx --yes @tsukinowa/heim-cms@0.1.2 deploy dist --site <サイト> --env staging
```

CLIは、`--env`の環境に対応する名前（`HEIM_DEPLOY_TOKEN_PRODUCTION`か`HEIM_DEPLOY_TOKEN_STAGING`）を先に参照し、なければ（空のときも）`HEIM_DEPLOY_TOKEN`を使います。どの名前を使ったかを標準エラーに出力します（値は出力しません）。環境ごとの名前は0.1.2から使えます。

## コマンド

```
heim-cms deploy <フォルダ> --site <サイト> [--env production|staging] [--message <メモ>] [--no-publish]
heim-cms publish <デプロイ> --site <サイト> [--env production|staging]
heim-cms list --site <サイト> [--env production|staging]
heim-cms --help
heim-cms --version
```

### deploy

フォルダをアップロードし、完了したら公開します。

```sh
npx --yes @tsukinowa/heim-cms@0.1.2 deploy dist --site <サイト> --env production --message "v1.2.3"
```

- 前のデプロイから変更されたファイルだけを送ります
- 送信中に失敗した場合は、届いていないものだけを自動で再送します（3回まで）
- いちばん上の`_redirects`と`_headers`は、規則として送ります
- 名前が`.`で始まるもの（`.well-known`を除く）、フォルダの外を指すシンボリックリンク、リンク先のないシンボリックリンクは送りません（`.`で始まるものは何も表示せずにスキップし、シンボリックリンクは警告を出してスキップします）
- いちばん上に`index.html`がないと、警告を出します

### publish

確定したデプロイを環境に公開します。前のデプロイに戻すときや、ステージングで確認したデプロイを本番に公開するときに使います。ファイルは再送しません。

```sh
npx --yes @tsukinowa/heim-cms@0.1.2 publish abcdefghijklmnop --site <サイト> --env production
```

`--env`を省略すると`production`になります。ステージングのトークンで使うときは`--env staging`を付けてください。

### list

トークンの環境（`--env`で選んだトークンの環境）から見えるデプロイを、新しい順に50個まで表示します。ほかの環境で作成し、その環境にだけ公開中のデプロイは表示されないため、Pagesの画面で確認してください（ID、日時、状態、ファイルの数とサイズ、公開中かどうか、メモ）。

```sh
npx --yes @tsukinowa/heim-cms@0.1.2 list --site <サイト> --env production
```

## オプション

| オプション | 意味 |
|---|---|
| `--site` | サイトのID（`<サイト>`） |
| `--env` | 公開先。`production`か`staging`。省略すると`production`。トークンの環境と同じにします |
| `--message` | デプロイの一覧に表示するメモ |
| `--no-publish` | アップロードして確定するだけで、公開しません（後で`publish`で公開します） |
| `--app` | appのURL。通常は不要です。省略すると環境変数`HEIM_APP_URL`、それもなければ`https://app.heim-cms.jp` |
| `--help`、`-h` | 使い方を表示します |
| `--version` | バージョンを表示します |

## 環境変数

| 名前 | 意味 |
|---|---|
| `HEIM_DEPLOY_TOKEN_PRODUCTION` | 本番のデプロイ用のトークン（`--env production`のとき、`HEIM_DEPLOY_TOKEN`より優先します） |
| `HEIM_DEPLOY_TOKEN_STAGING` | ステージングのデプロイ用のトークン（`--env staging`のとき、`HEIM_DEPLOY_TOKEN`より優先します） |
| `HEIM_DEPLOY_TOKEN` | デプロイ用のトークン（環境ごとの名前がないときに使います） |
| `HEIM_APP_URL` | appのURL（`--app`と同じ。通常は不要です） |

## 出力と終了コード

進み具合と警告は標準エラーに出力します。終了すると、標準出力に結果のJSONを1行出力します。

```json
{"id":"abcdefghijklmnop","env":"production","state":"ready","published":true,"files":12,"bytes":1234567,"uploaded":3,"uploaded_bytes":45678}
```

| コード | 意味 |
|---|---|
| 0 | 成功 |
| 1 | 失敗（拒否された、送信できなかった） |
| 2 | 使い方のエラー（オプション、トークンの形式、フォルダがない など） |

拒否されたときは、標準エラーに`誤り：`に続けて理由を出力します。`_redirects`や`_headers`のエラーは、何行目かも出力します。

```
誤り：_redirects 3行目：使えないステータスです：410
```

CI（端末でないとき）では、進み具合を30秒ごとに1行出力します。

## GitHub Actions

GitHub Actionsでは、`deploy`が`GITHUB_OUTPUT`に`deploy-id`と`published`を書き込みます。

以下は、`main`にpushしたら本番に、同じリポジトリのブランチからのプルリクエストはステージングにデプロイする例です。

1. トークンを2つ発行します（本番のデプロイ用のトークンと、ステージングのデプロイ用のトークン）
2. リポジトリのSettings → Environmentsで、2つのEnvironmentを作成します

   | Environment | 設定 | シークレット`HEIM_DEPLOY_TOKEN` |
   |---|---|---|
   | `production` | 「Deployment branches」を`main`だけにする | 本番のデプロイ用のトークン |
   | `staging` | | ステージングのデプロイ用のトークン |

3. ワークフローのジョブの`environment`を、pushなら`production`、プルリクエストなら`staging`にします
4. デプロイのステップで、Environmentのシークレット`HEIM_DEPLOY_TOKEN`を、同じ名前の環境変数に設定します
5. サイトを書き出した後に、CLIを実行します

   ```sh
   npx --yes @tsukinowa/heim-cms@0.1.2 deploy dist --site <サイト> --env "$HEIM_ENV" --message "${GITHUB_SHA::7}"
   ```

   `HEIM_ENV`には、ジョブのEnvironmentと同じ`production`か`staging`を設定します

注意点：

- CIでは、Environmentごとに`HEIM_DEPLOY_TOKEN`を1つだけ設定してください（本番とステージングのトークンを同じジョブに渡さない）
- 本番のトークンをリポジトリのシークレットにしないでください。プルリクエストでワークフローを書き換えると取り出せます
- フォークとDependabotのプルリクエストにはシークレットが渡りません。そのジョブはスキップしてください
- ブランチ名などの式は`run`に直接埋め込まず、環境変数で渡してください（シェルに解釈されないようにするため）
- 同じ環境へのデプロイが重ならないように、`concurrency`を環境ごとに設定してください

ワークフローの見本です（`.github/workflows/deploy.yml`に置き、`npm run build`と書き出し先の`dist`を書き換えてください）。npmの[@tsukinowa/heim-cms](https://www.npmjs.com/package/@tsukinowa/heim-cms)の説明にもあります。

```yaml
name: deploy
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    # フォークと Dependabot のプルリクエストには秘密が渡らないので飛ばす
    if: >
      github.event_name == 'push' ||
      (github.event.pull_request.head.repo.full_name == github.repository && github.actor != 'dependabot[bot]')
    environment: ${{ github.event_name == 'push' && 'production' || 'staging' }}
    concurrency:
      group: heim-pages-${{ github.event_name == 'push' && 'production' || 'staging' }}
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      # サイトを作る（静的なサイトを書き出す命令に替える。書き出す先は dist とする）
      - run: npm ci && npm run build
      - name: Heim CMS にデプロイ
        id: heim
        env:
          HEIM_DEPLOY_TOKEN: ${{ secrets.HEIM_DEPLOY_TOKEN }}
          HEIM_ENV: ${{ github.event_name == 'push' && 'production' || 'staging' }}
          # 式を run に直に埋めず、環境変数で渡す（ブランチ名などがシェルに入らないように）
          WHERE: ${{ github.event_name == 'push' && github.ref_name || format('PR #{0}', github.event.number) }}
          COMMIT: ${{ github.event.pull_request.head.sha || github.sha }}
        run: npx --yes @tsukinowa/heim-cms@0.1.2 deploy dist --site <サイト> --env "$HEIM_ENV" --message "${COMMIT::7} $WHERE"
      - env:
          DEPLOY_ID: ${{ steps.heim.outputs.deploy-id }}
        run: echo "デプロイ $DEPLOY_ID"
```

期限を設定したトークンは、期限が切れる前に発行し直して、シークレットを入れ替えてください。無期限のトークンも、発行した人がメンバーでなくなると使えなくなります。CIで使うトークンは、長く在籍する人が発行してください。

## npmを使わずに実行する

appに同じCLIのコピーを置いています。ダウンロードして`node`で実行できます。

```sh
curl -fsSLO https://app.heim-cms.jp/static/heim-cms-0.1.2.mjs
node heim-cms-0.1.2.mjs deploy dist --site <サイト>
```
