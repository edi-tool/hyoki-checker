# 進捗: Web Worker 経由の表記ゆれチェック

## 2026-12-27 デザイン改修（Apple HIG共通仕様）

- 余白を4pxスケール、文字を13/15/17/20/28、角丸を8/12/16にそろえ、操作部品の高さを44px以上にした。タブは1行横スクロール、選択中は色と太字で示す。
- 補助文字・バッジ・プレースホルダのコントラストを4.5対1以上にし、セマンティック変数を追加。ライトとダークは自動追従のみ。
- CSS変更に合わせてバージョン表記を20261227aに更新。スマホ390pxとPC1280px、ライトとダークで表示確認（横はみ出しなし）。

## 2026-12-17 文化庁パックの利用条件

- `bunka-official` パックの `source.license` を「要個別確認」から、文部科学省ウェブサイト利用規約（令和8年11月25日最終改正。文化庁サイトにも適用）に確定。根拠は文化庁「ホームページについて」の著作権の項と規約本文。`THIRD_PARTY_LICENSES/Bunka-Source-NOTICE.txt` に条件（出典・加工の明示・第三者の権利）と本パックの対応を記載。パックは初期OFF・自動修正なしのまま。
- `npm run build:rules` で生成物を更新。`js/defaultDict.js` が変わったため `?v=`・`APP_VERSION` を 20261217a に。

## 2026-12-12 キーボード操作

- ページ先頭のスキップリンクから主操作領域へ移動できるようにした。

## 2026-12-03 セッション（検索経由の利用の改善）

- 先生向けの利用場面を、折りたたみの「使い方・よくある質問」に1問追加した（画面の構成と `<title>` は変更なし）。`npm test` 全件成功。

## 2026-11-06 セッション（検索対策: ツールの説明節）

- Google の site: 検索と Search Console で、表記統一さん・文字数集計さん・黒板補正さん・図形作成さん・配色提案さんが未登録と判明。原因は、送信済みのサイトマップが旧 `/各ツール/sitemap.xml`（取得不可）だけで、ルートの `/sitemap.xml` が未送信だったこと（Search Console で送信し、旧3件を削除済み。ハブの progress.md 参照）。
- 本文が少なかったため、`</main>` と `<footer>` の間に「〇〇さんでできること・使い方・よくある質問」の節（`.et-about`）を追加。内容は README の機能・制限事項の範囲だけで書いた。CSS は「edi-tool 共通: ツールの説明」として末尾に追加。
- ユーザー指摘（末尾が長く美しくない）を受け、同日中に閉じた開閉パネル（`<details class="et-about">`、見出し「使い方・よくある質問」、幅 40rem）へ改めた。本文は HTML に残るので、Google は閉じた中身も評価の対象にする。
- 検証: `npm test`・`npm run check` 緑。Playwright（システムの Chrome）で PC 1280px／スマホ 375px・ダークの表示と横スクロールなしを確認。

## 2026-11-06 セッション（edi-tool 共通デザイン 2026-11-06 版の適用）

- edi-tool/.github の `DESIGN.md` 2026-11-06 版（案C「ソフト面×蛍光オレンジ」）に合わせて配色を置換した。背景 #f8f6f2 → #f5f5f7、アクセント #f28c06 → #ff6a00、文字用アクセントとフォーカス枠 #9a5200・#b35f00 → #c2410c、ダークは無彩の黒（#0b0b0c・#161618 ほか）に。
- 角丸の 6/10/14/20px を 8/12/16/24px に置き換えた（それ以外の値はそのまま）。
- `?v=`・`APP_VERSION` を 20261106c に。progress.md 更新後に `npm run build:css` で `style.dist.css` を再生成。
- 共通の上部バー（「edi-tool ＞ ツール名」、`.et-bar`）を追加し、旧 `.brand-link` を外した。見出しを左寄せ・太字（800）に。`--accent-soft` を淡オレンジから無彩の薄灰 #f0f0f3（ダーク #222225）に。
- 見出しの飾り縦線（オレンジ・赤）を外し、「クリア」を枠付き・高さ 44px のボタンに。`?v=`・`APP_VERSION` は 20261106c。
- 文字記号（⚠・✓・🔒・▼・↓・←・→・×）を、共通の線のアイコン（`data-icon` 属性と `.et-i`、CSS マスク）に置き換えた。
- 辞書エラーの「詳細を表示」に `aria-expanded` と開閉で回るシェブロン、閉じるボタンを 44px の線アイコンに。
- 他社ブランドの分析資料だった `DESIGN.md` を、共通デザインの正本への案内に差し替えた。`ogp.png` を新しい配色に。
- ファビコンを共通の形（蛍光オレンジの角丸＋ツールの線アイコン）に。`favicon.svg`・`favicon.ico`（16/32/48）・`favicon.png`（192）・`apple-touch-icon.png`（180）を置き、`<head>` の指定を3行にそろえた（生成はハブの `scripts/ogp/favicon.js`）。
- ブックマーク名（`<title>`・`og:title`）を「短い用途｜ツール名」にそろえ、「表記ゆれチェック｜表記統一さん」にした。登録済みのブックマーク名は自動では変わらない。

## 2026-11-05 セッション（edi-tool 共通デザインの適用）

- edi-tool/.github の `DESIGN.md`（共通トークン）に合わせた。`style.css` 先頭に共通トークンとダークモードを追加し、Tailwind の配色変数（`--color-white`・`--color-gray-*` など）をダーク時に置き換えた。`--text-xs` を 13px に。
- 基準未満だった配色を修正: 主ボタンの白字×オレンジ（2.3:1）→ 墨字、成功ボタン #43a047（白字 3.3:1）→ #2e7d32、推奨表記の文字色 #d97706（白地 3.2:1）とタブ・強調のオレンジ文字 → `--accent-ink`。フォーカス枠を 3px・`--focus` に（Tailwind の outline 打ち消しより優先）。
- `index.html`・`js/app.js` の任意値クラス（色の直書き）をトークン参照に置換。10px・11px の任意値は text-xs に。`?v=`・`APP_VERSION` を 20261105a に。

## 2026-10-30 セッション（コードスキャン指摘の解消）

- CodeQL `js/xss-through-dom`（`js/app.js` のプレビュー）: `escapeHTML` が読めないときの代替が本文をそのまま `innerHTML` に入れていた。`textContent` に変更。`?v=`・`APP_VERSION` を 20261030a に。`npm test` 29件合格。

## 2026-10-20 セッション（PR・ブランチの整理と dependabot の設定）

- マージ済みの `feat/detection-accuracy`（#44）が残っていたが、ブランチ自動削除の設定とあわせて解消済み。オープンPRは0件。
- `.github/dependabot.yml` を月1回・1PR（groups）・上限2件に変更（#45、edi-tool.github.io と同じ方針）。pdfjs-dist を含む更新PRでは従来どおり `npm ci` → `npm run sync:pdfjs` で CDN・README・`cmaps/` をそろえる旨をコメントに明記。
- リポジトリ横断の記録は Editorial-Workspace の `docs/261020_repository_maintenance.md`。

## 2026-10-20 セッション（同義語辞書の更新確認）

- Sudachi 同義語辞書の上流に v20260723・v20261015 の更新があったため、v20261015 の `synonyms.txt` から `backend/dicts/synonym_variants.json` を再生成（fbc7654、22,148 → 22,377 クラスタ）。
- 取得した `synonyms.txt` が v20261015 と同一（git blob 一致）であること、作業フォルダで再生成した JSON がコミット済みのものと完全一致することを確認。`pytest backend/tests` 14件合格。
- 生成元の版を NOTICE の Sudachi 節（Version）に記録し、`build_synonym_dict.py` の docstring に「再生成したら Version を更新する」を追記。
- 上流の確認記録は editorial-prompts-dev の `docs/upstream-registry.md`。

## 2026-10-13 セッション（検出ロジックと既定辞書の見直し、Beta タブの使い勝手）

先行ツール（textlint 15.8 / prh 6.1 / textlint-rule-preset-ja-technical-writing 12 / JTF プリセット 3.0.3 / kuromoji 0.1.2 / lindera-wasm 2.1）を確認したうえで、
「バニラ JS・辞書ベース・ブラウザ完結」の方針は変えず、検出の取りこぼしと誤検知を減らした。

### 見つかった問題（改修前）

- **辞書形しか検出できない**: 「気付く／気づく」のルールが「気づいた・気づき」に反応しない（Kuromoji を読み込まない限り）。
- **絶対に一致しないルール**: 「～ていく／～て行く」など先頭に「～」が付いた 12 ルールと、「１つ、２つ／一つ、二つ」「５か年／５ヵ年」は、その文字列どおりにしか一致しなかった。
- **部分一致の誤検知**: 単位の `g`・`L`・`mm` が英単語（Google・HTML・command）に、「ミリ」がファミリーに、「プレゼン」がプレゼントに、「致します」が一致しますに、「更に」が変更にに、「故に」が事故にに、「箇所」が該当箇所に一致していた。
- **誤った推奨**: 「打ち合わせ → 打合」「問い合わせ → 問合」「かたち → 図形」のように、統一先として不適切なものがあった。
- **PDF の行末で切れた語**（「気づ⏎いた」）を検出できなかった。
- 検証コーパス（`tests/detection-corpus.js`、誤検知しやすい語を意図的に集めた 70 行）での成績: 指摘すべき表記 25/61、誤検知の回避 24/44。

### 解析エンジン（`js/analyzer.js`）

- **`inflect`**: ルールに活用型（`godan-ku`・`ichidan`・`i-adj` など 11 種）を指定すると、辞書形から語幹を取り「語幹＋活用語尾」で照合する。
  結果の `counts` には実際に出てきた形（`forms`）を添え、置換は語幹だけを差し替える（気づいた → 気付いた）。
  語幹が漢字 1 字の五段動詞（落す・分る・持つ）は、直前が漢字なら熟語＋語尾（欠落し・自分ら・気持ち）とみなして除外する。
- **`exceptions`**: 別語として読み飛ばす文字列（「プレゼン」に対する「プレゼント」）。数えずに文字だけ消費する。
- **英字の語境界**: 英字で始まる・終わる語は、英単語の途中への一致を除外。
- **行またぎ**: 和文どうしの改行を取り除いた解析用テキストで照合し、検出位置は元テキストへ戻す（`buildAnalysisView` / `remapResult`）。空行・句読点の後ろ・欧文の行はつながない。
- **pattern ルールの置換**: 一致結果から `$1` などを展開する方式に変更（一致文字列に正規表現をかけ直す旧方式は、前後を見る条件があると置換されなかった）。
- **Kuromoji**: 複数形態素の語（身に付ける）を先頭の形態素で代表させていた誤りを修正。本文を 1 回だけ走査し、出現位置つきで返す。

### 既定辞書（`rules/packs/company/`）

- 172 → 212 ルール。活用を指定 30、正規表現へ書き換え 33、例外語を追加 13、削除 2（「する／為る」「支払／支払い／支払ひ」）、追加 42（`rules-05.json`）。
- 複合語の送り仮名（打ち合わせ・申し込み など 12 ルール）は統一先を決めない `consistency` に、学年で使い分ける用語（たし算／足し算、かたち／図形 など 14 ルール）と弊社／当社・貴社／御社・受付／受け付けは `contextual` に変更。
- 追加 42 ルールは、常用漢字表にない漢字・読みを平仮名で書く語（勿論・或いは・筈・所謂 など）と、形式名詞・補助動詞（～の様に・～て欲しい・～に過ぎない など）。
  「表外字」と理由に書いたものは、常用漢字さんの常用漢字リストと突き合わせて確認した（移行スクリプトで検証）。
- **ルールの自己テスト**: 各ルールに `hit`（指摘が出るはずの例）・`miss`（出てはいけない例）を書ける。`npm run validate:rules` が実際の解析エンジンで検証し、生成物（`js/defaultDict.js`）には含めない。現在 423 例。
- 改修後の検証コーパスの成績: 指摘すべき表記 61/61、誤検知の回避 44/44。リポジトリ群の Markdown（約 205 万字）で目視確認し、誤検知の多かった「～て見る」「～て置く」「～て行く」は対象の動詞を絞った。

### 画面

- **検知結果**: 原文の出現順に並べ替え。活用するルールは実際の形（原文: 気づい・気づき）を表示。「この指摘を隠す」「隠した指摘を戻す」を追加（`ignoredGroups` は以前から変数だけあり、操作する画面が無かった）。
  出典表示を「表記統一さん 既定辞書（新聞表記）」に、開発者向けの定型文（旧辞書から移行したルール…）は非表示に。
- **活用形タブ（Beta）**: 結果が「基本形: ○○」だけだったのを、表記ごとの件数・実際の形・クリックで原文へ移動、に変更。本文を変えると自動で再解析（「再解析」ボタンは廃止）。
  上限を 1 万字 → 20 万字に上げ、超過時はポップアップではなくタブ内に表示。「次回から自動で読み込む」（localStorage `hyoki_kuromoji_auto`）を追加。
  読み込み後に検知結果タブへ語の区切りが反映されることを明示し、チェックボックスで切れるようにした。
- **辞書設定タブ（Beta）**: ルールパックに説明を表示。カスタムルールは読点「、」・全角カンマでも区切れる。読み込み・追加の結果はタブ内に表示（alert をやめた）。

### 注意点（次回以降）

- `style.dist.css` は変更なし。追加したマークアップは既存のクラスだけで組んだ（未使用だったクラスを足すと再生成が必要になる。ドキュメントにクラス名を書くだけでも Tailwind が拾うので注意）。削除した「再解析」ボタンだけが使っていた `py-2.5` は、この行に文字として残っているため生成物にも残る（Tailwind は progress.md も走査する）。Windows で `npm run build:css` を実行すると既知の末尾 1 桁の差（`.0796585`）が出るので、今回も `.0796584` へ戻して差分なしを確認した。
- 活用の語尾は主な形だけ（`INFLECTION_ENDINGS`）。「気づけば」のような仮定形は五段の「け」で拾えるが、一段動詞の「出来れば」は「れ」で拾う、といった近似。
- 「持つ → もつ」は活用形も指摘するようになったため、物を手に持つ場合の指摘が増える（要確認・理由欄で説明）。多すぎる場合は `company.0040` の `inflect` を外す。
- `backend/`（任意・未接続）は `inflect`・`exceptions` を解釈しない。Python の `re` が解釈できない正規表現（`\p{sc=Han}`・可変長の後読み）のルールは読み飛ばす。
- `backend/__pycache__/*.pyc` が Git に追跡されたままになっている（`.gitignore` には記載済み）。`git rm -r --cached backend/__pycache__ backend/tests/__pycache__` で外せる。
- `npm audit` の high 4 件は開発用の `@tailwindcss/cli` → `@parcel/watcher` → `micromatch` → `braces` 由来（公開物には含まれない）。`npm audit fix --force` は tailwind を 4.3.0 へ下げるため適用していない。

## 2026-10-01 セッション（保守）

- mammoth を 1.12.0 → 1.13.0 に更新（変更履歴付き Word の「移動」段落の読み取り改善。呼び出しは `await` のみで Promise 実装変更の影響なし）。
- CDN スクリプトに SRI（`integrity` sha384 + `crossorigin="anonymous"`）を付与。未公開原稿を扱うため、CDN 側が改ざんされた場合にブラウザが読み込みを拒否する。
  ハッシュは jsDelivr の配信ファイルから算出し、メタデータ API の sha256 と一致を確認。誤ったハッシュで遮断されること、変更履歴（挿入）を含む docx の本文抽出もブラウザで確認済み。
- **CDN の版を上げるときは `integrity` も必ず更新する**（古いハッシュのままだと読み込みが拒否され、Word 読込が動かなくなる）。
- GitHub Actions を Node 24 対応の最新メジャー版へ更新（Node 20 は 2026-09-23 にランナーから撤去）。
- 後半「未解決事項」の「`style.dist.css` の同期を保証するCIが無い」は解消済み（`.github/workflows/ci.yml` の「生成物が最新か確認（CSS）」）。

## 2026-09-24 セッション（SEO）

- `og:site_name`（edi-tool）を追加
- `<title>`・`og:title` をキーワード先頭（「{機能名} | {ツール名}」）に変更
- 構造化データを `@graph` 化: WebApplication に `url`・`operatingSystem`・`offers`（無料）・`isPartOf`/`publisher`（ハブの `#website`/`#organization`）を追加し、BreadcrumbList（edi-tool > ツール）を追加

## 現在の状態（2026-07-17 時点）

| 項目       | 状態                                                                       |
| ---------- | -------------------------------------------------------------------------- |
| main       | `0a444b6`                                                                  |
| ブランチ   | リモートは `main` のみ（マージ済みブランチは全て削除）                     |
| PR         | open なし                                                                  |
| open Issue | #15（JTF全ルール）、#16（prh辞書）、#27（ファジー精度）                    |
| 動作形態   | フロント単体（`js/app.js` の `API_BASE` は空。backend は任意構成で未接続） |
| テスト     | `npm test` 29件、`npm run validate:rules` 5パック219ルール・423例、backend pytest 14件（2026-10-13 更新） |
| Tailwind   | 4.3.2（`style.dist.css` はコミット管理。CI無しのため手動再生成が必要）     |

古いコミット履歴表（`ff48812` 等）は情報が古くなったため削除した。履歴は `git log` を参照。

## 2026-09-24 セッション（UI/デザイン改善）

- **レスポンシブ化**: 1023px 以下で右パネルを下に回して縦積み（従来は 390px 幅で横にはみ出し、入力欄が縦書き状に潰れていた）。
- **PC の作業領域**: `h-full` が効かず入力欄が数行に縮んでいたため、左右の列を stretch させ、作業領域を画面の高さ（`100dvh - 150px`）に収めた。入力・プレビュー・結果はそれぞれ枠内でスクロール。
- 見出しを他ツールと揃えた（h1 18px/600、サブ 13px、上に「edi-tool」リンク）。フッターも 12px・区切り線なしに統一し、ツール一覧へのリンクを追加。
- 低コントラストの `text-gray-400` を `text-gray-500` に、文字色の `#f28c06` を `#b35f00` に。空の件数バッジを非表示。辞書エラーバナーの × に `aria-label`。
- CSS は `style.css` の末尾にプレーン CSS で追加し `npm run build:css` で再生成。JS/CSS の `?v=` と `APP_VERSION` を `20260924a` に更新。

## 2026-09-24 セッション（第2弾: アイコン・OGP・改行）

- **アイコン**: 絵文字（📂📄📥📁📤⏳⚠）を他ツールと同じ線画 SVG とスピナーに置換（OS ごとの見た目の差をなくす）。
- **OGP**: 共有カード用の `ogp.png`（1200×630、Noto Sans JP で生成）を追加し、`og:image` をファビコンから差し替え、`twitter:card` を `summary_large_image` に。
- **改行**: body の `word-break: break-all` を `normal` + `overflow-wrap: anywhere` に変更。和文は従来どおり1字単位で折り返し、英単語（License、Word 等）は途中で割らない。
- `?v=` と `APP_VERSION` を `20260924b` に更新。進捗メモ追記後に `npm run build:css` を実行（Tailwind は progress.md も走査するため）。

## 2026-09-24 セッション（第3弾: 辞書ラベル）

- 外部公開ツールのため、デフォルト辞書のラベル「社内標準」を「新聞表記」に変更（`rules/manifest.json` を修正し `npm run build:rules` で再生成。`js/defaultDict.js`・`backend/dicts/default_dict.json` も同様）。
- `?v=` と `APP_VERSION` を `20260924c` に更新。

## 2026-09-24 セッション（Render のビルド失敗を解消）

- **原因**: Render の `hyoki-checker-api` はダッシュボードで作成した**ネイティブ Python 環境**のサービスで、`render.yaml`（Docker 指定）と `Dockerfile` を使っていない。
  ビルドコマンドはリポジトリ直下の `pip install -r requirements.txt` で、直下に同名ファイルがないため毎回
  `ERROR: Could not open requirements file` で失敗していた（main への push ごとに自動デプロイされ失敗）。
- **対応**: 直下に `requirements.txt`（`-r backend/requirements.txt` のみ）と `.python-version`（3.11、Dockerfile と揃える）を追加。
  依存の追加・変更は引き続き `backend/requirements.txt` で行う。
- **確認**: Python 3.11 の新規 venv で直下から `pip install -r requirements.txt` → 成功。`uvicorn backend.main:app` で起動し `/analyze`・`/dict/info` が応答。
- **要確認（ダッシュボード）**: Start Command が `uvicorn backend.main:app --host 0.0.0.0 --port $PORT` になっていること。

## 現在のアーキテクチャ

| ファイル             | 役割                                                                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `index.html`         | UIシェル（マークアップのみ、defer スクリプト読込）                                                                           |
| `js/app.js`          | **新規** UIロジック全体：Worker通信・イベント登録・描画関数・初期化（DOMContentLoaded）                                      |
| `js/worker.js`       | Worker: `ANALYZE` / `FUZZY` / `INIT_KUROMOJI` / `KUROMOJI_ANALYZE` を処理                                                    |
| `js/analyzer.js`     | `analyze` / `analyzeAsync` / `fuzzyAnalyze` / `kuromojiAnalyze` / `buildHighlightedHTML` / `escapeHTML`                      |
| `js/defaultDict.js`  | **生成ファイル**（`GENERATED_RULES`／5パック219ルール）。原本は `rules/packs/`、`npm run build:rules` で生成。直接編集しない |
| `js/dictManager.js`  | カスタム辞書管理（localStorage + JSON/TSV/CSV import、パックON/OFF）                                                         |
| `js/documentText.js` | PDF.js の断片から改行・語間を復元してテキスト化                                                                              |

**削除済:**

- `js/main.js` — 旧アーキテクチャ用（コミット `ff48812` で削除）

---

## Worker プロトコル

送信: `{ id, type, payload }`
受信: `{ id, type: 'RESULT', results }` または `{ id, type: 'ERROR', message }`

| type               | payload                       | 戻り値                                         |
| ------------------ | ----------------------------- | ---------------------------------------------- |
| `ANALYZE`          | `{ text, dict, boundaryAware }` | `[{ group, recommended, counts[], others[] }]` |
| `FUZZY`            | `{ text, dict, maxDistance }` | `[{ dictWord, group, candidates[] }]`          |
| `INIT_KUROMOJI`    | `{}`                          | `true`                                         |
| `KUROMOJI_ANALYZE` | `{ text, dict }`              | `[{ ruleId, group, preferred, foundBases[{ word, count, surfaces, occurrences }] }]` |

kuromoji は `INIT_KUROMOJI`/`KUROMOJI_ANALYZE` 呼び出し時に遅延 importScripts（CDN失敗時も ANALYZE/FUZZY は継続動作）。

---

## 表示フォーマット（検知結果タブ）

グループ内の各バリアント＋出現件数を並べる形式:

```
ウェブ・web・ウエブ
  ウェブ   2件
  web     2件
  ウエブ   1件
```

---

---

# セッション別の経緯（履歴）

ここから下は時系列の作業記録。**冒頭の「現在の状態」が最新**であり、以下に含まれる
「未解決」「予定」の記述は後のセッションで解消されている場合がある（解消済みのものには
取り消し線と注記を付けている）。

## リファクタリング内容（コミット `ff48812`）

**問題の根本原因:**

- index.html 行353の inline script（defer 無し）が、`new DictionaryManager()` を呼び出していた。
- `DictionaryManager` は `js/dictManager.js` 由来で `<script defer>` で読み込まれるため、
  HTML パース中には未定義 → ReferenceError → 以降の関数定義・イベントリスナーが走らない。

**解決方法:**

1. index.html の inline script（17-31行, 353-779行）を全て `js/app.js` に移動。
2. `js/app.js` を `<script defer src="js/app.js">` で読込（defer により依存スクリプト完全ロード後に実行）。
3. 初期化を `DOMContentLoaded` で一元化（`setTimeout` 遅延ハック廃止）。
4. Word/PDF 読込時にライブラリ存在チェック追加（pdfjsLib, mammoth）。
5. `.txt` ファイル対応追加。
6. `js/main.js` 削除（未使用）。

**構文検査:** `node --check js/app.js` 通過済み。

## 整合性修正（2026-04-21）

| コミット                                                                   | 内容                                                                        |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `fix: align primary color with DESIGN.md and remove stale SW registration` | PR [#9](https://github.com/edi-tool/hyoki-checker/pull/9) → main マージ済み |

**修正内容:**

- `style.css`: `.btn-primary`・`.tab-btn.active`・`.drop-zone:hover` の色 #118e9e（青）→ #f28c06（オレンジ）に統一（DESIGN.md 準拠）
- `index.html`: インライン Tailwind クラスの色参照を一括置換（#118e9e/#0e7784/#f0fbfc/#b2ebf2 → オレンジ系）
- `js/app.js`: 旧 Service Worker 登録コード3行削除（sw.js は削除専用スクリプトのため不要）

## バックエンド実装（PR #10、2026-04-21）

| ファイル                  | 内容                                                             |
| ------------------------- | ---------------------------------------------------------------- |
| `backend/main.py`         | FastAPI v2（lifespan, CORS, /analyze, /dict/custom, /dict/info） |
| `backend/analyzer.py`     | Aho-Corasick + SudachiPy 自動検知                                |
| `backend/chunker.py`      | テキスト分割                                                     |
| `backend/dict_manager.py` | 階層辞書管理                                                     |
| `backend/models.py`       | Pydantic モデル                                                  |
| `Dockerfile`              | ルートに配置、絶対パス指定                                       |
| `render.yaml`             | `env: docker` で Render Blueprint 設定                           |

### Render デプロイ状況

- Render サービス名: `hyoki-checker-api`
- 3度のビルド失敗（requirements.txt パス問題）→ `env: docker` + 絶対パス指定で修正済み（コミット `f36ee65`）
- ✅ デプロイ成功後に `js/app.js` の `API_BASE` を Render URL に更新予定

### フロントエンド修正（2026-04-21）

| 対応           | 内容                                                                               |
| -------------- | ---------------------------------------------------------------------------------- |
| favicon        | `favicon.png` を `index.html` で参照（`<link rel="icon">`）                        |
| PDF.js cMapUrl | `pdfjsLib.getDocument()` に `cMapUrl` / `cMapPacked` 追加（日本語PDF文字化け防止） |
| Tailwind       | CDN スクリプト除去 → CLI ビルド済み `style.dist.css` に移行                        |

### 当時の状態（2026-04-21 時点・履歴）

✅ PR #9・#10 マージ済み / ⏳ Render デプロイ確認待ち（コミット `f36ee65`）

> その後 PR #22（`fix: render.yaml を Docker 構成に戻しデプロイ失敗を解消`）で解消。
> ただし `js/app.js` の `API_BASE` は空のままで、backend は接続していない（フロント単体で動作）。

## 実用性検証（2026-06-12）

テスト用docx（表記揺れ混入575字）をローカルで投入し全機能を検証。

### 動作OK

- docx読込（mammoth、表内テキストも抽出）／基本検出7グループ（再現率良好）
- プレビューハイライト（非推奨形を<mark>表示）
- カスタム辞書追加→即時再解析OK（localStorage）
- 5万字でも解析12ms（フロントのみで書籍1章は十分高速）

### バグ・重大課題

1. ~~**Kuromoji活用形が動作不能**: `worker.js` L10 の絶対URLがkuromoji内部で壊れ `GET /localhost:8000/dict/...` 404~~ → **解消済み**（PR #5。現在 `js/worker.js:16` は `self.KUROMOJI_DIC_PATH = '../dict/'`）
2. ~~**「修正済みWord出力」が未修正のまま出力**: 置換機能が未実装（`replacementLog` は宣言のみ）~~ → **解消済み（2026-06-17、本ファイル参照）**
3. ~~**部分文字列の重複カウント**: `analyzer.js` analyze() が単純match()のため「サーバー」が「サーバ」にも加算~~ → **解消済み**（2026-06-12「共通基盤の修正」で `analyzeGroup` を共有化、形態素境界フィルタを追加）
4. ~~**推奨形=最多出現**: 出版社の表記基準と無関係~~ → **解消済み**（2026-07-14「基準表記の固定」。`recommended` は常にルールの `preferred`、最多表記は `observedMajority` として分離）
5. **ファジー検出はノイズ過多**: 「子ど」「業づく」等の断片が大量、実用困難
   → 2026-06-12 のタスクAで一度は改善したが、**2026-07-17 の再実測で依然として実用水準になし**。
   非表示化（課題#12 / `a48b647`）のうえ課題#27として再設計待ち。本ファイル後半を参照。
6. **API_BASE未設定**: バックエンドは未接続（>5,000字でもフロント処理）。2026-07-17 時点も `API_BASE = ""` のまま

### 実務判定

「揺れの気づき」用途なら現状でも可。Word校閲フロー（変更履歴・書式保持）には未対応のため、修正はWord側で手動が前提。優先度: 3→1→2。

## 高精度・安定化対応（2026-06-12 続き）

### タスクA: ファジー検出のノイズ除去（js/analyzer.js, 既存JSのみ）

- 全位置×全長の窓走査 → 文字種・句読点で区切ったセグメント連結のみを候補化（断片「業づく」等が原理的に消滅）。
- 包含関係（接頭/接尾/助詞付着）を除外、同字数の置換のみ照合、末尾1字ひらがな助詞を境界扱い。
- 結果：ノイズ7件→0、真の誤字（子とも/サーパ/基づつ）のみ検出。31k字47ms。
- 追加関数: \_charClass / \_segmentText / \_isParticle、fuzzyAnalyze 全面改訂。

> **注記（2026-07-17）**: 上記「ノイズ0」は限られたテスト文での結果であり、**一般の文章では再現しない**。
> 誤字を含まない教育書ふうの文章で13件の誤検知が出るうえ、`common` の数え方の不整合により
> 長音を含むカタカナ語の誤字を構造的に見逃す。詳細は本ファイル後半および課題#27。

### タスクB: 語境界の誤検知抑制（Kuromoji連携）

- analyzeGroup に boundarySet 引数追加（トークン境界に整合する一致のみ計上）。
- buildBoundarySet(text)：word_position からトークン境界集合を構築。
- worker ANALYZE に boundaryAware フラグ、app は \_kuromojiInitialized 時に付与＋init後 runCheck 再実行。
- 効果：「本州」内の「本」を除外（2→1）。ただし未知の固有名詞「子供会館」はKuromojiが子供|会館に分割するため対象外（限界）。

### 共通基盤の修正（先行）

- analyzeAsync(本番経路) が旧二重計上のままだった点を analyzeGroup 共有で解消。
- 同数時は辞書先頭（正規表記）を推奨する決定的タイブレークで結果を安定化。

## 置換機能・テスト環境（2026-06-17）

### 置換機能の実装（progress重大課題#2を解消）

- 課題: 「修正済みWord出力」が置換せず原文をdocx化するだけだった（replacementLog宣言のみ）。
- 対応: downloadCorrectedDocx を改修し、検出結果(\_lastResults)の各グループの非推奨表記を推奨表記へ一括置換して出力。
- replaceGroup(js/analyzer.js): プレースホルダ方式に修正。推奨表記を退避→非推奨語を長さ降順で置換→復元。「サーバ」が既存「サーバー」内を二重置換する不具合を解消。
- ボタン: id=exportDocxBtn、検出>0かつ本文ありで表示。出力後 replacementBadge に統一箇所数を表示。
- ボタン名: 「修正済みWordを出力」→「推奨表記に統一してWord出力」。
- キャッシュ破棄: APP_VERSION/index.html ?v= を 20260617 に更新。

### テスト環境

- neologdn 未インストールで pytest collection 失敗していた → インストールで解消（requirements.txt には既出）。backend/tests 12件パス。

---

## 2026-07-14 セッション

- **バグ修正**: 左カラムに右パネルと同じタブバーが重複し、`tabBtn-results`/`resultCount` が
  ID二重定義になっていた。`getElementById` が左の未使用要素を拾い、タブのアクティブ表示と
  「○件」バッジが更新されない不具合。重複タブバーを削除し、Betaバッジを右パネルへ移設。
  （JS未変更のため `?v=` の更新は不要）
- **デザイン統一**: `style.css` / `style.dist.css` 末尾にプレーンCSSで共通ブロックを追記
  （フォント実効スタック・`:focus-visible`・`prefers-reduced-motion`・ヘッダー色/フッター背景の統一）。
  CSSキャッシュ対策で index.html の stylesheet 参照に `?v=20260714` を付与。`theme-color` 追加。
- **SEO**: index.html がフロントマター無しの静的ファイルで description/OGP/canonical が欠落し
  sitemap にも載らなかったため、`layout: null` フロントマターを付与し description・robots・canonical・
  OGP一式・`twitter:card`・JSON-LD(WebApplication) を追加。`_config.yml` に `url`/`baseurl` と
  `jekyll-sitemap` プラグインを追加。

### Word/PDF 実用性改善

- **基準表記の固定**: 辞書グループ先頭を基準表記として扱うよう変更。従来の「最多出現を推奨」では、
  誤表記が多数派の文書で誤った統一先になっていた。基準外表記しか存在しない文書も指摘対象にした。
- **検出位置の一貫利用**: analyzer が occurrence（word/start/end）を返し、プレビューとWord置換は
  実際に数えた位置だけを使用。形態素境界で除外した語まで置換する不整合を解消した。
- **結果から原文へ移動**: 結果カード内の表記・件数をクリックすると、textarea の該当箇所を順番に選択。
  「表記ゆれ」と「基準外表記」をバッジで区別し、基準表記を明示した。
- **PDF文字復元**: `js/documentText.js` を追加。PDF.js の `TextItem.hasEOL`・座標・幅を使い、
  改行を保持しつつ、日本語断片は直結、欧文の離れた断片には空白を補う。ページ間は空行で分離。
- **入力状態の可視化**: ファイル名、PDFページ数、文字取得ページ数、抽出文字数を表示。
  文字を取得できないスキャンPDFにはOCRが必要であることを案内。
- **Word出力の限界を明示**: 出力は書式・画像・変更履歴を保持しない新規Wordである旨をボタンとREADMEに追記。
- **テスト**: Node標準テストを追加（基準表記、単独違反、包含語、位置連動置換、PDF復元の5件）。
  `npm test` は5件成功。初回のバックエンドpytestは実行環境に `pyahocorasick` / `neologdn` がなく収集失敗。
- **実画面検証**: ローカルサーバーはHTTP 200を確認したが、アプリ内ブラウザ隔離環境からホスト側
  localhostへ到達できず未実施。JS構文検査とフロント自動テストで代替。
- **調査**: PDF.js、Mammoth.js、kuromoji.js、textlint の公式リポジトリを比較。
  新規の大型依存は追加せず、導入済みPDF.jsの情報を活用する実装を採用。

### 構造化ルール基盤・安全な外部基準追加

- **批判的検証**: JTF第3.0版がCC BY 4.0であることは公式ページと原文で確認できた。一方、
  文化庁資料について資料固有のオープンライセンス表示を確認できなかったため、原文転載はせず、
  出典付きの事実記述・検出パターンだけを収録。文化庁パックは初期OFF・`fixMode:none` とした。
- **構造化ルール**: `id/type/preferred/variants/category/severity/fixMode/source` を必須化。
  `preferred/consistency/contextual/forbidden/pattern/spelling` を検証スクリプトと解析器で受理する。
  `recommended` は常にルールの `preferred`、原稿内最多表記は `observedMajority` として分離。
- **安全な置換**: Word一括置換は `fixMode:auto` の検出位置だけが対象。`confirm/none`、
  `consistency/contextual`、Sudachi同義語・正規化候補は置換しない。実行前に対象・対象外件数を確認表示。
- **旧辞書移行**: 現行デフォルト170群をcompanyパックへ移行し、未再監査ルールは一律`confirm`。
  旧カスタム`string[][]`も読み込み時に構造化して`confirm`に移行する。
- **意味語監査**: 「子ども/児童」「教師/先生/教員」「保育所/保育園」「諸感覚/五感」
  「見取り/評価/アセスメント」に加え、教育分野の同義とは限らない複数群を`contextual/none`へ移行。
- **パック**: company、jtf-3.0、bunka-official、consistency-onlyを独立ON/OFF可能にした。
  優先順位は custom > company > 外部基準（manifest順でJTF→文化庁） > consistency-only。
- **単一生成元**: `rules/packs/`を原本とし、`scripts/build-rules.mjs`からフロントとバックエンドへ
  同一データを生成。旧`backend/convert_dict.py`は削除。`validate-rules.mjs`とJSON Schemaを追加。
- **ライセンス**: `NOTICE`と`THIRD_PARTY_LICENSES`にJTFのCC BY 4.0帰属・加工表示、文化庁資料名・
  取得日・加工方針を追記。コードのMITと外部由来ルールデータの条件を分離し、package.jsonもMITへ統一。
- **検証**: ルール179件を検証・生成。フロント9テスト、バックエンド14テスト、JS/Python構文検査が成功。

#### 未解決事項

- JTFパックは機械判定が安全な少数ルールのみ。全項目の追加には例外条件の人手レビューが必要。
- 文化庁パック拡張前に、追加する各資料の最新利用条件を個別確認する。
- companyの旧ルールは`confirm`から開始しており、`auto`昇格には語境界・文脈・置換テストが必要。
- 同順位の外部パック同士はmanifest順で解決する。将来、競合内容をUIで可視化する余地がある。

## 2026-07-17 セッション

### リポジトリ整理（ブランチ・PR）

- **ブランチ削除**: リモート8本・ローカル6本を削除し、リモートは`main`のみに整理。
  削除前に全ブランチの差分を検証し、mainに未取り込みの固有変更が無いことを確認した。
  このリポジトリはsquashマージのため`git branch --no-merged`に大量のブランチが残るが、
  実体はmainが先行している。唯一mainに存在しない`backend/convert_dict.py`も、
  `1a94ab3`で意図的に削除済みであることを確認（本ファイル「単一生成元」項に記載のとおり）。
- **Dependabot PR統合**: #24（`@tailwindcss/cli`）と#25（`tailwindcss`）は片方ずつの更新のため、
  個別マージでは`@tailwindcss/cli`配下に`tailwindcss@4.2.3`が入れ子で残る。
  両方を同時に4.3.2へ上げてdedupeし、PR #26として統合・マージ。#24/#25はクローズ済み。

### style.dist.css のソース同期ずれを修正（PR #26）

- Tailwind 4.3.2 での再生成時に、**コミット済みの`style.dist.css`がソースに対して古い**ことが判明。
  以下は実際に使用されているのに生成物へ含まれておらず、本番でスタイルが当たっていなかった。
  - `text-yellow-800` / `border-yellow-200`（`js/app.js:235`）
  - `whitespace-nowrap`（`js/app.js:265`）、`text-left` / `-mx-1`（`js/app.js:250`）
  - `grid-cols-1`（`index.html:380`）
- 削除されたクラス（`.transition`、`.truncate`、`.mx-1`、`.text-4xl`等）はいずれも未使用と確認。
  `transition-colors`等の実使用バリアントは維持されている。
- **検証**: `npm test` 9件、`npm run validate:rules` 179ルール、ローカルサーバーでの表示確認。

### 課題#13（検出件数）の再現確認

- 再現せず。デバウンスより速い連続入力でレースを誘発しても`resultCount`は常に正確だった
  （`サーバ/サーバー`＋`ユーザ/ユーザー`→「2 件」、3グループ入力→「3 件」）。PR #11の修正が有効。

### ファジー検出を非表示化（課題#12 → `a48b647`）

- `tabBtn-fuzzy`に`hidden`を付与。実行導線がタブ内のボタンのみのため機能ごと停止する。
  既存tab-paneと同様`flex`を残して`hidden`を重ねており、再開時は`hidden`を外すだけでよい
  （生成CSSで`.hidden`は`.flex`より後に定義されるため打ち勝つ）。実装は`js/analyzer.js`に維持。
- 隠した機能を宣伝しないよう`index.html`のdescriptionとREADMEの機能一覧を実態に合わせた。
- 副次的にタブバーが1行に収まった（従来は「辞書設定」が2行目へ折り返していた）。

#### 再表示可否の実測（課題#27として記録）

「ある程度機能していれば再表示」の方針で精度を実測したが、**再表示できる水準になかった**。

- **誤検知**: 誤字を含まない教育書ふう文章（6行）で13件すべて誤検知
  （本時→本案、では/には→又は、対話→お話、整合→割合、育成→育む、き出→届出 等）。
  `き出`のような語断片が出る点は`js/analyzer.js:430`のdocstringの主張と矛盾する。
- **見逃し**: 意図的な誤字「サーハー」「コンヒューター」を両方とも検出できず（正解0件）。
- **原因**: `js/analyzer.js:482-490`の事前枝刈りが不整合。`common`はSetで重複排除した
  ユニーク文字数なのに、閾値は文字列長基準（`combined.length - maxDistance`）。
  長音「ー」等の重複文字を含む語はユニーク文字数が閾値に届かず**構造的に必ず枝刈りされる**。
  カタカナ語の大半が長音を含むため、最も有用なはずの領域が丸ごと機能していない。
- 枝刈りの修正自体は小さいが、直すと誤検知が表に出るため断片抑制と併せた再設計が必要。

#### キャッシュバスター（`f8d3e5a`）

- `style.dist.css`を2度変更したが`?v=20260714`のままで、既存訪問者に旧CSSが配信される
  状態だった。`20260717a`へ更新。CSS変更時は`index.html`の`?v=`更新を必ず伴わせること。

#### 未解決事項

- **`style.dist.css`の同期を保証するCIが無い**。`.github/`は`dependabot.yml`のみで、
  ワークフローが存在しないため、クラス追加時の再生成漏れを検出できない（今回の欠落の原因）。
  マークアップ変更時は`npm run build:css`を同一コミットに含めること。
  トリガを絞ったビルド検証CIの追加を検討中（Actions実行回数の節約方針との両立が前提）。
- 課題#27（ファジー検出の精度不足）は再設計待ち。非表示のまま維持する。
- 課題#15（JTF全ルール取り込み）は例外条件の人手レビューが必要で機械的に進められない。
  現在は機械判定が安全な3ルールのみ収録。ライセンス面の障壁はない。
- 課題#16（prh辞書）は 2026-08-19 に対応（下記）。

### 2026-08-19 prh (textlint-rule-prh) YAML 互換対応（課題#16）

- `js/prh.js` を追加。外部依存なしで prh 辞書の YAML 部分集合を解析し、
  `expected` / `pattern` / `patterns` / `options.wordBoundary` / `regexpMustEmpty` /
  `specs` を構造化ルールへ変換する。逆変換（prh YAML 書き出し）も同ファイル。
- `js/analyzer.js` に `mustEmpty`（prh の `regexpMustEmpty` 相当）を追加。
  指定キャプチャグループが空の一致だけを指摘する。
- `js/dictManager.js` に `importPRH()` / `exportPRH()` を追加。取り込みルールは
  カスタム辞書（最優先）へ入り、`fixMode: confirm`（安全側）で固定。
- UI（辞書設定 > 一括データ操作）に「prh YAML 読込 / 書き出し」を追加。
  `index.html` の `?v=` と `APP_VERSION` を `20260819a` へ更新。
- 実資産での確認: prh/rules `media/WEB+DB_PRESS.yml` は 1296 ルール中 1298 件へ変換
  （スキップ3件）、`media/techbooster.yml` は 54 件すべて変換。
- 判断: textlint 本体の Worker 実行はバンドラ導入が必要なため見送り、辞書互換に留める。
  詳細と対応表は `docs/prh-compat.md`。
- テスト: `tests/prh.test.js` を追加（全15件パス）。Chromium 実機で読込→解析→
  書き出しまで動作確認済み。

#### 未解決事項（prh）

- `expected` のみのルール（prh 側でパターンを自動生成するもの）は未対応。取り込み時に
  スキップ件数として通知する。
- `imports` の再帰読み込みは行わない（任意 URL を取得しない方針）。参照先は個別に読み込む。

## 関連

### 2026-10-08 pdf.js のバージョンずれ解消

- これまで `index.html` の CDN は 6.1.200、`package.json` は 6.3.289 でずれていた（Dependabot は `package.json` しか上げないため）。
  両方を 6.4.299 にそろえ、Dependabot の PR #41 を置き換えた。
- `npm run sync:pdfjs`（`scripts/sync-pdfjs.mjs`）を追加。`package.json` のバージョンを CDN・README・`cmaps/` へ反映する。
  ずれていると `tests/privacy.test.js` が落ちるので、今後の Dependabot PR は「CI が赤 → sync を実行してコミット」で気づける。
- 実機確認（Chromium、ローカルサーバー）: 埋め込みフォントなし・定義済み CMap（UniJIS-UTF16-H）の日本語 PDF から本文を抽出できた。
  本体・worker とも 6.4.299、コンソールエラーなし。`cmaps/` は 6.3.289 と 6.4.299 で差分なし。
- JS・CSS の中身は変えていないため `?v=` と `APP_VERSION` は据え置き。

### 2026-07-15 セキュリティ更新

- PDF.jsを脆弱性修正版の`pdfjs-dist 6.1.200`へ更新し、CDN・worker・npm依存を同一バージョンに固定。
- PDF解析時に`isEvalSupported: false`を指定し、多層防御を追加。
- `.claude/`をGit追跡対象から除外し、Dependabotの週次npm更新を追加。
- `npm audit`で既知の脆弱性0件を確認。

- 組織ハブ: https://edi-tool.github.io/ （`edi-tool/edi-tool.github.io` リポジトリ）
