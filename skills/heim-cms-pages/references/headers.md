<!-- heim-cms の app/internal/app/docs/pages/headers.md から scripts/skill-export.py で作ったもの。ここは直さない -->

# ヘッダー（_headers）

フォルダのいちばん上に `_headers` を置くと、答えに追加するヘッダーの規則として読みます。`_headers` 自体は公開しません。書き方は Netlify の `_headers` の一部と同じです。

```
# 全部のページ
/*
  X-Frame-Options: DENY
  Referrer-Policy: strict-origin-when-cross-origin

# 名前にハッシュの付いたファイルは長く覚えさせる
/assets/*
  Cache-Control: public, max-age=31536000, immutable

/feed.xml
  Content-Type: application/rss+xml
```

## 書き方

- 字下げしない行がパスです。その下の、字下げした行に `名前: 値` を書きます
- `#` で始まる行と空の行は読み飛ばします
- パスの書き方は `_redirects` の `from` と同じです（`:名前` は 1 段、最後の段の `*` は残り全部。[リダイレクト](redirects.md)）

## 当て方

- 要求のパス（ブラウザが開いた URL のパス）で当てます。`/about` を開いて `about.html` を返すときも、当てるのは `/about` です
- 当たった規則は全部、上から順に追加します。同じ名前は、後の規則の値で置き換えます（`/*` と `/assets/*` の両方に `Cache-Control` を書いたら、`/assets/` の下は `/assets/*` の値）
- `Link` と `Vary` だけは置き換えず、`, ` でつないで 1 つにします
- ファイルを返す答え（`404.html` を返すときも）に付けます。リダイレクトの答えには付けません

## 決められないヘッダー

次のヘッダーは書けません。書くとデプロイを拒否します。

`Content-Length`、`Content-Range`、`Content-Encoding`、`Transfer-Encoding`、`ETag`、`Set-Cookie`、`Connection`、`Location`

ほかに、次のものは規則より優先します。

| ヘッダー | 値 |
|---|---|
| `X-Content-Type-Options` | いつも `nosniff` |
| `Cache-Control` | ステージングと、IP の制限をしたサイトでは `private, no-cache`（規則の値は使いません） |
| `X-Robots-Tag` | ステージングと、IP の制限をしたサイトでは `noindex` |

`Content-Type` は拡張子から決めます（[キャッシュと上限](limits.md)）。`_headers` で書き換えることもできます。

## デプロイのときに拒否するもの

誤りがあると、何行目かを出してデプロイを拒否します。

```
_headers 2 行目：先にパスの行が必要
```

| 拒否するもの |
|---|
| パスの行より前の `名前: 値` |
| `/` で始まらないパス、最後の段でない `*` |
| `名前: 値` の形でない行 |
| 上の「決められないヘッダー」 |
| ASCII でない値（日本語、改行） |

上限：パスは 1,000 個まで、1 つのパスのヘッダーは 100 個まで、ファイルは 256 KB まで、パスと 1 つのヘッダー（名前と値）はそれぞれ 2,000 バイトまで。

## 確認する

```sh
curl -I https://<サイト>.heimur.jp/
```
