# LUEUR — design-apparel-trend Spec

**Status:** Approved  
**Author:** torifo  
**Created:** 2026-05-18  
**Updated:** 2026-12-23

---

## 1. Overview

### Problem Statement
ファッション好きの若い女性（20–23歳）は、ZOZOTOWNのような大型ECでは「発見感」を得られず、SNS経由で見つけたブランドを調べようとしてもウェブサイトのデザインがペルソナのテイストと乖離しており、ブランドへの共感が生まれないまま離脱している。

### Goal
K-beauty・Y2K・ガーリー編集誌の美学を体現した架空ブランド「LUEUR」のランディングページを実装し、デザイン研究として公開する。ペルソナ（trend）が「このブランドのものが欲しい」と感じるビジュアル言語を検証する。

### Non-Goals
- 実際のカート・決済機能
- CMS・データベース連携
- ユーザー認証
- 多言語対応（日本語のみで可）

### Background
- GitHub Pages（静的ホスティング）で公開
- LUEURは本デザイン研究のために作成した架空ブランドであり、実在のブランド・店舗・商品ではない
- `design-apparel-trend` リポジトリ、`design.apparel-trend.riumu.net` への独自ドメイン割り当てを将来予定
- 同シリーズ4作のうちの1作（street・vintage・minimalと対比させる設計）

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | trend（20–23歳女性） | 一目でブランドの世界観を感じたい | 「私のためのブランド」と即座に判断できる |
| US-02 | trend | 新着商品を気軽にブラウズしたい | 欲しいものが見つかったときすぐ反応できる |
| US-03 | trend | ブランドのストーリーに共感したい | 購入に踏み切る感情的根拠を得る |
| US-04 | trend | スマートフォンで快適に閲覧したい | TikTok→ブラウザ遷移後も離脱せず読める |

### Acceptance Criteria (EARS notation)

**US-01: ファーストビューでの世界観提示**
- WHEN ページを開いた THEN 入りの画面（ロゴ+バー）が、写真や字体の読み込みを待たずに1秒で消え、ヒーローセクションが見える
- WHEN ヒーローが表示された THEN ラベンダー/ピンク/ゴールドのカラーパレット・Cormorant Garamondフォントが視認できる
- WHEN ユーザーがヒーローを見た THEN ブランド名「LUEUR」とタグライン「Glow in your own light」が読める

**US-02: 商品ブラウズ**
- WHEN ユーザーが商品カードにホバーした THEN 画像が緩やかにズーム（scale 1.06）しピンクのオーバーレイが現れる
- WHEN ユーザーがスクロールして商品グリッドに達した THEN カードが順番にフェードイン（stagger 80ms）する
- WHEN モバイルで閲覧した THEN 商品グリッドは2カラムで、商品名の下に値段が折れずに並ぶ

**US-03: ブランドストーリー**
- WHEN ユーザーがブランドストーリーセクションに到達した THEN 写真とテキストが左右に（スマホでは上下に）並び、見出しの上に短いゴールドの線が出る
- WHEN ユーザーが読んだ THEN ブランドの思想（2〜3段落）が読める

**US-04: モバイル対応**
- WHEN 360px幅のデバイスで閲覧した THEN 全セクションが横スクロールなしで表示され、文字が切れない
- WHEN 360×740の画面で開いた THEN 主ボタンまでが最初の画面に入る
- WHEN ユーザーがナビゲーションリンクをタップした THEN 対象セクションへスムーズスクロールする

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | ページロードアニメーション（ロゴ+プログレスバー） | P0 | CSSだけで動き、1秒で消える。動きを減らす設定では出さない |
| FR-02 | フルスクリーンヒーローセクション（写真+タイポグラフィ+CTA） | P0 | Unsplashの写真 |
| FR-03 | 商品グリッド（4商品、不規則配置） | P0 | 非対称レイアウト |
| FR-04 | マーキーテキスト（無限ループ） | P1 | ホバーで一時停止 |
| FR-05 | ブランドストーリーセクション | P1 | 写真+テキスト2段組 |
| FR-06 | カテゴリセクション（2カラム大判） | P1 | TOPS / DRESSES。押すと新着の合う商品へ移る |
| FR-07 | フッター（ニュースレター欄） | P2 | どこにも送らない。押すと、架空のブランドでメールが届かないことを伝える |
| FR-08 | スクロールリビールアニメーション | P1 | IntersectionObserver |
| FR-09 | ナビゲーション（ロゴ中央、スクロールで背景変化） | P0 | 760px以下は「メニュー」ボタンで開く |
| FR-10 | フィルムグレイン固定オーバーレイ | P1 | opacity 0.035 |
| FR-11 | モバイルファースト対応（360px基準） | P0 | |

---

## 4. Architecture

### Page Structure

```
index.html
├── <div class="loader">          # ロゴ + プログレスバー
├── <header>                      # 中央ロゴ、左右リンク（スマホはボタンで開くメニュー）
├── <section class="hero">        # 丸い窓の写真 + タイポグラフィ + 主ボタン
├── <section id="arrivals">       # 商品グリッド（4枚）
├── <div class="marquee">         # 無限スクロールテキスト
├── <section class="story">       # ブランドストーリー（写真+テキスト）
├── <section id="categories">     # 2カラムカテゴリ
└── <footer>                      # ニュースレター
```

### Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| Loader | 初回ロードのブランディング演出。1秒で消え、中身の表示を待たせない |
| Hero | ファーストインプレッション。写真+大型セリフ体+CTA |
| Arrivals grid | 商品4枚を非対称配置。ホバーエフェクト付き |
| Marquee | エネルギー補給。ブランドキーワードを流す |
| Story | テキストで共感を育てる。写真は感情的な補助 |
| Categories | 次のアクション誘導（TOPS / DRESSES） |
| Footer | サイト終端処理 + ニュースレター UI |

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected alternatives |
|----------|--------|-----------|----------------------|
| テーマ | ライトモード（ラベンダー霞） | trendペルソナはパステル・明るい画面を好む | ダークモード（ARCHと被る） |
| Display font | Cormorant Garamond | フランス的エレガンスでガーリーを格上げ | Playfair（vintageに割当済）、Lora（地味） |
| Body font | Nunito | 丸みで親しみやすく、モバイル可読性高い | DM Sans（coldすぎる）、Poppins（汎用すぎる） |
| グリッド | 不規則（雑誌的）。4点目は右端の線にそろえる | 「発見感」を演出。整列は単調に見える。端を1か所そろえると、余白が抜けに見えない | 厳格グリッド（FORMに割当済） |
| カーソル | カスタム（小円） | ガーリーな世界観強化 | デフォルト（体験が弱い） |
| Grain | あり（淡く） | フィルム質感でY2K感を出す | なし（ARCHほど主張しない） |
| Hero photo shape | 上端を完全な半円ドーム（border-radius: 50% 50% 6px 6px）。「鏡 / リボン / 光沢」の札は、窓の上端にまたがせる | 直線残りのない clean な円ドームで装飾性を強める。札を窓の中に置くと、丸みで両端が切れる | 部分円（34% 34%）は直線が残り中途半端に見える |
| 写真 | 商品名・見出しと中身が合うものだけ。淡いピンク・ラベンダー・白でそろえる | 服の店として読め、地の色ともなじむ | 番号で引く見本写真（風景や動物が出て、商品名と合わない） |

---

## 5. Design System

### Color Palette
```css
--bg:           #FAF7FF;   /* ラベンダー霞 */
--bg-sub:       #F3EEF8;   /* 薄パープル */
--bg-card:      #FFFFFF;
--fg:           #1A1520;   /* ディープパープル黒 */
--fg-muted:     #655973;   /* ミュートモーブ（補足の文字） */
--border:       #E8E0F0;
--accent:       #E8C4D4;   /* 桜ピンク */
--accent-gold:  #C9A84C;   /* シャンパンゴールド（線・飾りだけ） */
--gold-ink:     #7D6626;   /* 同じ色相の濃い金（小見出しの文字） */
--accent-deep:  #7B5EA7;   /* ラベンダーディープ（大きな文字） */
--purple-ink:   #604884;   /* 同じ色相の濃い紫（ボタン・ナビの文字） */
```

### Typography
```css
--font-display: 'Cormorant Garamond', 'Noto Serif JP', serif;
--font-body:    'Nunito', 'Noto Sans JP', sans-serif;
```
- Google Fonts CDN から読み込み（返事を待たずに画面を出し、届いたら差し替える）
- 読み込む太さ：Cormorant Garamond 500・600・700、Nunito 400・700、Noto Serif JP 600、Noto Sans JP 400・700
- Display: 見出し・ロゴ・大型テキスト
- Body: 本文・UI テキスト

### Spacing & Motion
```css
--ease: cubic-bezier(0.25, 0.46, 0.45, 0.94);  /* 甘いイーズアウト */
/* fadeUp: 0.7s, stagger 80ms per card */
/* 触ったときの動き: 200〜350ms、押したとき 60ms で scale .97 */
```

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタンの大きさ | 標準＝文字16px（最初の画面の主ボタン）、小＝文字14px。どちらも高さ48px・太さ700・角丸999px |
| 主ボタン | 淡いピンクからラベンダーへの塗り＋ゴールドの1px線。1画面に1つ。ほかのボタンは白地に線だけ |
| 頭の帯 | 高さ64px（761px以上は74px）。「メニュー」・ロゴ・Cartを1行に収める。`scroll-padding-top` は帯の高さ＋8px |
| スマホのメニュー | `popover`。丸い窓の形の白い面と、その後ろに広がる淡い光。光→面→文字の順に出す。1行の高さ56px |
| 節の間隔 | `--gap-y`：64px（761px以上は112px） |
| 左右の余白 | `--gutter`：画面幅の4%（19〜64px）。帯・見出し・商品・フッターの左端を同じ線にそろえる。中身の幅は1440pxまで |
| 文字の色 | 本文 `--fg`、補足 `--fg-muted`、小見出し `--gold-ink`、ボタンとナビ `--purple-ink`。`--accent-gold` は線と飾りだけ、`--accent-deep` は24px以上の文字だけに使う |
| その店らしい動き | 主ボタンの「ぷるん」。ポインターや指のほうへ伸び、離すと少し行き過ぎてから戻る（0.6秒）。手本はUI Moments「Jelly Cube」 |

---

## 9. Testing Strategy (Visual QA)

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | ヒーロー全幅表示、商品4点の不規則な並びと右端の線 |
| Mobile (360px) | 横スクロールなし、商品2カラム、値段が切れない、タップターゲット44px以上 |
| アニメーション | ローダー1秒完了、スクロールリビール、マーキー停止、動きを減らす設定 |
| ホバー | 商品カードズーム、カーソル変化 |
| フォント読み込み | Cormorant Garamond・Nunito 正常適用確認 |

---

## 10. Implementation Notes

- **画像**: Unsplash の写真を `w`・`h` で切り出し、`srcset` で表示の大きさに合わせる。最初の写真だけ先に、ほかは近づいてから読む。CSS で `filter: saturate(.86) brightness(1.04)` 前後をかけて色をそろえる
- **Grain**: SVG `feTurbulence` を `position:fixed` の疑似要素で実装、`opacity:0.035`。420px のタイルで繰り返し、画面いっぱいには描かない
- **マーキー**: コンテンツを2セット複製し `translateX(-50%)` アニメーションで無限ループ
- **スクロールリビール**: `IntersectionObserver` で `.reveal` クラスに `.in` を付与。隠すのは JS が動いたときだけ（`html.js`）。上側の余白を大きく取り、一気に下へ飛んでも通り過ぎた分を必ず出す
- **ローダー**: CSS アニメーションだけで消す。`load` を待つと、写真が 1 枚返らないだけで中身が出なくなる
- **ナビ中央ロゴ**: `position:absolute; left:50%; translate:-50%` で実現。リンクの列は 1 つだけ書き、広い画面では最後の項目を右へ寄せる

---

## 11. Open Questions

| # | Question | Owner | Due | Status |
|---|----------|-------|-----|--------|
| 1 | カスタムカーソルのデザイン（円 or ハート）どちらが良いか | torifo | 実装時 | Open |
| 2 | Editorial Stripセクション（横スクロールコーデ）は実装するか | torifo | 実装時 | Open |
| 3 | `design.apparel-trend.riumu.net` のDNS設定タイミング | torifo | 後日 | Open |

---

## References

- [spec.md（ナビゲーター）](../spec.md)
- [ARCH spec（street）](../street/spec.md)
- Competitor: [Heather](https://cc-heather.com), [jouetie](https://jouetie.com)
- Font: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond), [Nunito](https://fonts.google.com/specimen/Nunito)
