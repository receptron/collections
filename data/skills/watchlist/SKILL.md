---
name: watchlist
description: A personal movie and TV-show watchlist. Use whenever the user asks
  to add, list, update, or remove a film / drama / anime ("映画を追加して",
  "あの番組を観た", "watchlist に入れて", "この映画の感想を書く",
  "Netflix で観たいやつ"). Records live at `data/watchlist/items/<id>.json`;
  the user views them at `/collections/watchlist`, rendered from `schema.json`
  by the host. All record I/O via the `manageCollection` tool
  (`getItems` / `putItems`).
---

# 映画・ドラマ (schema-driven collection)

## Record shape
- `id` — kebab-case slug, primary key (the filename, no extension)
- `title` — string, required (作品タイトル)
- `image` — workspace 相対パスの文字列。作品サムネ/ポスター。あらかじめ `downloads/images/watchlist/` 等にダウンロードした画像を指す (例 `downloads/images/watchlist/queens-gambit.jpg`)。外部 URL は入れない。詳細ビューでのみ `<img>` 表示 (一覧テーブルには出ない)
- `type` — enum: `"映画"` / `"TVドラマ"` / `"アニメ"` / `"ドキュメンタリー"` / `"その他"`
- `mainActor` — string (主役の名前。複数なら "A, B" のようにカンマ区切り)
- `genre` — string (e.g. "SF", "コメディ", "サスペンス", "恋愛")
- `platform` — string (e.g. "Netflix", "Amazon Prime", "Disney+", "Apple TV+", "Hulu", "U-NEXT", "劇場")
- `synopsis` — multi-line text (あらすじ。ネタバレを避けたい時は控えめに)
- `watched` — boolean; 視聴したら `true`
- `rating` — `"★"` 〜 `"★★★★★"` (enum、文字列のまま保存)。UI では `watched: true` の時だけ表示
- `impression` — markdown (感想・レビュー)。UI では `watched: true` の時だけ表示

## What to do

**Add** — derive a kebab-case `id` from the title (e.g. `oppenheimer`,
`shogun-2024`). 邦画・邦ドラマはローマ字化するか英題があれば英題から作る
(`shin-godzilla`, `silent-tokyo`)。`getItems` に `fields: ["id"]` を渡して
既存 id を確認し、被ったら `-2` などのサフィックスを付ける。レコードは
`manageCollection` の `putItems` で書き込む（required / enum / primaryKey を
サーバー側で検証し `{ written, rejected }` を返す。rejected は `problem` を
見て直して再送）。これから観る作品の場合は
`watched`, `rating`, `impression` は書かない（フィールドごと省略）。

**レコードを書いたら、続けて必ずポスター画像も自動入手する**（ユーザーに
確認しない。取得手順は下の「Fetch poster image」）。取得できたら
`putItems` の `mode: "merge"` で `{ id, image }` を追記する。

**Fetch poster image** — 保存先は `downloads/images/watchlist/<id>.<ext>`
（ファイル名はレコード `id` に一致、拡張子は実際のフォーマットに合わせ
`.jpg` / `.png`）。`image` フィールドにはその workspace 相対パスを入れる。
入手は次の順でフォールバックする:

1. **Wikipedia REST API** — `curl -s "https://en.wikipedia.org/api/rest_v1/page/summary/<記事名>"`
   （日本作品は `ja.wikipedia.org` も試す）。JSON の `originalimage.source`
   （なければ `thumbnail.source`）をダウンロード。記事名は英題 / 正式タイトル
   で URL エンコードする。
2. **TMDB / TheTVDB のポスター URL** — Wikipedia に記事が無い・画像が
   ポスターでない場合、WebSearch で `<title> poster site:themoviedb.org` 等を
   探し、`image.tmdb.org` の直リンク（`/t/p/w500/...`）を curl で保存。
3. **generateImage フォールバック** — 上記で入手できなければ、`generateImage`
   で「文字なし・ポスター風イラスト」（タイトル文字を入れない。実写ポスターの
   模倣ではなく作品の雰囲気を描いたイラスト）を生成し、生成先から
   `downloads/images/watchlist/<id>.<ext>` へコピーする。AI 生成である旨を
   ユーザーへの返信で一言添える。

ダウンロード後は `file` コマンド等で中身が本当に画像か確認し（HTML エラー
ページ対策）、壊れていたら次のソースへ。どのソースからも取れなかった場合は
`image` を空のままにし、その旨をユーザーに伝える。

**List** — fetch with `getItems` (pass `ids` / `fields` to keep results small);
don't recite every record in chat. Point the
user at `/collections/watchlist` for the full table. もし「観たいやつ教えて」
のように絞り込みを聞かれたら、`getItems` で読んで `watched: false` (または未設定) の
ものだけを箇条書きで返す。

**Update / mark watched / rate** — `putItems` with `mode: "merge"` and a partial
row `{ id, <changed fields> }` (the default upsert replaces the whole record).
視聴したと言われたら
`watched: true` をセットしてから `rating` (`"★"` 〜 `"★★★★★"`) と `impression`
を書く。感想は markdown で複数段落 OK。ユーザーの言葉を勝手に脚色しない。

**Delete** — remove the file (manageCollection has no delete).
