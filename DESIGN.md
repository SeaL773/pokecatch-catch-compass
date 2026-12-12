---
name: PokeCatch Tools
description: A floating companion panel for Poke'Catch that speaks the game's own picture language, says what the tools are doing and what comes next, and puts every lookup one or two steps away.
colors:
  night-ground: "#0e121c"
  header-band: "#121726"
  card: "#161b29"
  sub-card: "#1e2436"
  popover: "#20263a"
  hairline: "#262d44"
  hairline-strong: "#363f5f"
  card-rim: "rgba(255,255,255,.04)"
  neutral-pill: "rgba(255,255,255,.07)"
  text: "#eef1f8"
  text-soft: "#c9cfe2"
  text-dim: "#9aa4bc"
  text-faint: "#737e9b"
  coin-gold: "#f6c445"
  coin-gold-light: "#ffd978"
  gold-ink: "#1a1405"
  gold-wash: "rgba(246,196,69,.12)"
  gold-edge: "rgba(246,196,69,.55)"
  gold-chosen-fill: "rgba(246,196,69,.07)"
  gold-chosen-edge: "rgba(246,196,69,.7)"
  gold-focus-halo: "rgba(246,196,69,.14)"
  gold-hit: "rgba(246,196,69,.3)"
  go-green: "#56d27a"
  go-wash: "rgba(86,210,122,.14)"
  shiny-amber: "#ffb648"
  shiny-wash: "rgba(255,182,72,.16)"
  shiny-tint: "rgba(255,182,72,.12)"
  alarm-red: "#ff7b7b"
  alarm-wash: "rgba(255,123,123,.14)"
  route-catchable: "#2e375a"
  jackpot-red: "#ff5d5d"
  bar-plate: "#e8ecf8"
  bar-ink: "#151a28"
  rare-violet: "#c084fc"
  scarce-pink: "#f9a8d4"
  form-sky: "#7dd3fc"
typography:
  panel-title:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "13.5px"
    fontWeight: 700
    lineHeight: 1.45
  headline:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "14px"
    fontWeight: 700
    lineHeight: 1.45
  title:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "13px"
    fontWeight: 600
    lineHeight: 1.45
  body:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.45
  body-small:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "12.5px"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.45
  tab-label:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "11.5px"
    fontWeight: 500
    lineHeight: 1.1
  meta:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "11.5px"
    fontWeight: 400
    lineHeight: 1.45
  caption:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.45
  badge:
    fontFamily: "system-ui, \"PingFang SC\", \"Microsoft YaHei\", sans-serif"
    fontSize: "10.5px"
    fontWeight: 700
    lineHeight: 1
  corner-badge:
    fontFamily: "system-ui, sans-serif"
    fontSize: "9.5px"
    fontWeight: 700
    lineHeight: "13px"
  figure-hero:
    fontFamily: "\"Jersey 10\", system-ui"
    fontSize: "44px"
    fontWeight: 400
    lineHeight: 0.8
    letterSpacing: "0.5px"
  figure-large:
    fontFamily: "\"Jersey 10\", system-ui"
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1
  figure-medium:
    fontFamily: "\"Jersey 10\", system-ui"
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1
  figure-small:
    fontFamily: "\"Jersey 10\", system-ui"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1
  figure-denominator:
    fontFamily: "\"Jersey 10\", system-ui"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1
  figure-tick:
    fontFamily: "\"Jersey 10\", system-ui"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1
rounded:
  tick: "2px"
  plate: "3px"
  corner-badge: "4px"
  cell: "5px"
  segment: "7px"
  control: "8px"
  button: "9px"
  sub-card: "10px"
  card: "12px"
  panel: "14px"
  sheet: "16px"
  pill: "999px"
  round: "50%"
spacing:
  2xs: "2px"
  xs: "4px"
  sm: "6px"
  md: "8px"
  lg: "10px"
  xl: "12px"
  2xl: "16px"
components:
  panel:
    backgroundColor: "{colors.night-ground}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.panel}"
    width: "400px"
    height: "600px"
  header:
    backgroundColor: "{colors.header-band}"
    textColor: "{colors.text}"
    typography: "{typography.panel-title}"
    padding: "0 6px 0 10px"
    height: "44px"
  status-bar:
    backgroundColor: "{colors.card}"
    textColor: "{colors.text}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: "6px 6px 6px 8px"
  tab:
    backgroundColor: "transparent"
    textColor: "{colors.text-dim}"
    typography: "{typography.tab-label}"
    rounded: "{rounded.sub-card}"
    height: "58px"
  tab-hover:
    backgroundColor: "{colors.card-rim}"
    textColor: "{colors.text}"
  tab-selected:
    backgroundColor: "{colors.gold-wash}"
    textColor: "{colors.coin-gold}"
  queue-badge:
    backgroundColor: "{colors.coin-gold}"
    textColor: "{colors.gold-ink}"
    rounded: "{rounded.pill}"
    padding: "0 4px"
    height: "16px"
  card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
    padding: "12px"
  card-label:
    textColor: "{colors.text-dim}"
    typography: "{typography.label}"
    height: "22px"
  sub-card:
    backgroundColor: "{colors.sub-card}"
    textColor: "{colors.text}"
    typography: "{typography.title}"
    rounded: "{rounded.sub-card}"
    padding: "4px 6px 4px 2px"
    height: "48px"
  sub-card-chosen:
    backgroundColor: "{colors.gold-chosen-fill}"
  button:
    backgroundColor: "{colors.card}"
    textColor: "{colors.text}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "0 10px"
    height: "32px"
  button-active:
    backgroundColor: "{colors.sub-card}"
  button-in-queue:
    backgroundColor: "{colors.card}"
    textColor: "{colors.coin-gold}"
  dex-link:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.button}"
    size: "32px"
  icon-button:
    backgroundColor: "transparent"
    textColor: "{colors.text-dim}"
    rounded: "{rounded.control}"
    size: "32px"
  icon-button-hover:
    backgroundColor: "{colors.sub-card}"
    textColor: "{colors.text}"
  segmented:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.sub-card}"
    padding: "3px"
  segmented-option:
    backgroundColor: "transparent"
    textColor: "{colors.text-dim}"
    typography: "{typography.label}"
    rounded: "{rounded.segment}"
    padding: "0 12px"
    height: "28px"
  segmented-option-selected:
    backgroundColor: "{colors.coin-gold}"
    textColor: "{colors.gold-ink}"
  mode-off-selected:
    backgroundColor: "{colors.sub-card}"
    textColor: "{colors.text}"
  mode-paused-selected:
    backgroundColor: "{colors.shiny-tint}"
    textColor: "{colors.shiny-amber}"
  switch-row:
    backgroundColor: "{colors.sub-card}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.sub-card}"
    padding: "6px 10px 6px 12px"
    height: "42px"
  switch-row-on:
    backgroundColor: "rgba(246,196,69,.08)"
  pill:
    backgroundColor: "{colors.neutral-pill}"
    textColor: "{colors.text-dim}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: "0 8px"
    height: "20px"
  pill-good:
    backgroundColor: "{colors.go-wash}"
    textColor: "{colors.go-green}"
  pill-shiny:
    backgroundColor: "{colors.shiny-wash}"
    textColor: "{colors.shiny-amber}"
  pill-bad:
    backgroundColor: "{colors.alarm-wash}"
    textColor: "{colors.alarm-red}"
  search:
    backgroundColor: "{colors.card}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.sub-card}"
    padding: "0 12px"
    height: "34px"
  mon-tile:
    backgroundColor: "{colors.sub-card}"
    rounded: "{rounded.sub-card}"
    height: "42px"
  route-cell:
    backgroundColor: "{colors.sub-card}"
    rounded: "{rounded.cell}"
    height: "22px"
  route-cell-catchable:
    backgroundColor: "{colors.route-catchable}"
  route-cell-hit:
    backgroundColor: "{colors.gold-hit}"
  slot-card:
    backgroundColor: "{colors.sub-card}"
    textColor: "{colors.text}"
    rounded: "{rounded.sub-card}"
    padding: "10px"
  bar-plate:
    backgroundColor: "{colors.bar-plate}"
    textColor: "{colors.bar-ink}"
    rounded: "{rounded.plate}"
    padding: "2px 4px"
  popover:
    backgroundColor: "{colors.popover}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
    padding: "12px"
    width: "270px"
  tip:
    backgroundColor: "{colors.popover}"
    textColor: "{colors.text-soft}"
    typography: "{typography.body-small}"
    rounded: "{rounded.card}"
    padding: "10px 12px"
    width: "300px"
---

# Design System: PokeCatch Tools

## Overview

**Creative North Star: "The Trainer's Satchel"**

The panel is a satchel the player carries beside the game: a dark, padded case of cards, each holding the game's own things. Sprites, item, berry, ball and badge icons, trainer sprites and the slot machine's symbols are the picture language, and the panel's job is to arrange them so the answer reads at a glance. Where a game icon says it faster than a word, show the icon and keep the word in its tooltip. The figures that are the answer (309/721, 1/34, 5,594, a slot's spins) are set in the game's pixel font, Jersey 10, so the numbers feel like part of the game rather than a spreadsheet beside it.

The shell reads top-down: a header band with the toolbox emblem, a status bar that says what runs now and what comes next with Pause or Resume beside it, and seven pixel-icon tabs, the Hunt tab carrying the queue count as a gold badge. Under the tabs, content sits in cards on a night-blue ground, and each card's entries are raised sub-cards one step lighter. Gold marks what is chosen, targeted or in the queue; green, amber and red speak for running, shiny or paused, and stop.

A text-only, flat, neutral redesign was built and rejected by the owner as too rigid (太死板); it is an anti-reference.

**Key Characteristics:**
- The game's pixel art is the picture language: 32 px pixel icons on the tabs, sprites in every row and tile, item and berry icons in place of words.
- Two families: system UI for words, the game's pixel font Jersey 10 for the figures that are the answer.
- Layered cards: night ground, cards with a faint white rim, raised sub-cards one step lighter.
- One gold for chosen, targeted, queued and the progress fill; three signal colours for state.
- Soft rounded geometry stepping down from a 14 px panel to 5 px route cells.
- Quiet motion: 150 ms colour and border changes, a 200 ms toast and phone sheet, none under reduced motion.

## Colors

A night-blue stack lit by coin gold, with the game's own colours carried in by its pictures.

### Primary
- **Coin Gold** (#f6c445): the selected segment, a target tile's border, the queue badge, an in-queue button's text, focus outlines, emphasised figures in summaries (a slot card's multiplier, the steps left to a target), progress fills (blending to **Coin Gold Light**, #ffd978). Text on a gold fill is **Gold Ink** (#1a1405).
- **Gold Wash** (rgba(246,196,69,.12)): the selected tab, help-button hover, the update chip.
- **Gold Edge** (rgba(246,196,69,.55)): a switch row or filter that is on, a chosen berry.
- **Gold Chosen** (fill rgba(246,196,69,.07), edge rgba(246,196,69,.7)): the queue entry being hunted, the chosen shiny candidate, the next Underground dig.
- **Gold Hit** (rgba(246,196,69,.3)): route steps that hold a target. **Gold Focus Halo** (rgba(246,196,69,.14)): the 3 px halo around a focused search or select.

### Signal
- **Go Green** (#56d27a) on **Go Wash** (rgba(86,210,122,.14)): running (with a soft glow on the status dot), catchable here, a new Pokémon in this chapter, the replay step's underline, done.
- **Shiny Amber** (#ffb648) on **Shiny Wash** (rgba(255,182,72,.16)): shiny things, and waiting or paused: the waiting status dot and next-move line, and the paused mode, which sits on **Shiny Tint** (rgba(255,182,72,.12)) with a 1 px amber inset ring.
- **Alarm Red** (#ff7b7b) on **Alarm Wash** (rgba(255,123,123,.14)): stopped, a battle that is lost, the remove button's hover.

### Game symbols and categories
- **Jackpot Red** (#ff5d5d): the 777 on slot symbol cards. **BAR Plate** (#e8ecf8) with **BAR Ink** (#151a28): the BAR symbol, as the machine shows it.
- **Route Catchable** (#2e375a): route steps where a wanted Pokémon can appear.
- **Rare Violet** (#c084fc), **Scarce Pink** (#f9a8d4), **Form Sky** (#7dd3fc): rarity and form badges on Pokédex entries, each on an edge of its own hue.

### Neutral
- **Night Ground** (#0e121c): the panel body and the off switch track.
- **Header Band** (#121726): header, status strip and tab bar, one band across the top.
- **Card** (#161b29): cards, the status bar, inputs and buttons.
- **Sub-card** (#1e2436): rows, tiles, route cells, switch rows, slot cards; also the hover fill of icon buttons.
- **Popover** (#20263a): settings and help tips.
- **Hairline** (#262d44) and **Hairline Strong** (#363f5f): dividers and control edges; the panel border and hover edges.
- **Card Rim** (rgba(255,255,255,.04)): the 1 px rim on cards and the status bar, and the faint hover tint on tabs and the status text. **Neutral Pill** (rgba(255,255,255,.07)): plain pills.
- **Text** (#eef1f8), **Text Soft** (#c9cfe2), **Text Dim** (#9aa4bc), **Text Faint** (#737e9b): values, running prose, labels and metadata, numbers and hints.

### Named Rules
**The Gold Means Chosen Rule.** Coin Gold marks what the player has chosen, targeted or queued, and what is in focus; it is never decoration.

**The Three Signals Rule.** Green is running, catchable or new; amber is shiny, waiting or paused; red is stopped or lost.

## Typography

**UI Font:** system-ui, "PingFang SC", "Microsoft YaHei", sans-serif, so Chinese and English share the platform's metrics.
**Figure Font:** "Jersey 10", the game's own pixel face, with system-ui behind it; the script relies on the game page to load it.

### Hierarchy
- **Panel Title** (700, 13.5px): the panel's name in the header.
- **Headline** (700, 14px): the chapter name over the route.
- **Title** (600, 13px): the status bar's state, row names, values in key-value lines.
- **Body** (400, 13px, 1.45): the panel's base text, inputs, switch rows.
- **Body Small** (400, 12.5px): key-value lines, empty states, settings rows, help tips (line height 1.55).
- **Label** (600, 12px): card titles in Text Dim, buttons, segmented options.
- **Tab Label** (500, 11.5px, 1.1): tab names under their icons, in both languages.
- **Meta** (400, 11.5px): the second line of a row, the status bar's next-move line, notes.
- **Caption** (400, 11px): small print under figures, slot costs and footers, pills (at 600).
- **Badge** (700, 10.5px): rarity badges and counts in chips; the queue badge sets it at 600 on a 16 px line.
- **Corner Badge** (700, 9.5px, 13px line): levels and ranks pinned to a sprite's corner.
- **Figure Hero** (Jersey 10, 44px, 0.8, 0.5px tracking): the one answer a view exists for, such as battles until the next wild shiny.
- **Figure Large** (Jersey 10, 24px): the step count, a slot card's multiplier, egg odds; its denominator follows at **Figure Denominator** (16px) in Text Faint.
- **Figure Medium** (Jersey 10, 20px): drop tiles, spins to a jackpot, a battle's win odds.
- **Figure Small** (Jersey 10, 18px): number inputs, the 777 symbol, the phone's slot table.
- **Figure Tick** (Jersey 10, 13px): step numbers under the route.

Weights run 400 for reading, 500 for tab names and numbers in metadata, 600 for labels and names, 700 for headings and badges; 800 belongs to the BAR plate alone, copying the machine's symbol.

### Named Rules
**The Pixel Figure Rule.** A count, step, odds or spin total that is the answer is set in Jersey 10; words, labels and running text stay in the UI font.

## Layout

A floating panel, 400 × 600 px on desktop, docked 76 px from the right and bottom and never taller than the viewport less 96 px; it drags by its header and resizes by a handle on its bottom edge. Under 640 px (the game's own breakpoint) it becomes a bottom sheet 8 px from each side and above the game's bottom bar, 62 % of the viewport tall, expandable to full height with a grab bar.

The top band is one surface in Header Band: a 44 px header (38 px on phones), the status bar inset 8 px, and the seven tabs in an equal grid with 4 px gaps and 8 px insets, closed by a hairline. Tabs stand 58 px tall with the icon over the label; on phones they shrink to 44 px, show icons only, and the open tab widens to 2.5 shares to show its name. Below, a scrolling body padded 10 px (4 px on the scrollbar side, with a stable gutter) stacks cards 10 px apart.

Cards pad 12 px (10 px on phones); a card title sits 10 px above its content. Rows inside a card are sub-cards stacked 6 px apart: a 22 px drag grip, a 36 px sprite, the text, then actions, at least 48 px tall. A Pokédex or Mega Stone row's line under the name runs to a second line before it is cut. Sprite tiles auto-fill at 42 px with 6 px gaps; drop tiles at 100 px. The route grid runs one column per step of its row with 3 px gaps, its step numbers 9 px below in a matching grid. Slot symbol cards sit two to a row, 8 px apart; on phones they become one compact table.

Spacing runs on 2, 4, 6, 8, 10, 12 and 16 px, with 6 px the most common gap between related things and 10 px between cards.

## Elevation & Depth

Layered and lifted. Inside the panel, depth is tonal: Night Ground, then Card with a 1 px Card Rim, then Sub-card one step lighter. Nothing inside the scroll area casts a shadow except a row being dragged. Anything that floats over content lifts with an ambient shadow.

**Shadow Vocabulary**
- **Panel lift** (`0 18px 48px rgba(0,0,0,.55)`): the panel over the game.
- **Launcher lift** (`0 6px 18px rgba(0,0,0,.45)`): the floating toolbox button.
- **Popover lift** (`0 12px 32px rgba(0,0,0,.6)`): settings and help tips.
- **Drag lift** (`0 6px 16px rgba(0,0,0,.45)`): a queue row while dragged; the drop point shows as a 2 px gold line (`inset 0 2px 0` / `inset 0 -2px 0`).
- **Thumb shadow** (`0 1px 3px rgba(0,0,0,.45)`): the switch thumb.
- **Running glow** (`0 0 6px rgba(86,210,122,.8)`): the green status dot while running.
- **Cut-out ring** (`0 0 0 2px` in Card): separates a corner badge or the current route cell from what sits behind it; the current cell adds a 1.5 px Text ring outside it (`0 0 0 2px #161b29, 0 0 0 3.5px #eef1f8`).
- **Target inset** (`inset 0 0 0 1.5px` Coin Gold): route steps that hold a target.

### Named Rules
**The Rim and Lift Rule.** Cards and sub-cards separate by tone and a faint rim; only what floats over content (the panel, popovers, tips, dropdowns, the toast, a dragged row) casts a shadow.

## Shapes

Soft and rounded, stepping down as shapes nest: the phone sheet at 16 px, the panel and launcher at 14 px, cards, the status bar, popovers, tips and the toast at 12 px, sub-cards, tabs, segmented tracks, inputs, switch rows and sprite tiles at 10 px, buttons at 9 px, icon buttons and small controls at 8 px, segment options at 7 px, route cells and the step input at 5 px, corner badges at 4 px, slot symbol plates at 3 px, ticks at 2 px. Pills, switch tracks, chips and the queue badge are full pills (999 px); status dots, help buttons and target check badges are round.

Borders are 1 px: Card Rim on cards, Hairline on controls and dividers, Hairline Strong on the panel, buttons and hovered edges, gold edges for what is on or chosen. A Pokémon that only appears at another time sits in a dashed tile. Sprites and icons are drawn pixelated and never clipped.

### Named Rules
**The Nesting Radius Rule.** Each layer inside another takes the next smaller radius: panel 14, card 12, sub-card 10, control 8, cell 5.

## Components

### Status bar (signature)
Under the header and above the tabs, in the header band: a Card-coloured strip (12 px radius, Card Rim) holding a 28 px game icon for the state in a 32 px slot with a 10 px status dot on its corner (Text Faint off, Go Green with its glow running, Shiny Amber waiting or paused, Alarm Red stopped), the state in Title type, and the next move in Meta beneath it; the next-move line follows the dot, turning Shiny Amber when waiting or paused and Alarm Red when stopped. While off or paused the icon turns grey (grayscale .75, brightness .8). Pressing the text opens the tab that owns the state; it takes a Card Rim tint on hover. At the right, Pause or Resume is a standard button; when off with a queue it reads "▷ 追捕队列" and starts the hunt. On phones the icon shrinks to 24 px and the state keeps its two lines, so the next move has the strip's width.

### Tabs and the queue badge
Seven tabs (本章, 追捕, 图鉴, 异色, 游戏城, 地下, 对战), each a 32 px game pixel icon over a Tab Label. Idle icons sit greyed (grayscale .75, brightness .8, 85 % opacity) in Text Dim; hover restores the icon's colour and brightens the text; the selected tab shows the icon in full colour with Coin Gold text on Gold Wash. The Hunt tab's icon carries the queue count as a 16 px gold pill with Gold Ink text, ringed 2 px in Header Band so it cuts out of the icon.

### Cards
A Card-coloured block (12 px padding, 12 px radius, Card Rim) with a title row: the card title in Label type and Text Dim, an optional count in Text Faint at weight 500, and a 24 px round help button (15 px glyph in Text Faint, Coin Gold on Gold Wash on hover) whose tip holds one or two sentences. Cards hold sub-cards; the owner's look keeps them nested.

### Rows as raised sub-cards
Each entry is a Sub-card (10 px radius, 1 px clear edge, at least 48 px tall): drag grip, 36 px sprite, the name in Title type with the Pokédex number in Text Faint, a Meta line below (Go Green when catchable here, Coin Gold while hunted), and actions at the end. Hover and open rows take a Hairline Strong edge; the hunted or chosen row takes the Gold Chosen fill and edge. The remove button is a 32 px ghost in Text Faint that turns Alarm Red on Alarm Wash.

### The 自动 card
The Hunt tab's first card. A wide segmented control [关 | 重玩本章 | 追捕队列]: a Card track (3 px padding, 10 px radius, Hairline edge) with 28 px options in Label type. The chosen option is Coin Gold with Gold Ink, except 关, which shows as a Sub-card fill with Text so off never looks like an action. Choosing 重玩本章 opens a second row [抓到目标后 | 拿到道具后 | 第 N 步], where N is a 20 px Jersey 10 input on a dark inset. While paused, the paused mode stays chosen as an amber tint: Shiny Tint with Shiny Amber text and a 1 px amber inset ring, no solid fill. Pressing it resumes.

### Buttons: the queue button
One button shape for actions in rows and cards: 32 px tall, 10 px padding, 9 px radius, Card fill, Hairline Strong edge, Label type, a 14 px glyph with a 4 px gap. Hover turns the edge Coin Gold; pressing fills Sub-card; disabled sits at 35 % with a not-allowed cursor, so it never passes for one that works. `queueBtn` reads "+ 加入", and once added "✓ 已加入" in Coin Gold with a gold edge; pressing it again takes the Pokémon out, and every place that Pokémon appears updates together. On touch screens text links take hold 2 px beyond their box (no further, so stacked links never overlap) and fold toggles 7 px, and the step input grows to 26 px.

### Segmented controls
The same track as the 自动 card for views and filters (宝可梦 | 超级石, 野生 | 孵蛋, the Game Corner's three machines, the battle groups). View switches stand 32 px tall. The 自动 card's modes share the track equally, a longer label never squeezed below its own width. Where a view has no card title of its own (对战, the coin pusher), the segment row and its help button share one line, the help button at the end. A segment that is computing shows a 6 px dot after its label.

### Switch rows
A full-width Sub-card (42 px minimum, 10 px radius, Hairline edge) with the label and a 38 × 22 px switch: a Night Ground pill with a Hairline Strong inset and a 16 px Text Dim thumb. On, the row takes a gold edge and a faint gold fill, the track turns Coin Gold and the Gold Ink thumb slides 16 px. Options that only refine a switch sit under it as pill toggles in one row, never as more switch rows: 30 px full-radius pills in Label type (Sub-card fill, Hairline Strong edge, Text Dim), led by a game icon where one fits (the Starf Berry on 自动使用); on, a gold edge, a faint gold fill, Coin Gold text and a check glyph. Sub-switches and pill toggles appear while their parent is on; one left on stays visible so it can be turned off.

### Pills and chips
Pills are 20 px full-radius labels in Caption type at 600: neutral on Neutral Pill, or a signal colour on its wash. Target chips are 32 px pills with a sprite; the add chip is dashed until active. Rarity badges are 16 px outlined tags in their category hue.

### Search and filters
One row: a 34 px search field (Card fill, Hairline edge, 10 px radius, placeholder in Text Faint), then 34 px toggle buttons (形态, 筛选) that turn gold-edged with Coin Gold text when on. Focus turns the field's edge Coin Gold with a 3 px Gold Focus Halo. The 筛选 fold holds the selects, which match the panel where the browser allows a styled picker.

### Sprite tiles
42 px Sub-card tiles holding the game sprite. Owned Pokémon dim to 45 %; a new Pokémon carries a 6 px green dot at the top left; a target takes a Coin Gold edge on a gold wash and a 17 px gold check badge at its corner; weather and daytime icons pin to the bottom corners. Pokémon that only appear at another time sit in dashed tiles under a hairline sub-label.

### Route grid (signature)
The chapter's run as cells, one per step: 22 px tall, 5 px radius, Sub-card. A step's game icon (tall grass, Pokémon Center, an item, a berry, a gift ball, a static encounter) sits at 16 px; an empty step is a 6 px Text Faint square. Catchable steps turn Route Catchable, steps with a target take Gold Hit with a gold inset, passed steps fade to 30 %, the current step wears a Text ring cut out from the cell, the replay step carries a 3 px green bar beneath, and a coming shiny shows the game's sparkle above its cell. Step numbers run underneath in Figure Tick (the first step, then every fifth). Above the grid: the chapter name in Headline, daytime and weather icons, and the step count as a Figure Large fraction.

### Slot machine symbol cards (signature)
One Sub-card per bet (10 px padding, Hairline edge): the multiplier (×1, ×5…) in Figure Large Coin Gold with the cost per spin in Caption, then one line per payout: the symbol (777 in Jersey 10 Jackpot Red, BAR on its white plate, a Pokémon trio as three sprites with its +N reward in Coin Gold), and the spins until it hits in Figure Medium (Go Green when affordable, Text Faint when far off) with the unit in Text Faint. A hairline footer says how many spins the player can afford. Bets the player cannot afford fade to 55 %. On phones the cards become one table with Figure Small cells.

### Drop tiles and figures
Drop tiles pair a 32 px item icon with a Figure Medium count and a Caption name. Prize counts are one row of item icons, each with ×N, best first. Item grids show what comes next in order: 38 px Sub-card cells (8 px radius) with a 24 px item icon and the order number in Jersey 10 at 11 px at the bottom left; good prizes take a gold edge on a gold wash, and after a … cell the good prizes further on continue in the same grid. Egg cells stack the 30 px sprite over its number, eight to a row. The hero figure (Figure Hero) leads views that exist for one number. Progress is a 6 px pill track in Sub-card filled with a gold gradient.

### Popover, tip, toast and notices
Settings is a 270 px Popover with the Popover lift. Help tips are Popover-coloured, up to 300 px wide, in Body Small and Text Soft. The toast drops in from the top of the page (Card-like fill, Coin Gold edge, 600 13 px text) and leaves after a moment. The game-rules notice is a gold-edged block with a faint gold fill and a Coin Gold title. The update chip in the header is a 24 px gold pill with a glowing dot.

### Icons
The game's pixel art for things: tabs, the status icon, steps, items, berries, balls, badges, sprites, trainer sprites, weather and daytime, all drawn pixelated from the game's own assets. A row whose subject is not known yet shows a game icon in its place (the Kanto raid shows the Shiny Charm until its boss is known) so the icon column stays aligned. A Pokéblock day's taste is its 16 px game icon, with the word in its title. Simple line glyphs (24 grid, 2 stroke, round caps) for controls only: close, settings, help, add, added, remove, drag, fold, open. Where a game icon is unambiguous it replaces the word, and the word moves to `title` and `aria-label`.

### Motion
Colour, border, background and icon-filter changes ease over 150 ms; the toast and the phone sheet's height over 200 ms. `prefers-reduced-motion` removes them all.

## Do's and Don'ts

### Do:
- **Do** show the game's icon where it is unambiguous and keep the word in its tooltip and `aria-label`.
- **Do** use only the game's own assets through the existing pixel and sprite helpers, drawn pixelated.
- **Do** set the figure that is the answer in Jersey 10 and everything else in the UI font.
- **Do** build content as cards (#161b29, 12 px radius, 4 % white rim) holding raised sub-cards (#1e2436, 10 px radius).
- **Do** keep Coin Gold (#f6c445) for chosen, targeted, queued, focus and progress, with Gold Ink (#1a1405) on gold fills.
- **Do** use `queueBtn` ("+ 加入" / "✓ 已加入") wherever a Pokémon can be queued.
- **Do** lead with the status bar's one line of state and next move, and keep each fact in one place.
- **Do** keep help tips to one or two sentences behind the card's help button.

### Don't:
- **Don't** flatten cards into hairline lists, replace pixel icons with line icons, or replace game icons with text chips; that is the rejected redesign.
- **Don't** draw new pixel art or bring in an outside icon set for things.
- **Don't** use Coin Gold as decoration, or a signal colour for anything but its state.
- **Don't** set labels or running text in Jersey 10.
- **Don't** add instruction lines that a hover state or tooltip can carry.
- **Don't** cast shadows inside the scroll area except on a dragged row.
