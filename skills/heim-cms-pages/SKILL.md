---
name: heim-cms-pages
description: Heim CMS の Pages に、静的に書き出したサイト（HTML、CSS、画像など）をデプロイする。CLI @tsukinowa/heim-cms での deploy・publish・list、ステージングでの確認と本番への公開、前のデプロイへの戻し、_redirects と _headers の書き方、GitHub Actions での自動デプロイ、独自ドメイン、上限とキャッシュを扱う。「Heim CMS にデプロイして」「Pages に出して」「heimur.jp のサイトを更新して」などの依頼で使う。
license: MIT
---

# Heim CMS Pages

Heim CMS の Pages は、静的なサイトのフォルダを送って公開する機能です。このスキルは、利用者のプロジェクトのフォルダを CLI `@tsukinowa/heim-cms` でデプロイするのを手伝います。

原則として日本語で答えます。利用者が別の言語を使ったら、それに合わせます。

## 守ること

- **トークンを扱わない。** デプロイのトークン（`hcmsd_` で始まる）をチャットで尋ねない、表示しない、ファイルに書かない、コマンドの引数に書かない。CLI は環境変数 `HEIM_DEPLOY_TOKEN` だけで受けます。設定されているかは、値を出さずに確かめます。

  ```sh
  test -n "$HEIM_DEPLOY_TOKEN" && echo "HEIM_DEPLOY_TOKEN は設定済み" || echo "HEIM_DEPLOY_TOKEN が無い"
  ```

  無ければ、利用者に次を案内して止まります：app（https://app.heim-cms.jp）の「自分のトークン」で、用途「Pages のデプロイ」、サイトと環境（本番かステージング）を選んで発行し、エージェントを動かす環境に `HEIM_DEPLOY_TOKEN` として設定する（エージェントを起こす前に `export` する、direnv、パスワードマネージャーの `op run` など）。トークンはサイトと環境ごとです
- **本番に公開する前に利用者に確かめる。** 本番（`--env production`、省いたときも本番）に公開するのは、利用者がそう頼んだときか、確かめて「はい」をもらったときだけです。迷ったらステージングに出すか、`--no-publish` で送るだけにします
- **CLI の版を固定する。** 必ず `npx --yes @tsukinowa/heim-cms@0.1.1` の形で動かします（版の無い `@tsukinowa/heim-cms` や `@latest` にしない）
- サイトの ID は英小文字と数字だけです。分からなければ利用者に聞きます（app のサイトの名前、または `https://<サイト>.heimur.jp/` の `<サイト>`）

## デプロイの手順

1. **書き出すフォルダを決める。** プロジェクトを見て、静的に書き出す命令と書き出し先を確かめます（`package.json` の `build`、フレームワークの設定。よくある書き出し先は `dist`、`out`、`build`、`public`、`_site`）。書き出してから、フォルダのいちばん上に `index.html` があることを確かめます。無いとトップページが 404 になります。サーバーで動く機能（API ルート、SSR）は Pages では動かないので、静的に書き出す設定にします
2. **トークンを確かめる**（上の「守ること」）。トークンは本番かステージングのどちらか一方にしか使えず、値からはどちらか分かりません。どちらの環境のトークンかは利用者に聞き、`--env` をそれに合わせます。ステージングに出した後に本番に出すには、利用者が `HEIM_DEPLOY_TOKEN` を本番のトークンに替える必要があります（エージェントは替えません。替えてもらってから続けます）。`--env` とトークンの環境が合わないと断られるので、そのときはほかの環境で試し直さずに止まり、利用者に聞きます
3. **ステージングで確かめる**（ステージングのトークンがあるとき）

   ```sh
   npx --yes @tsukinowa/heim-cms@0.1.1 deploy dist --site <サイト> --env staging --message "<何を変えたか>"
   ```

   `https://<サイト>-stg.heimur.jp/` で見てもらいます。ステージングにはいつも Basic 認証がかかっています。見るための名前とパスワードの出し方を、下の「ステージングを見る」のとおりに案内します
4. **本番に出す**（利用者に確かめてから）。ステージングで見たデプロイをそのまま出すなら、本番のトークンで `publish` します（ファイルは送り直しません）

   ```sh
   npx --yes @tsukinowa/heim-cms@0.1.1 publish <デプロイの ID> --site <サイト> --env production
   ```

   直に本番に出すなら `deploy dist --site <サイト> --env production` です
5. **結果を見る。** 終わると標準出力の最後の行に JSON が 1 行出ます（`id`、`published`、`files`、`uploaded` など）。終わりの番号は 0 が済んだ、1 が失敗、2 が使い方の誤りです。失敗したら標準エラーの `誤り：` の行を読みます（`_redirects` と `_headers` は何行目かが出ます）。公開してから見えるまで 1 分ほどかかるので、少し待ってから確かめます

   ```sh
   curl -sI https://<サイト>.heimur.jp/ | head -1
   ```

   独自ドメインを付けたサイトは、既定の名前（`<サイト>.heimur.jp`）から独自ドメインへ 301 で転送されます

## ステージングを見る

ステージング（`https://<サイト>-stg.heimur.jp/`）は Basic 認証で守られていて、外せません。開くと名前とパスワードを聞かれ、無いと 401（「認証が必要です。」）になります。401 はデプロイの失敗ではありません。

見る人は、自分の名前とパスワードを app で発行します（人ごと。デプロイのトークンとは別のもの）。利用者に次を案内します。

1. app（https://app.heim-cms.jp）の左の目次の「自分のトークン」を開き、「発行する」を押す
2. サイト：このサイト、環境：ステージング、用途：**ステージングの Basic 認証**、期限：7 日〜1 年か日付を選んで発行する
3. 出た「ユーザー名」と「パスワード」を控える（画面を閉じると、もう見られない）
4. ブラウザで `https://<サイト>-stg.heimur.jp/` を開き、聞かれたら入れる

発行できるのは契約の閲覧者より上の人です。ほかの人に確認してもらうときは、その人を契約に閲覧者として招待し、自分の分を発行してもらいます（references/access.md）。

エージェントは Basic 認証の名前とパスワードも尋ねず、表示しません。デプロイが公開されたかは、`deploy` の結果の JSON の `"published":true` と `list` で確かめられるので、ページを開かなくても分かります。ページの中身をエージェントに確かめさせたいと利用者が言ったときだけ、エージェントを動かす環境に `HEIM_STG_USER` と `HEIM_STG_PASSWORD` を設定してもらい、値を出さずに使います。

```sh
curl -sI -u "$HEIM_STG_USER:$HEIM_STG_PASSWORD" https://<サイト>-stg.heimur.jp/ | head -1
```

1 分に 30 回より多く間違えると、1 分ほど 429 になります。

## 前のデプロイに戻す

`list` で戻したいデプロイの ID を探し、`publish` します。ファイルは送り直しません。古いデプロイは掃除されて公開できなくなることがあります（references/deploys.md）。

```sh
npx --yes @tsukinowa/heim-cms@0.1.1 list --site <サイト>
npx --yes @tsukinowa/heim-cms@0.1.1 publish <デプロイの ID> --site <サイト> --env production
```

## 送らないものと規則のファイル

- 名前が `.` で始まるもの（`.git`、`.env`、`.DS_Store` など。`.well-known` は送る）、フォルダの外を指すシンボリックリンクは送りません
- フォルダのいちばん上の `_redirects`（転送と書き換え）と `_headers`（応答のヘッダー）は、規則として送ります。書き方は references/redirects.md と references/headers.md
- 1 ファイル 256 MB まで、20,000 個までなどの上限は references/limits.md

## 資料

必要なものだけ読みます。

| ファイル | 中身 |
|---|---|
| references/first-deploy.md | 最初のデプロイ（ブラウザと CLI、トークンの発行） |
| references/deploys.md | 本番とステージング、公開せずにデプロイ、戻す、一覧、古いデプロイ |
| references/cli.md | CLI のすべての命令、オプション、出力、GitHub Actions の見本 |
| references/redirects.md | `_redirects` の書き方 |
| references/headers.md | `_headers` の書き方 |
| references/access.md | ステージングの Basic 認証、IP の制限 |
| references/domains.md | 独自ドメイン（DNS のレコード、状態） |
| references/limits.md | 上限、Content-Type、キャッシュ |

GitHub Actions で自動でデプロイしたいと言われたら、references/cli.md の「GitHub Actions」の見本をもとに、`main` への push は本番、プルリクエストはステージングに出すワークフローを作ります。本番のトークンはリポジトリの秘密ではなく、`main` だけに許した Environment の秘密に置くよう案内します。
