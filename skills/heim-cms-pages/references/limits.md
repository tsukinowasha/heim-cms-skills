<!-- heim-cms の app/internal/app/docs/pages/limits.md から scripts/skill-export.py で作ったもの。ここは直さない -->

# キャッシュと上限

## 上限

| 項目 | 上限 |
|---|---|
| 1ファイルのサイズ | 256 MB（256 MiB） |
| 1つのデプロイのファイルの数 | 20,000個 |
| ファイルのパスの長さ | 1,024バイト |
| `_redirects`、`_headers` | それぞれ256 KB、1,000個の規則まで（[リダイレクト](redirects.md)、[ヘッダー](headers.md)） |
| アップロードが完了していないデプロイ | 2時間で期限切れ。1つのサイトで同時に20個まで（超えると古いものから期限切れにします） |
| 公開できる古いデプロイ | 作成した環境ごとに新しい10個と、公開中のもの（[本番とステージング](deploys.md)） |

上限を超えるものは、デプロイの開始時に拒否します。

同じ接続元（IP）から1分に30,000回を超えると、Cloudflareが1分間`429`を返します（1つの接続元からの大量のアクセスで、請求が膨らむのを防ぐため）。回数はCloudflareの拠点ごとに数えます。ステージングのBasic認証を1分に30回を超えて間違えた接続元にも、1分ほど`429`を返します。

Pagesの容量とリクエストの数は、プランに含まれる分を超えても停止しません（カードを登録していない無料体験中だけは、無料体験で使える分を超えたサイトの公開を停止します）。超過分は請求に追加します（[料金と請求](https://app.heim-cms.jp/docs/start/billing)）。今月の分は、サイトの「概要」の「利用量」で確認できます。

## URLとファイル

リクエストのパスから、次の順でファイルを探します。

| 開いたパス | 返すファイル |
|---|---|
| `/about` | `about`、なければ`about.html`、なければ`about/index.html` |
| `/about/` | `about/index.html` |
| `/` | `index.html` |

`/about`を開いて`about/index.html`を返すとき、`/about/`へのリダイレクトはしません。ページ内の相対パスのリンクは`/about`を基準に解決されるので、ご注意ください。

ファイルがなければ[`_redirects`](redirects.md)の規則を確認し、それでもなければいちばん上の`404.html`をステータス404で返します。

受け付けるのは`GET`と`HEAD`だけです。ほかのメソッドには405を返します。

## Content-Type

拡張子から決めます。アップロード時の種類は使いません。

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
| `.png`、`.jpg`、`.jpeg`、`.gif`、`.webp`、`.avif`、`.ico` | `image/png`など |
| `.woff`、`.woff2`、`.ttf`、`.otf` | `font/woff`など |
| `.mp4`、`.webm`、`.mov` | `video/mp4`、`video/webm`、`video/quicktime` |
| `.mp3`、`.m4a`、`.ogg`、`.wav` | `audio/mpeg`、`audio/mp4`、`audio/ogg`、`audio/wav` |
| `.pdf`、`.zip`、`.wasm` | `application/pdf`、`application/zip`、`application/wasm` |
| その他（拡張子のないものも含む） | `application/octet-stream` |

ほかの種類にしたいときは、[`_headers`](headers.md)で`Content-Type`を書きます。

## キャッシュ

### ブラウザのキャッシュ

何も書かなければ、次の`Cache-Control`を返します。

| ファイル | Cache-Control |
|---|---|
| HTML | `public, max-age=0, must-revalidate`（毎回確認する） |
| その他（CSS、JS、画像など） | `public, max-age=3600`（1時間キャッシュする） |

デプロイした後も、ブラウザはCSSやJSを最大1時間、前のまま使うことがあります。すぐに反映したいファイルは、名前にバージョンやハッシュを付けてください（`app.3f9a1c.css`など）。更新のたびに名前を変えるファイルは、`_headers`で長くキャッシュさせると表示が速くなります。

```
/assets/*
  Cache-Control: public, max-age=31536000, immutable
```

ステージングと、IPの制限をしたサイトは、常に`private, no-cache`です（[アクセスの制限](access.md)）。

### ETagと304

レスポンスには`ETag`（ファイルの内容のハッシュ）が付きます。`If-None-Match`が一致すれば、本文を付けずに304を返します。

```sh
curl -I https://<サイト>.heimur.jp/
curl -I -H 'If-None-Match: "<ETag の値>"' https://<サイト>.heimur.jp/
```

### Range

`Range`で1つの範囲を読み取れます（動画の途中から再生するときなど）。206を返します。範囲がファイルの外なら416を返します。複数の範囲には対応せず、全体を返します。

```sh
curl -H 'Range: bytes=0-1023' -o head.bin https://<サイト>.heimur.jp/video.mp4
```

### 配信のキャッシュ

ファイルの内容は、配信の拠点でもキャッシュします。キャッシュは内容のハッシュで管理するため、デプロイすると新しい内容が返ります。キャッシュを削除する操作は不要です。公開から反映までは1分ほどかかります。

レスポンスの`x-heim-cache`は、配信のキャッシュから返したもの（`hit`）か、そうでないもの（`miss`）かを表します。

## そのほかのレスポンス

| ステータス | 表示される文 | 意味 |
|---|---|---|
| 503 | このサイトはまだ公開されていません。 | その環境にまだ公開していません（[本番とステージング](deploys.md)） |
| 403 | このサイトは、許された場所からだけ見られます。 | IPの制限で許可していないIPです |
| 401 | 認証が必要です。 | ステージングのBasic認証が必要です |
| 503・451 | このサイトは公開を停止しています。 | サイトを停止しています |
