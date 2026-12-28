# CLAUDE.md — my_web（高橋亮 個人サイト）で作業する Claude 向けメモ

## これは何か
- 高橋亮（東京大学 特任助教）の個人研究者サイト。**日本語 / English / 中文**の3言語。
- Jekyll 4 製。**本番は Cloudflare Pages（独自ドメイン ryotakahashi.me）**。Cloudflare が GitHub 連携で main を直接ビルドする。
  GitHub Pages（takahashiryo.github.io）も `.github/workflows/deploy.yml` で並行稼働している。
- デザインは `../cronos_web`（yokota-cronos.com）に合わせている。明朝（`--serif`）＋青 `#4385f5`、
  セクション見出しは上下罫線つきの `.sechead`。

## 触る前に知っておくべきこと
1. **`_data/` の CSV には手元の作業ファイルから作った派生データが入る**。
   `data_local/` と `*.xlsx` は `.gitignore` 済み。ここに置いたものはコミットしない。
2. **3言語は「1ページ = 1言語 × 1ファイル」構成**。中身は `_includes/page_home.html` /
   `page_list.html` を `lang` 引数つきで include するだけ。文言は `_data/i18n.yml` に集約。
   → 文言を直すときは i18n.yml を直す。ページファイルは基本さわらない。
3. **`baseurl` は空**。独自ドメイン運用なので変更不要。
   サイト内リンクは必ず `relative_url` / `absolute_url` を通すこと（直書き禁止）。
4. **ローカルビルドは動く**（2026-09-02 に確立）。システム Ruby 2.6.10 のままでよいが、
   同梱の bundler 1.17 は解決器が古く arm64 を解せないので、user-install した bundler 2.4 を使う。

   ```bash
   export PATH="$HOME/.gem/ruby/2.6.0/bin:$PATH"   # bundler 2.4.22（gem install --user-install bundler -v 2.4.22）
   bundle install                                   # 初回のみ。gem は ~/.bundle/my_web に入る
   bundle exec jekyll build                         # 0.1 秒ほど
   bash scripts/verify_site.sh                      # CI と同じ検証をローカルで走らせる
   bundle exec jekyll serve                         # http://localhost:4000
   ```

   - **gem の展開先を Dropbox の外に逃がしてある**（`.bundle/config` の `BUNDLE_PATH`）。
     ここを消して Dropbox 配下に入れると数百ファイルの同期が走るので戻さないこと。
   - **`Gemfile.lock` はコミットしない**（gitignore 済み）。手元の lock は
     `PLATFORMS: arm64-darwin-25` に固定されるため、ubuntu で走る CI が解決できなくなる。
   - zsh の `eval "! a | b" >/dev/null` はパイプ否定の終了ステータスを取り違える。
     検証スクリプトで `!` を使わず `test -z "$(...)"` にしているのはこのため。
5. **アンカーの着地位置**はヘッダーが sticky なので JS が `scroll-padding-top` を実測して入れている
   （`_layouts/default.html` 末尾）。ヘッダーの高さを変えたらここも確認する。

## データ

**いまの元データは `data_local/takahashi_publications_awards.xlsx`**（gitignore 済み）。
シートは Publications / Awards / Talks。編集したら次を実行すると `_data/*.csv` が作り直される。

```bash
pip3 install --user openpyxl      # 初回のみ
python3 scripts/from_xlsx.py      # xlsx → _data/*.csv（sortkey は自動計算・並べ替えも）
```

xlsx に `sortkey` 列は持たせない（手で保守することになるため）。`YYYYMMDD` で
計算し直して並べ替えるのはスクリプト側の仕事。Google スプレッドシート同期に
切り替えた場合は `scripts/sync_sheet.py` が同じことをする。

`data_local/build_data.py` は研究室共有の別の投稿管理簿（`Paper Submission
Information.xlsx`）から作る古い経路で、いまは使っていない。

| ファイル | 内容 | 由来 |
| --- | --- | --- |
| `_data/publications.csv` | 論文63件 | 手元データから生成 |
| `_data/awards.csv` | 受賞19件 | researchmap API |
| `_data/talks.csv` | 講演10件 | 手元データから生成 |
| `_data/i18n.yml` | 3言語の文言 | 手書き |
| `_data/profile.yml` | リンク・研究テーマ。4テーマは `name`（picoWear / picoAccessory / picoRobot / picoTronics）で呼び、総称は `research_brand`（pico-Intelligence）。`id` は URL なので変えない | 手書き＋researchmap |
| `_data/facilities.yml` | Facilities ページ（/facilities/）。カテゴリ→機器の2段。機器は name/maker/image（images/facilities/）/qty と ja/en/zh の desc と uses または specs。写真はメーカー公式ページ由来。ページ下部の支援機関ロゴは `_includes/funders.html`（images/logos/）。描画は `_includes/page_facilities.html` | 手書き |
| `_data/prototypes.yml` / `proto_cats.yml` | Prototypes ページ（/prototypes/）。試作デバイスのカード（name/year/cats/image(images/prototypes/)/paper/video/specs と ja/en/zh の desc）と分類タブ。描画は `_includes/page_prototypes.html`、暗い背景の見た目は style.html の .proto | 手書き |
| `_data/bibtex.yml` | タイトル→BibTeX。`scripts/build_bibtex.py` が CSV から生成（DOI があれば Crossref、無ければ CSV から組む。既存の題名は上書きしない）。論文の「BibTeX」ピルで折りたたみ表示 | 生成＋手直し可 |
| `_headers` | Cloudflare Pages のカスタムヘッダ。研究室サイト（cronos_web）と同じ論文 PDF は `Link: rel="canonical"` で研究室側を正規 URL にする。PDF を `paper/` に足すとき、cronos にも同じファイルがあればここにも1行足す | 手書き |
| `_data/arxiv.yml` / `youtube.yml` / `pdf.yml` / `tools.yml` | タイトル→ arXiv URL / YouTube URL / `paper/` 内の PDF パス / 計算ツールなどの URL（「Calculator」ピル）。あるものだけピルが出る。PDF を差し替えたときは `?v=N` を付けてキャッシュを避ける | 手書き（cronos_web の CSV から転記） |
| `media` 列（xlsx の Publications → `publications.csv`） | 論文ごとのメディア掲載 URL。スペース区切りで複数可（cronos_web の `media` 列と同じ形式）。1件なら「Media」ピル、複数なら「Media ▾」で媒体を選ぶメニュー。媒体名はホスト名から自動生成し、`_data/media_outlets.yml`（ホスト→表記）で上書きできる | xlsx（cronos_web の CSV から転記） |

`type` の値: `journal` / `conference` / `preprint`（arXiv などの未査読原稿。venue は `arXiv`、detail は `arXiv:ID`） / `workshop`（ワークショップでの発表） / `organized`（主催したワークショップの提案論文。一覧ではワークショップの組の中に「発表／主催」の小見出しで並ぶ） / `demo` / `poster` / `domestic` / `article`。

**並び順**は `sortkey`（`YYYYMMDD`）の降順。`day` が空のものは `00` になるので、
同じ月の中では日の分かっているものより後ろに来る。同じ日（または両方とも日が不明）の
ときは 種別 → 掲載先 → タイトル の昇順（`scripts/build_cv.py` の `pub_sort_key`）。
スプレッドシート同期に切り替えるときは、Publications シートに **`day` 列**を
足すこと（無いと日が全部空になり、月単位の並びに戻る）。
一覧ページのフィルタタブはこの値から自動生成される。

将来スプレッドシート同期に切り替える場合は、リポジトリ Variables に `SHEET_ID` を入れるだけで
`.github/workflows/update-data.yml` が動く（先頭行が `year` かを検証してから保存する）。

## 作業の作法
- ユーザーは日本語。返答も日本語。
- commit メッセージ末尾に `Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>`。
- push 前に `git fetch && git rebase --autostash origin/main`。
