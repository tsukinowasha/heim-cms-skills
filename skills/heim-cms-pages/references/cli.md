<!-- heim-cms の app/internal/app/docs/pages/cli.md から scripts/skill-export.py で作ったもの。ここは直さない -->

# CLI リファレンス

`@tsukinowa/heim-cms` は、Pages にデプロイする CLI です。依存するパッケージは無く、Node.js 20 以上で動きます。

```sh
npx --yes @tsukinowa/heim-cms@0.1.2 --help
```

バージョンは `@0.1.2` のように固定して書いてください。知らないうちに新しいバージョンが動かないようにするためです。

## トークン

トークンは環境変数だけで受けます。引数には書けません（プロセスの一覧やログに出ないように）。

```sh
export HEIM_DEPLOY_TOKEN=hcmsd_...
```

デプロイのトークン（`hcmsd_` で始まるもの）は、トークンの画面で、用途「Pages のデプロイ」で発行します（[最初のデプロイ](first-deploy.md)）。トークンはサイトと環境ごとです。本番とステージングの両方に出すなら、2 つ作ります。

2 つのトークンを環境ごとの名前で置いておくと、`--env` を替えるだけで出し分けられます（トークンを入れ替えなくて済みます）。

```sh
export HEIM_DEPLOY_TOKEN_PRODUCTION=hcmsd_...   # 本番のトークン
export HEIM_DEPLOY_TOKEN_STAGING=hcmsd_...      # ステージングのトークン
npx --yes @tsukinowa/heim-cms@0.1.2 deploy dist --site <サイト> --env staging
```

CLI は、`--env` の環境の名前（`HEIM_DEPLOY_TOKEN_PRODUCTION` か `HEIM_DEPLOY_TOKEN_STAGING`）を先に見て、無ければ（空のときも）`HEIM_DEPLOY_TOKEN` を使います。どの名前を使ったかを標準エラーに出します（値は出しません）。環境ごとの名前は 0.1.2 からです。

## 命令

```
heim-cms deploy <フォルダ> --site <サイト> [--env production|staging] [--message <メモ>] [--no-publish]
heim-cms publish <デプロイ> --site <サイト> [--env production|staging]
heim-cms list --site <サイト> [--env production|staging]
heim-cms --help
heim-cms --version
```

### deploy

フォルダを送り、送り終えたら公開します。

```sh
npx --yes @tsukinowa/heim-cms@0.1.2 deploy dist --site <サイト> --env production --message "v1.2.3"
```

- 前のデプロイから変わったファイルだけを送ります
- 送っている途中で失敗したら、届いていないものだけを自動で送り直します（3 回まで）
- いちばん上の `_redirects` と `_headers` は規則として送ります
- 名前が `.` で始まるもの（`.well-known` は除く）、フォルダの外を指すシンボリックリンク、リンク先の無いシンボリックリンクは送りません（`.` で始まるものは黙って飛ばし、シンボリックリンクは注意を出して飛ばします）
- いちばん上に `index.html` が無いと、注意を出します

### publish

確定したデプロイを環境に公開します。前のデプロイに戻すとき、ステージングで確認したデプロイを本番に出すときに使います。ファイルは送り直しません。

```sh
npx --yes @tsukinowa/heim-cms@0.1.2 publish abcdefghijklmnop --site <サイト> --env production
```

`--env` を省くと `production` です。ステージングのトークンで使うときは `--env staging` を付けてください。

### list

トークンの環境（`--env` で選んだトークンの環境）から見えるデプロイを、新しい順に 50 個まで出します。ほかの環境で作ってそちらにだけ公開中のデプロイは出ないので、Pages の画面で見てください（ID、日時、状態、ファイルの数と大きさ、公開中か、メモ）。

```sh
npx --yes @tsukinowa/heim-cms@0.1.2 list --site <サイト> --env production
```

## オプション

| オプション | 意味 |
|---|---|
| `--site` | サイトの ID（`<サイト>`） |
| `--env` | 公開する先。`production` か `staging`。省くと `production`。トークンの環境と同じにします |
| `--message` | デプロイの一覧に出すメモ |
| `--no-publish` | 送って確定するだけで、公開しません（後で `publish` で公開します） |
| `--app` | app の URL。ふつうは不要です。省くと環境変数 `HEIM_APP_URL`、それも無ければ `https://app.heim-cms.jp` |
| `--help`、`-h` | 使い方を出します |
| `--version` | バージョンを出します |

## 環境変数

| 名前 | 意味 |
|---|---|
| `HEIM_DEPLOY_TOKEN_PRODUCTION` | 本番のデプロイのトークン（`--env production` のとき、`HEIM_DEPLOY_TOKEN` より先に使います） |
| `HEIM_DEPLOY_TOKEN_STAGING` | ステージングのデプロイのトークン（`--env staging` のとき、`HEIM_DEPLOY_TOKEN` より先に使います） |
| `HEIM_DEPLOY_TOKEN` | デプロイのトークン（環境ごとの名前が無いときに使います） |
| `HEIM_APP_URL` | app の URL（`--app` と同じ。ふつうは不要です） |

## 出力と終わりの番号

進み具合と注意は標準エラーに出します。終わると、標準出力に結果の JSON を 1 行出します。

```json
{"id":"abcdefghijklmnop","env":"production","state":"ready","published":true,"files":12,"bytes":1234567,"uploaded":3,"uploaded_bytes":45678}
```

| 番号 | 意味 |
|---|---|
| 0 | 済んだ |
| 1 | 失敗した（拒否された、送れなかった） |
| 2 | 使い方の誤り（オプション、トークンの形、フォルダが無い など） |

拒否されたときは、標準エラーに `誤り：` に続けて理由を出します。`_redirects` や `_headers` の誤りは何行目かを出します。

```
誤り：_redirects 3 行目：使えない状態 410
```

CI（端末でないとき）では、進み具合を 30 秒ごとに 1 行出します。

## GitHub Actions

GitHub Actions では、`deploy` が `GITHUB_OUTPUT` に `deploy-id` と `published` を書きます。

使い方の例です。`main` に push したら本番に、同じリポジトリのブランチのプルリクエストはステージングに出します。

1. トークンを 2 つ発行します（本番のデプロイのトークンと、ステージングのデプロイのトークン）
2. リポジトリの Settings → Environments に、2 つの Environment を作ります

   | Environment | 設定 | 秘密 `HEIM_DEPLOY_TOKEN` |
   |---|---|---|
   | `production` | 「Deployment branches」を `main` だけにする | 本番のデプロイのトークン |
   | `staging` | | ステージングのデプロイのトークン |

3. ワークフローのジョブの `environment` を、push なら `production`、プルリクエストなら `staging` にします
4. デプロイの手順で、Environment の秘密 `HEIM_DEPLOY_TOKEN` を、同じ名前の環境変数に入れます
5. サイトを書き出した後に、CLI を動かします

   ```sh
   npx --yes @tsukinowa/heim-cms@0.1.2 deploy dist --site <サイト> --env "$HEIM_ENV" --message "${GITHUB_SHA::7}"
   ```

   `HEIM_ENV` には、ジョブの Environment と同じ `production` か `staging` を入れます

気をつけること：

- CI では、Environment ごとに `HEIM_DEPLOY_TOKEN` を 1 つだけ置いてください（本番とステージングのトークンを同じジョブに渡さない）
- 本番のトークンをリポジトリの秘密にしないでください。プルリクエストでワークフローを書き換えると取り出せます
- フォークと Dependabot のプルリクエストには秘密が渡りません。そのジョブは飛ばしてください
- ブランチ名などの式は `run` に直に埋めず、環境変数で渡してください（シェルに入らないように）
- 同じ環境へのデプロイが重ならないように、`concurrency` を環境ごとにしてください

ワークフローの見本です（`.github/workflows/deploy.yml` に置き、`npm run build` と書き出す先の `dist` を替えてください）。npm の [@tsukinowa/heim-cms](https://www.npmjs.com/package/@tsukinowa/heim-cms) の説明にもあります。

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

期限を付けたトークンは、切れる前に発行し直して、秘密を入れ替えてください。無期限のトークンも、発行した人がメンバーから外れると止まります。CI に置くトークンは、ずっと残る人が発行してください。

## npm を通さずに使う

app に同じ CLI の写しを置いています。取ってから `node` で動かせます。

```sh
curl -fsSLO https://app.heim-cms.jp/static/heim-cms-0.1.2.mjs
node heim-cms-0.1.2.mjs deploy dist --site <サイト>
```

