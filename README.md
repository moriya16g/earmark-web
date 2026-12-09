# Earmark

聴いた曲の中から気になった曲を選び、Obsidianに音楽ノートを作るためのWebページです。HTMLファイル1枚で動くので、サーバーはいりません。

## できること

- ListenBrainz（またはLast.fm）の再生履歴から曲を選ぶ
- Apple Musicのカタログからリリースを探して、ジャケット・リンク・収録曲を取得する
- 主役・低音・展開などのメモとタグを入力する
- Obsidianに新しいノートを作るか、既存のノートに曲を追記する

## 必要なもの

- ListenBrainzのアカウント（無料）と、そこに届いている再生履歴
- ノートを受け取る端末に入っているObsidian

### 再生履歴をListenBrainzに送る

次のどちらかの方法で、ListenBrainzに再生履歴が溜まるようにします。

- スクロブラーアプリの送信先にListenBrainzを追加する。Last.fmと両方に送れるアプリもあります。送信に必要なユーザートークンは、ListenBrainzの設定ページにあります
- ListenBrainzの設定で、Last.fmの履歴を取り込むように接続する。ただし、2026年12月のLast.fm API変更後も取り込みが続くかは確認できていません

### Last.fmから読む場合

2026年12月1日から、Last.fmの再生履歴を読むには、Last.fm Proを契約したアカウントのAPIキーが必要です。設定の「取得元」をLast.fmにして、APIキーを入力してください。

## 使い方

1. ページを開いて「設定」を開き、ユーザー名とVault名を入れる
2. 「最近聴いた曲」から曲を選ぶ
3. 「リリースを選ぶ」で正しいジャケットを選ぶ。アルバム名とアーティスト名が履歴と一致する候補が1つだけなら、自動で選ばれます
4. メモとタグを入れる。空欄のままでもかまいません
5. 「Obsidianでノートを作る」を押す

同じアルバムの2曲目からは「既存のノートに追記」を使います。この端末で一度ノートを作ったアルバムなら、最初から追記が選ばれています。

## 設定

| 項目 | 内容 |
| --- | --- |
| 取得元 | ListenBrainz または Last.fm |
| ユーザー名 | 取得元のユーザー名 |
| APIキー | Last.fmを選んだときだけ必要。Last.fm Proの契約が必要です |
| Vault名 | ノートを作るObsidianのVault名 |
| フォルダ | ノートを置くフォルダ（例: `Music`） |
| 国 | Apple Musicのストアの国コード（既定は `jp`） |
| タグの頭 | タグの前につける文字（例: `techno/` にすると `#techno/ダブ`） |
| 渡し方 | 「URLに本文を載せる」か「クリップボード経由」。Obsidianにうまく渡らないときは、クリップボード経由を試してください |

設定と「作成済み」の記録は、ブラウザのlocalStorageに保存されます。端末やブラウザごとに一度ずつ入力してください。APIキーやユーザー名がこのリポジトリに入ることはありません。

## できるノート

ノートはアルバム単位で、ファイル名は `アーティスト - アルバム.md` です。曲ごとに見出しが1つ増えていきます。

```markdown
---
artist: "[[Kanal 9]]"
album: "Concrete Hours - EP"
cover: "https://is1-ssl.mzstatic.com/.../600x600bb.jpg"
apple_music: "https://music.apple.com/jp/album/concrete-hours-ep/111"
year: 2021
genre: "エレクトロニック"
created: 2026-12-09
---

## 02 Sodium Lamp (Original Mix)
リンク: [Apple Music](https://music.apple.com/jp/album/concrete-hours-ep/111?i=1002)
聴いた日: 2026-12-09
タグ: #重 #ダブ
主役: うねるアシッドベース
低音:
展開: 2:40 キックが抜ける → 3:30 戻って最高潮
情景:
似てる:
```

`cover` は、ObsidianのBasesでカード表示の画像プロパティに指定すると、ジャケットの棚として使えます。

## タグと記入欄を変える

`index.html` の `<script>` の冒頭にある `TAGS`（タグの選択肢）と `FIELDS`（記入欄）を書き換えます。`single: true` のグループは、1つしか選べません。

## 公開（GitHub Pages）

1. リポジトリを公開（Public）にする。無料プランでは、公開リポジトリでしかGitHub Pagesを使えません
2. リポジトリの **Settings** → **Pages** を開く
3. **Build and deployment** の **Source** を **Deploy from a branch** にし、ブランチを `main`、フォルダを `/(root)` にして **Save** を押す
4. しばらく待つと `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けるようになる

スマホやiPadでは、ホーム画面に追加しておくとアプリのように開けます。

## 使っている外部サービス

- [ListenBrainz API](https://listenbrainz.readthedocs.io/)：再生履歴
- [Last.fm API](https://www.last.fm/api)：取得元をLast.fmにしたときだけ
- [iTunes Search API](https://performance-partners.apple.com/search-api)：Apple Musicのリリース、収録曲、ジャケット。1分あたり約20回までの目安があります
- [Cover Art Archive](https://coverartarchive.org/)：Apple Musicなしでノートを作るときのジャケット
- [Obsidian URI](https://obsidian.md/help/uri)（`obsidian://new`）：Obsidianへのノートの受け渡し

## 制限

- Apple Musicのカタログにない音源は、リンクとジャケットを取れません。その場合は「Apple Musicなしでノートを作る」を使ってください
- HTMLファイルを端末に置いて直接開いた場合、スマホやiPadでは動かないことがあります。GitHub Pagesなどに置いてブラウザで開いてください
- 同じアルバムのノートが既にあるときは、「既存のノートに追記」を選んでください。追記はノートの末尾に加わります
