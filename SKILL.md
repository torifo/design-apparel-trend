---
name: design-apparel-trend
description: "apparel / fashion brand landing-page design study — 'trend' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'trend'-style apparel / fashion brand site aesthetic. Glow in your own light. apparel / fashion brandの「trend」テーマLPのデザイン参照スキル。"
---

# design-apparel-trend

A landing-page **design study** for a fictional **trend**-theme apparel / fashion brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「trend」テーマのapparel / fashion brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'trend'-style apparel / fashion brand site — match its palette, typography and layout discipline.
- **JP:** 「trend」系のapparel / fashion brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, design tokens (`:root` custom properties in `<style>`) and vanilla JS (`<script>` at the end) / ページ全体。CSS の変数も JS もこの中
- `spec.md` — decisions and values (buttons, header, spacing, text colors) / 決めた値
- `DESIGN_LEARNINGS.md` — what to watch for next time / 次に作るときに効くこと
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | LUEUR |
| **Persona** | trend |
| **Live Site** | [design.apparel-trend.riumu.net](https://design.apparel-trend.riumu.net/) |
| **Custom Domain** | `design.apparel-trend.riumu.net` |

### Design Concept
- **Color**: Lavender mist × cherry blossom pink × champagne gold. Pale gold is for lines only and `--accent-deep` purple for large type; small text uses the darker `--gold-ink` / `--purple-ink`
- **Typography**: Cormorant Garamond (display) × Nunito (body), with Noto Serif JP / Noto Sans JP for Japanese
- **Aesthetic**: Parisian petit brand meets K-beauty editorial magazine
- **Buttons**: two type sizes (16px / 14px), one height (48px), one weight (700), one shape (pill). One filled primary per screen: a pale pink-to-lavender gradient with a 1px gold line
- **Header & menu**: 64px on phones, 74px from 761px up, logo in the center. On phones a menu button opens an arched `popover` with pale light spreading behind it
- **Signature motion**: the primary button stretches toward the pointer and springs back like jelly (modeled on "Jelly Cube" in UI Moments)
- **Photos**: garments that match each product name, in pale pink, lavender and white; the hero sits in an arched "mirror" window
- **UX**: Soft easing, film grain, a ribbon label on the arched window, a primary button that springs back like jelly

### 概要
| | |
|---|---|
| **ブランド** | LUEUR（ルアー） |
| **ペルソナ** | trend |
| **公開URL** | [design.apparel-trend.riumu.net](https://design.apparel-trend.riumu.net/) |
| **独自ドメイン** | `design.apparel-trend.riumu.net` |

### デザインコンセプト
- **カラー**: ラベンダー霞 × 桜ピンク × シャンパンゴールド。淡い金は線と飾りだけ、`--accent-deep` の紫は大きな文字だけ。小さな文字は濃い `--gold-ink`・`--purple-ink`
- **フォント**: Cormorant Garamond（見出し）× Nunito（本文）。日本語は Noto Serif JP・Noto Sans JP
- **世界観**: パリのプチブランド × K-beauty雑誌
- **ボタン**: 文字は 16px と 14px の 2 つ、高さ 48px・太さ 700・ピル型は共通。塗りの主ボタンは 1 画面に 1 つで、淡いピンクからラベンダーへの塗りにゴールドの 1px 線
- **頭の帯とメニュー**: スマホ 64px・761px 以上 74px、ロゴは中央。スマホは「メニュー」ボタンで、丸い窓の形の `popover` が後ろににじむ光と一緒に開く
- **その店らしい動き**: 主ボタンがポインターや指のほうへ伸び、離すとぷるんと戻る（手本は UI Moments の「Jelly Cube」）
- **写真**: 商品名と合う服の写真を、淡いピンク・ラベンダー・白でそろえる。ヒーローは「鏡」に見立てた丸い窓に入れる
- **UX**: 甘いイージング、フィルム質感、丸い窓にまたがるリボンの札、ぷるんと戻る主ボタン

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the `:root` custom properties in `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, photos and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **文字の色 / Text color**: 淡い金は文字には薄すぎるので、線と飾りだけ。`--accent-deep` の紫は 24px 以上の文字だけ。小さな文字は `-ink` の付いた濃い色にする。 / Pale gold is too light for text, so keep it to lines and decoration; use `--accent-deep` purple at 24px or more, and the `-ink` pair for small text.
- **丸い窓 / Arched window**: 札や縦書きを丸みの中に置くと端が切れる。札は上端にまたがせ、縦書きは丸みがゆるむ高さから始める。 / Labels placed inside the curve get clipped; let them straddle the top edge.
- **商品の並び / Product grid**: スマホは商品名の下に値段を積む。広い画面は大きさと高さをずらし、1 点だけ右端の線にそろえる。 / On phones stack the price under the name; on wide screens stagger the cards and anchor one to the right margin.
- **見出しの折れ / Line breaks**: 語のまとまりを `.ph` で包み、1〜2 文字だけを次の行に残さない。 / Wrap phrases in `.ph` so a heading never ends with one or two stray characters.
- **動き / Motion**: 「ぷるん」は主ボタンだけ。メニューは光→面→文字の順に開く。入りの画面は 1 秒で消し、写真や字体を待たせない。 / Keep the spring on the primary button only; open the menu as light, panel, links; end the intro in one second without waiting for photos or fonts.
- **写真 / Photos**: 商品名と中身が合うものだけを、目で見て選ぶ。合うものが無ければ、地の色や線画で組む。 / Use only photos you have looked at and that show the named garment; if none fits, use color and line art instead.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
