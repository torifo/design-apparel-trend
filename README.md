[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# LUEUR — design-apparel-trend

> **"Glow in your own light"**

A design study exploring a fictional youth apparel brand tailored to the **trend persona** — SNS-driven, K-beauty-influenced, Y2K aesthetic, targeting Japanese women aged 20–23.

LUEUR is a fictional brand created for this design study. It is not a real brand, store, or product.

## Overview

| | |
|---|---|
| **Brand** | LUEUR |
| **Persona** | trend |
| **Live Site** | [design.apparel-trend.riumu.net](https://design.apparel-trend.riumu.net/) |
| **Custom Domain** | `design.apparel-trend.riumu.net` |

## Design Concept

- **Color**: Lavender mist × cherry blossom pink × champagne gold
- **Typography**: Cormorant Garamond (display) × Nunito (body)
- **Aesthetic**: Parisian petit brand meets K-beauty editorial magazine
- **UX**: Soft easing, film grain, a ribbon label on the arched window, a primary button that springs back like jelly

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-apparel-trend
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-apparel-trend
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-apparel-trend`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

This repository is one of four design studies under the **apparel persona series**:

| Persona | Brand | Repo |
|---------|-------|------|
| trend | LUEUR | [design-apparel-trend](https://github.com/torifo/design-apparel-trend) |
| street | ARCH | [design-apparel-street](https://github.com/torifo/design-apparel-street) |
| vintage | FRAY | [design-apparel-vintage](https://github.com/torifo/design-apparel-vintage) |
| minimal | FORM | [design-apparel-minimal](https://github.com/torifo/design-apparel-minimal) |

---

<a id="japanese"></a>

# LUEUR — design-apparel-trend（日本語）

> **「自分だけの光で輝く」**

若者向けアパレルショップのデザイン研究。**trendペルソナ**（SNS主導・K-beauty影響・Y2Kテイスト・20〜23歳女性）に特化した架空ブランドのサイトです。

LUEURは、このデザイン研究のために作成した架空ブランドです。実在のブランド、店舗、商品ではありません。

## 概要

| | |
|---|---|
| **ブランド** | LUEUR（ルアー） |
| **ペルソナ** | trend |
| **公開URL** | [design.apparel-trend.riumu.net](https://design.apparel-trend.riumu.net/) |
| **独自ドメイン** | `design.apparel-trend.riumu.net` |

## デザインコンセプト

- **カラー**: ラベンダー霞 × 桜ピンク × シャンパンゴールド
- **フォント**: Cormorant Garamond（見出し）× Nunito（本文）
- **世界観**: パリのプチブランド × K-beauty雑誌
- **UX**: 甘いイージング、フィルム質感、丸い窓にまたがるリボンの札、ぷるんと戻る主ボタン

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN、ビルド不要でGitHub Pages対応

## シリーズ

このリポジトリはアパレル・ペルソナシリーズ4作のうちの1つです。  
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
