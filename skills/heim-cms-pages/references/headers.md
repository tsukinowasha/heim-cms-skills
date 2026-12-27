<!-- heim-cms の app/internal/app/docs/pages/headers.md から scripts/skill-export.py で作ったもの。ここは直さない -->

# ヘッダー（_headers）

フォルダのいちばん上に`_headers`を置くと、レスポンスに追加するヘッダーの規則として読み込みます。`_headers`自体は公開しません。書き方はNetlifyの`_headers`の一部と同じです。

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

- インデントしない行がパスです。その下のインデントした行に`名前: 値`を書きます
- `#`で始まる行と空行は無視します
- パスの書き方は`_redirects`の`from`と同じです（`:名前`は1段、最後の段の`*`は残りすべてに一致します。[リダイレクト](redirects.md)）

## 適用のしかた

- リクエストのパス（ブラウザが開いたURLのパス）で照合します。`/about`を開いて`about.html`を返すときも、照合するのは`/about`です
- 一致した規則はすべて、上から順に追加します。同じ名前のヘッダーは、後の規則の値で上書きします（`/*`と`/assets/*`の両方に`Cache-Control`を書いた場合、`/assets/`の下は`/assets/*`の値になります）
- `Link`と`Vary`だけは上書きせず、`, `でつないで1つにします
- ファイルを返すレスポンス（`404.html`を返すときも含む）に付けます。リダイレクトのレスポンスには付けません

## 設定できないヘッダー

次のヘッダーは書けません。書くとデプロイを拒否します。

`Content-Length`、`Content-Range`、`Content-Encoding`、`Transfer-Encoding`、`ETag`、`Set-Cookie`、`Connection`、`Location`

また、次のヘッダーは規則より優先します。

| ヘッダー | 値 |
|---|---|
| `X-Content-Type-Options` | 常に`nosniff` |
| `Cache-Control` | ステージングと、IPの制限をしたサイトでは`private, no-cache`（規則の値は使いません） |
| `X-Robots-Tag` | ステージングと、IPの制限をしたサイトでは`noindex` |

`Content-Type`は拡張子から決めます（[キャッシュと上限](limits.md)）。`_headers`で書き換えることもできます。

## デプロイ時に拒否するもの

エラーがあると、何行目かを表示してデプロイを拒否します。

```
_headers 2行目：先にパスの行が必要です
```

| 拒否するもの |
|---|
| パスの行より前の`名前: 値` |
| `/`で始まらないパス、最後の段以外の`*` |
| `名前: 値`の形式でない行 |
| 上の「設定できないヘッダー」 |
| ASCII以外の値（日本語、改行） |

上限：パスは1,000個まで、1つのパスのヘッダーは100個まで、ファイルは256 KBまで、パスと1つのヘッダー（名前と値）はそれぞれ2,000バイトまで。

## 確認

```sh
curl -I https://<サイト>.heimur.jp/
```
