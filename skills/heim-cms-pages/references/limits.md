<!-- heim-cms の app/internal/app/docs/pages/limits.md から scripts/skill-export.py で作ったもの。ここは直さない -->

# キャッシュと上限

## 上限

| もの | 上限 |
|---|---|
| 1 ファイルの大きさ | 256 MB（256 MiB） |
| 1 つのデプロイのファイルの数 | 20,000 個 |
| ファイルのパスの長さ | 1,024 バイト |
| `_redirects`、`_headers` | それぞれ 256 KB、1,000 個の規則まで（[リダイレクト](redirects.md)、[ヘッダー](headers.md)） |
| 送り終えていないデプロイ | 2 時間で期限切れ。1 つのサイトで同時に 20 個まで（超えると古いものから期限切れにします） |
| 公開できる古いデプロイ | 作った環境ごとに新しい 10 個と、公開中のもの（[本番とステージング](deploys.md)） |

上限を超えるものは、デプロイを始めるときに拒否します。

同じ接続元（IP）から 1 分に 30,000 回を超えると、Cloudflare が 1 分の間 `429` を返します（1 つの接続元から押されて、請求が膨らむのを防ぐため）。数は Cloudflare の拠点ごとです。ステージングの Basic 認証を 1 分に 30 回より多く間違えた接続元も、1 分ほど `429` にします。

Pages の容量とリクエストの数は、プランの込みの分を超えても停止しません（カードを登録していない無料体験の間だけは、込みの分を超えたサイトの公開を停止します）。超えた分は請求に追加します（[料金と請求](https://app.heim-cms.jp/docs/start/billing)）。今月の分は、サイトの「概要」の「利用量」で見られます。

## URL とファイル

要求のパスから、次の順でファイルを探します。

| 開いたパス | 返すファイル |
|---|---|
| `/about` | `about`、無ければ `about.html`、無ければ `about/index.html` |
| `/about/` | `about/index.html` |
| `/` | `index.html` |

`/about` を開いて `about/index.html` を返すとき、`/about/` へのリダイレクトはしません。ページの中の相対パスのリンクは、`/about` からの位置で解かれるので気をつけてください。

ファイルが無ければ [`_redirects`](redirects.md) の規則を見て、それでも無ければいちばん上の `404.html` を状態 404 で返します。

受けるのは `GET` と `HEAD` だけです。ほかのメソッドは 405 です。

## Content-Type

拡張子から決めます。送ったときの種類は使いません。

| 拡張子 | Content-Type |
|---|---|
| `.html`、`.htm` | `text/html; charset=utf-8` |
| `.css` | `text/css; charset=utf-8` |
| `.js`、`.mjs` | `text/javascript; charset=utf-8` |
| `.json`、`.map` | `application/json` |
| `.webmanifest` | `application/manifest+json` |
| `.txt` | `text/plain; charset=utf-8` |
| `.md` | `text/markdown; charset=utf-8` |
| `.csv` | `text/csv; charset=utf-8` |
| `.xml` | `application/xml` |
| `.rss` | `application/rss+xml` |
| `.svg` | `image/svg+xml` |
| `.png`、`.jpg`、`.jpeg`、`.gif`、`.webp`、`.avif`、`.ico` | `image/png` など |
| `.woff`、`.woff2`、`.ttf`、`.otf` | `font/woff` など |
| `.mp4`、`.webm`、`.mov` | `video/mp4`、`video/webm`、`video/quicktime` |
| `.mp3`、`.m4a`、`.ogg`、`.wav` | `audio/mpeg`、`audio/mp4`、`audio/ogg`、`audio/wav` |
| `.pdf`、`.zip`、`.wasm` | `application/pdf`、`application/zip`、`application/wasm` |
| ほか（拡張子の無いものも） | `application/octet-stream` |

ほかの種類にしたいときは、[`_headers`](headers.md) で `Content-Type` を書きます。

## キャッシュ

### ブラウザのキャッシュ

何も書かなければ、次の `Cache-Control` を返します。

| ファイル | Cache-Control |
|---|---|
| HTML | `public, max-age=0, must-revalidate`（毎回確認する） |
| ほか（CSS、JS、画像など） | `public, max-age=3600`（1 時間覚える） |

デプロイした後も、ブラウザは CSS や JS を 1 時間まで前のまま使うことがあります。すぐに替えたいファイルは、名前にバージョンやハッシュを付けてください（`app.3f9a1c.css` など）。名前を替えるファイルは、`_headers` で長く覚えさせると速くなります。

```
/assets/*
  Cache-Control: public, max-age=31536000, immutable
```

ステージングと、IP の制限をしたサイトは、いつも `private, no-cache` です（[アクセスの制限](access.md)）。

### ETag と 304

答えには `ETag`（ファイルの中身のハッシュ）が付きます。`If-None-Match` が同じなら、中身を付けずに 304 を返します。

```sh
curl -I https://<サイト>.heimur.jp/
curl -I -H 'If-None-Match: "<ETag の値>"' https://<サイト>.heimur.jp/
```

### Range

`Range` で 1 つの範囲を読めます（動画の途中から再生するときなど）。206 を返します。範囲がファイルの外なら 416 です。複数の範囲は受けず、全体を返します。

```sh
curl -H 'Range: bytes=0-1023' -o head.bin https://<サイト>.heimur.jp/video.mp4
```

### 配信のキャッシュ

ファイルの中身は、配信の場所でもキャッシュします。キャッシュは中身のハッシュで持つので、デプロイすると新しい中身が返ります。キャッシュを消す操作は不要です。公開してから見えるまでは 1 分ほどかかります。

答えの `x-heim-cache` は、配信のキャッシュから返したもの（`hit`）か、そうでないもの（`miss`）かを表します。

## そのほかの答え

| 状態 | 文 | 意味 |
|---|---|---|
| 503 | このサイトはまだ公開されていません。 | その環境にまだ公開していません（[本番とステージング](deploys.md)） |
| 403 | このサイトは、許された場所からだけ見られます。 | IP の制限で許していない IP です |
| 401 | 認証が必要です。 | ステージングの Basic 認証が必要です |
| 503・451 | このサイトは公開を停止しています。 | サイトを停止しています |
