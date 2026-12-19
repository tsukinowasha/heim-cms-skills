# Heim CMS Agent Skills

[Heim CMS](https://heim.tsukinowa.jp/cms/) 公式の [Agent Skills](https://agentskills.io) です。Claude Code、Cursor、Codex など、Agent Skills に対応した AI エージェントで使えます。

## スキル

| スキル | 説明 |
|---|---|
| [`heim-cms-pages`](skills/heim-cms-pages/) | Pages に静的なサイトをデプロイする。CLI `@tsukinowa/heim-cms` での deploy・publish・list、ステージングでの確認、前のデプロイへの戻し、`_redirects` と `_headers`、GitHub Actions |

## インストール

### npx skills

```sh
npx skills add tsukinowasha/heim-cms-skills --skill heim-cms-pages --agent claude-code
npx skills add tsukinowasha/heim-cms-skills --skill heim-cms-pages --agent cursor
npx skills add tsukinowasha/heim-cms-skills --skill heim-cms-pages --agent codex
```

### gh skill（GitHub CLI）

```sh
gh skill install tsukinowasha/heim-cms-skills heim-cms-pages --agent claude-code
```

### Claude Code のプラグイン

```
/plugin marketplace add tsukinowasha/heim-cms-skills
/plugin install heim-cms@heim-cms
```

## トークン

デプロイには、app の「自分のトークン」で発行するデプロイのトークン（`hcmsd_` で始まる）が要ります。トークンは本番とステージングで別々です。エージェントを動かす環境の環境変数に、本番は `HEIM_DEPLOY_TOKEN_PRODUCTION`、ステージングは `HEIM_DEPLOY_TOKEN_STAGING` として設定してください（CLI 0.1.2 から。`HEIM_DEPLOY_TOKEN` 1 つでも動きます）。スキルはトークンをチャットで尋ねたり表示したりしません。

```sh
export HEIM_DEPLOY_TOKEN_STAGING=hcmsd_...      # エージェントを起こす前に
export HEIM_DEPLOY_TOKEN_PRODUCTION=hcmsd_...   # 本番にも出すなら
```

本番への公開は、エージェントが確かめてから行います。

## 資料について

`skills/*/references/` は Heim CMS のドキュメントから作ったものです。誤りを見つけたら Issue でお知らせください（このリポジトリへのプルリクエストでは直せません）。

## ライセンス

MIT
