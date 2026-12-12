# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Players of Poke'Catch, a browser Pokémon idle game, who keep the game running for long sessions. Mostly on a desktop browser with the panel floating beside the game; some on phones, where the panel is a bottom sheet. They open the panel mainly to see what the automation is doing right now and where it goes next. After that come lookups: what this chapter gives, which Pokédex entries and Mega Stones are missing and where to get them, when the next wild shiny comes, and worked-out results for battles, the Game Corner and the Underground.

## Product Purpose

PokeCatch Tools (PokeCatch 工具箱) is a userscript that reads the game's own state and works things out ahead of the player: what each chapter gives, a hunting queue that travels and replays on its own, the next wild shiny and steering to it, daycare eggs, Game Corner results, Underground teams, and battle odds with the best team from the PC.

Success: the player reads the current state and the next move at a glance, and reaches any lookup in one or two steps.

## Positioning

It knows what happens next because it reads the game's own numbers and tables, read-only, and acts only through the game's own controls (chapter switches, loops, tapping a berry). A guide or wiki cannot say "the next shiny is battle 3,634" or "Suicune at step 6 of this run".

## Operating Context

- Starts inside the game page before the game. The panel is a floating window on desktop (primary) and a bottom sheet under 640 px wide.
- Long idle sessions: the panel stays open beside the game and is glanced at between runs. The game also keeps running in a background tab.
- One player, one save. The game may be open in another tab, which then runs the tools.

## Capabilities and Constraints

- Single-file userscript, `@grant none`. Settings and the queue live under `cc-*` localStorage keys. The file name, namespace and update URLs stay.
- Reads game state only and never edits the save itself. It never calls game functions that write.
- Runs only on the game build it was checked against, and stays off after a game update until a compatible version ships.
- Chinese and English UI, chosen in the panel. Chinese puts spaces around numbers; English uses UK spelling.
- Every feature must stay reachable:
  - chapter overview and route preview;
  - the hunting queue, with travel and replay modes and berries;
  - the Pokédex with every source, and Mega Stones;
  - the wild shiny forecast and steering, and the egg forecast;
  - the Game Corner: slots, pachinko, and the coin pusher with auto drop;
  - Underground planning and the mining record;
  - battle odds (events, elites, League, gyms) with Apply;
  - settings and the update check.
- Navigation keeps its seven tabs: Chapter, Hunt, Pokédex, Shiny, Game Corner, Underground, Battles (owner's decision). Low-value information and settings may be removed, after the owner confirms the list.

## Brand Commitments

- Name: PokeCatch Tools / PokeCatch 工具箱. Author: SeaL773.
- It sits on top of a pixel-art game, and the game's own sprites and item icons appear throughout.
- Look (owner's choice): the incumbent panel, kept and refined. The game's pixel-art icons on the tabs, pixel-font figures, cards with sprites, item, berry and ball icons, and the slot machine's symbol cards. Where a game icon says it faster than a word, show the icon and keep the word in its tooltip.
- A text-only, neutral tool-panel redesign was built and rejected by the owner as too rigid (太死板). It stays on the local branch `ui-redesign` as an anti-reference.

## Evidence on Hand

- The game's own data at runtime: species, sprites, items, chapters, battle numbers.
- No testimonials, metrics or user research.
- Screenshots of the incumbent panel are in `.impeccable/review/before/`; the rejected redesign's are in `.impeccable/review/after/` and `after-en/`.

## Product Principles

The owner's standard: anyone sees how to use it at a glance, without a pile of explanations and switches. Write for a general audience, keep it clear and concise, and get straight to the point. Where a concept could be unclear, explain it in a few words. Show the most important results, not every result. Sometimes less is more.

1. State first: what the tools are doing now, and what happens next, is one glance away.
2. Numbers and pictures over words: show the count, the step, the odds, and the game's own icon for an item, a place or a Pokémon. Explanations appear only where a decision needs them, in a few plain words.
3. The important few: lead with the results that matter most, and fold or drop the rest.
4. One concept, one control: each automation and each target looks and behaves the same everywhere it appears.
5. Read, don't touch: every action goes through the game's own controls.
6. Desktop first, phone usable.

## Accessibility & Inclusion

- Rows and controls work from the keyboard, with visible focus.
- Button labels exist in both languages.
- Reduced motion is respected.
