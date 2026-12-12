<div align="center">

<img src="https://pokecatch-online.app/assets/items/poke-ball.png" width="72" alt="Poké Ball">

# PokeCatch Tools

**A toolbox panel for [Poke'Catch](https://pokecatch-online.app/): replays that hunt for you, the next wild shiny, the Game Corner's results, Underground teams, and your odds in every fight.**

**English** · [简体中文](README.zh-CN.md)

<br>

[![Install PokeCatch Tools](https://img.shields.io/badge/Install-PokeCatch%20Tools-f4c430?style=for-the-badge&logo=tampermonkey&logoColor=f4c430&labelColor=1c2030)](https://raw.githubusercontent.com/SeaL773/pokecatch-tools/main/pokecatch-catch-compass.user.js)

![Tampermonkey](https://img.shields.io/badge/Tampermonkey-supported-45c4d9?style=flat-square)
![Violentmonkey](https://img.shields.io/badge/Violentmonkey-supported-45c4d9?style=flat-square)
![Automation](https://img.shields.io/badge/automation-opt--in-8b7be8?style=flat-square)
[![Release](https://img.shields.io/github/v/release/SeaL773/pokecatch-tools?style=flat-square&color=4cc96a)](https://github.com/SeaL773/pokecatch-tools/releases)
[![Stars](https://img.shields.io/github/stars/SeaL773/pokecatch-tools?style=flat-square&logo=github&color=f4c430)](https://github.com/SeaL773/pokecatch-tools/stargazers)
[![License](https://img.shields.io/github/license/SeaL773/pokecatch-tools?style=flat-square&color=6b7594)](LICENSE)

If PokeCatch Tools helps you, please [give it a star on GitHub](https://github.com/SeaL773/pokecatch-tools). It helps other players find it.

</div>

> [!WARNING]
> **The game's rules count this tool as cheating.** Since Poke'Catch v0.6.0, a tool that plays for you or reads draws in advance counts as cheating, and this tool does both: its modes play for you and its forecasts read draws in advance. A certain cheat resets your game to zero (your account stays); the second time, or if an erased game comes back, it's a permanent ban. A rigged Pokémon can't be traded on: offering one in a trade counts as cheating too. Use it at your own risk; see also [Good to know](#good-to-know).

## What's inside

<table>
<tr>
<td width="33%" valign="top">
<img src="docs/chapter-en.png" width="100%" alt="Chapter tab: the Boulder Badge route with the steps where Oddish and Pikachu can appear marked, and the Pokémon of the chapter with both targeted">
<p><b>Chapter</b><br>What this chapter spawns now, with the steps of your targets and your queue marked on the route. Pick targets, and <b>Replay chapter</b> replays until one comes. A preview of the next three chapters lists their new Pokémon, gifts, trades, items and gym level cap.</p>
</td>
<td width="33%" valign="top">
<img src="docs/queue-en.png" width="100%" alt="Hunt tab: the current run with Pikachu's step marked, and a queue of Pikachu, Geodude and Poliwag with the chapter each is caught in">
<p><b>Hunt</b><br>The automation modes, then a catch queue that travels to the best chapter for each Pokémon and replays until it is caught. Roaming legendaries too. Mega Stones you add, normal or shiny, take their place in the same queue: a chapter's Mega Raid as it comes up, else where the stone drops or its item spot, with the wins or tries still to go for each. The Chapter tab's route marks the battles that can drop a queued stone.</p>
</td>
<td width="33%" valign="top">
<img src="docs/dex-en.png" width="100%" alt="Dex tab filtered to Dragon types: Registered 40/721, 30 owned, 38 listed; Dratini and Dragonair no longer owned, each with a Queue button, Dragonite owned, and Kingdra with Queue base">
<p><b>Dex</b><br>The whole Pokédex, counted as the game counts it: registered, and owned now. Every way to get each species, and one click to queue it or its base form.</p>
</td>
</tr>
<tr>
<td valign="top">
<img src="docs/stones-en.png" width="100%" alt="Mega Stones view: a search, then region, status and way filters, the way set to wild drops, 16 listed; Venusaurite found, Charizardite X queued, the others with a Queue button">
<p><b>Mega Stones</b><br>All 42 stones, normal or shiny at a switch, the ones you found marked, with every way to get each: wild drops, item spots, story gifts, the Underground, the Battle Tower, the daycare, raids and the Coin Pusher. For one not found yet, the wins still to go in its Mega Raid, when that raid next comes up, and where it drops, or the tries still to go at its item spot; wins stay in your save, so a raid goes on from there the next time it comes up. Search and filter them by region, status and way, as the Pokémon. One that wild Pokémon drop, an item spot or a chapter's Mega Raid gives can be added to the Hunt tab's queue; added before the Kalos League, it starts once the League is won. For a stone you found and have not used, it says who can Mega Evolve with it now by the game's own rules (its colour, rank 0, not away at the daycare, in the Underground or in a trade), or the Pokémon you still need, with a button that queues it or, for a shiny stone, sets it as a shiny target.</p>
</td>
<td valign="top">
<img src="docs/shiny-en.png" width="100%" alt="Shiny tab: what shiny battle 2603 can catch, with the next shiny battles to choose from and a Pick button on Oddish, Geodude, Magikarp and Poliwag">
<p><b>Shiny</b><br>The next wild shiny and what it can be, including what a Cheri, Bluk, Nanab or Enigma Berry in your bag would make it. Pick one, and <b>Steer to shinies</b> lands the shiny on it, eating any berry it needs. Species whose shiny you own, or the shiny of a family member that evolves or breeds into it (Mega Evolved or not), are marked as owned. Those that Mega Evolve, as they are or once evolved, carry the Mega symbol, naming their Megas, and are listed as worth catching. So are those the wild rarely gives (Scarce: under 5% of encounters wherever met, such as Unown or Pumpkaboo) and special forms (a Flabébé's flower, a Pumpkaboo's size), each marked.</p>
</td>
<td valign="top">
<img src="docs/casino-en.png" width="100%" alt="Casino tab, Slots: a card per bet with its cost per spin, the spins to the next 777, BAR and small win, and how many spins your money covers">
<p><b>Casino</b><br>The slot results of every bet ahead, and what the pachinko's middle hole gives next and has given you so far.</p>
</td>
</tr>
<tr>
<td valign="top">
<img src="docs/pusher-en.png" width="100%" alt="Coin Pusher view, scrolled to the prizes: on the table a Common Poison Gem sure to be won, then a Thunder Stone and a Common Water Gem being pushed, each with Set as goal; the next 12 prizes, the first in 90 medals, jackpots framed in gold; under Jackpots, Alakazite in 1,810 medals and a Dragon Scale, the 1st, each with Set as goal">
<p><b>Coin Pusher</b><br>Open after the Kalos League. The game sets every prize ahead, so it lists the next ones, the jackpots among them and when Alakazite falls, and tells which prizes on the table are sure to be won or lost. In runs of the game's own pusher model, medals landing in the middle crowd every prize from the sky into the side holes; landing behind a prize still in play pushes it toward a paying bin instead and won most of them, for about a fifth of the medals' cost back instead of a third. A prize sure to be won needs no push: medals landing in the middle brought one in within 150 medals in 34 of 36 runs, against 16 with medals landing behind it, and gave back about twice the coins. Set one or more prizes as goals to push only them, in turn, and stop Auto drop once all are won; Work out odds plays copies of the table on your device to estimate each prize's chance on the table and the coins spent on average, and a prize every run pushed without getting it in is left alone. Switched on with prizes on the table not settled yet, Auto drop works the odds out first. It knows where each medal will land, and Auto drop drops each one, a single medal, right then to push the prizes, in rounds of ×1 to ×100 picked as on the game's button, down to the coins you keep. With the game's own ×N at ×100 the launcher sweeps twice as fast, so the same medals take about half the time. A green, yellow or red bar shows how many recent landings fell exactly where worked out; when it loses track, the next landings get it back without a reload.</p>
</td>
<td valign="top">
<img src="docs/mining-en.png" width="100%" alt="Mining tab: today's bay, then what to send: Bay 1 into the Tunnels now, its team of three, about floor 103 and the average geodes">
<p><b>Mining</b><br>Before departure, a team for each bay's next tunnel, with estimated depths and loot. Once a team leaves, you can see the rewards the server drew. Which fossil revived from now is the next shiny, the game fixes in advance, so it is shown too, and whether it is among those the expeditions out bring back. The mining record lists each game day's runs with the floor actually reached and the geodes each brought back.</p>
</td>
<td valign="top">
<img src="docs/battles-en.png" width="100%" alt="Battles tab, Next gyms: against Team Flare, level cap 62. At the levels now the current team wins 0%; trained to 62 the current team wins 25% and the best team 37%, each sprite marked with the levels it needs, with an Apply button.">
<p><b>Battles</b><br>Your chance in legendary zone, Elite, league, event and Mega Raid fights, and the best team from your PC, applied in one click. Of teams winning as often, the faster one is picked: Mega Raids, legendary zones and Arceus's capture fight once its shield is down are played again and again, and a faster team wins more of them in an hour. When the Event page draws one raid a day, the raids today's draw can give are listed with their bosses, the one drawn marked. A chapter's Mega Raid is listed from a day ahead with when it comes up, and simulated as it will be then. <b>Next gyms</b> plans the next three story fights (gyms, League members and the bosses of chapters with no gym), or, once you reach a League, all of its fights until you beat it. Each is played over its whole chapter, every wild battle and trainer on the way included. It shows your team's chance now and once trained to the level cap, the best team trained there, and the catches and gift choices that help most.</p>
</td>
</tr>
</table>

Also in the panel: **Eggs** on the Shiny tab: the eggs in your incubator, the next egg the daycare lays, and the next shiny egg for each way to make one (a Belue Berry, a shiny parent or both). With a linked account the server decides shiny at hatching, which cannot be forecast, so the next 16 eggs are shown by who lays what instead. Each section's **?** explains it.

## Install

1. Install a userscript manager: [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/). On a phone, use a browser that runs one, such as Firefox for Android.
2. Click **[Install PokeCatch Tools](https://raw.githubusercontent.com/SeaL773/pokecatch-tools/main/pokecatch-catch-compass.user.js)** and confirm.
3. Open or refresh [Poke'Catch](https://pokecatch-online.app/) and click the red toolbox button in the bottom-right corner. Drag the button, or the panel by its header, to move them.

> [!TIP]
> On Chrome or Edge, if nothing appears after installing, open the extension's details page and turn on **Allow User Scripts**.

Your manager keeps the script up to date. **Settings** (the sliders button) shows the version you run, and **Check now** looks for a new one at once. What changed in each version is on the [Releases](https://github.com/SeaL773/pokecatch-tools/releases) page.

After a game update the script stays off and shows no button until a compatible version is out, but Tampermonkey still updates it. To look at once, click the Tampermonkey icon in the browser toolbar and choose **Check for userscript updates**. To get updates sooner, in Tampermonkey's **Settings**, under **Script Update**, set **Check Interval** to **Every 6 Hours** and tick **Don't ask me for simple script updates**: a new version then installs without asking (one that changes the sites the script runs on still asks) and runs once you reload the game. If you don't see these options, set **Config mode** to **Advanced** first.

## Automation

Automatic actions wait until you acknowledge the current rules, even if you enabled them in an earlier version. Select **Got it** in the panel to resume the modes and switches you enabled. You can reread the note in Settings at any time.

Choose a mode on the **Hunt** tab's **Auto** card. The bar under the panel's header shows what is running and what comes next: **Pause** stops the mode and shiny steering together, and **Resume** brings both back.

| Mode | What it does |
| --- | --- |
| **Off** | No automatic chapter replays or queue hunting. The Shiny switches are independent. |
| **Replay chapter**, **After targets** | Replays the chapter once the run is past your last target's step, until a target is caught. |
| **Replay chapter**, **After items** | Replays the chapter after its last item step. While the chapter still has a special item to get with its conditions met, such as the Broken Tusks in Mistralton Cave or the Adamant Orb, only the item steps that can give it count: a run without one replays right away, and one with it replays once past it. |
| **Replay chapter**, **Step N** | Replays the chapter after step N. In a League, steps count across the whole League and it starts again at the first room. |
| **Hunt queue** | Goes to the best chapter for the first Pokémon or Mega Stone in your queue it can get now, replays until it is caught or found, then takes the next. |

On the **Shiny** tab, **Steer to shinies** moves you so the next wild shiny lands on a target or the Pokémon you picked for it, **Pick for me** picks one when you have not, and **Auto-eat**, the one with the Starf Berry icon, eats a shiny berry in time for the battles only it makes shiny, except one whose shiny can't be caught anywhere in reach, even with the capture berries in your bag. Under a pick of yours, **Wait for its time** keeps that shiny for it whatever it takes: more than 40 battles off, steering plays the chapter you set to pass battles, or leaves you be; within 40, while the pick's time of day, weather or tide has not come, it idles in the League you set (Kanto's by default), where only trainers are fought and no battle is used up, then comes back for it. Meanwhile the game loops only that chapter or League, and only the League while the tab is hidden or the game waits at a gym you have not beaten while you are on another screen; your loops are put back after.

Mega Stones in the queue are taken in its order as well. A stone's chapter Mega Raid comes first: when it is up, the fight is simulated, the best team is put in, and the raid is left for the hour when that team wins less often than the **Queue min. win rate** (30% by default), or loses too many times in a row. Set it under the queue on the **Hunt** tab while the queue holds a Mega Stone or a legendary zone's Pokémon, or on the **Battles** tab's Mega or Legends view. Otherwise the stone is farmed where it drops. A stone found at an item spot is tried for as each run of its chapter starts, while your team holds the Pokémon the spot asks for and its weather or time holds, at least 15 battles apart: the queue replays once that many have started, and once the stone is found, walks to its step to pick it up. The queue does not change your team for it.

A legendary zone in the queue is entered while it is open, and the game replays it until the catch. With no team of its own, the zone gets your main team, such as a team you are training. While the zone's own team holds a Pokémon that can't go in now (away at the daycare, in the Underground or in a trade, or kept out of that region), going in would make the game drop it from that team for good. In either case the queue first simulates the zone's fight with the Pokémon in your PC that can go in, as **Battles** does: when the best team wins at least the queue's min. win rate, it is put in as the zone's team (your main team stays as it is) and the queue goes in; otherwise the zone is left for the hour, with the reason shown on its row.

The **Hunt** tab's **Berries** card has two parts. **Eat a rarity berry for the target** works while the queue hunts a Pokémon, or a Mega Stone wild Pokémon drop, in its chapter. It eats the rarity berry from your bag (Cheri, Bluk or Nanab) that brings the target, or the stone's family, most often there, when that beats what is working now by 10% or more, and eats another of the same when under 2 minutes are left. It may replace a rarity berry you ate yourself. Fixed encounters, phenomena, roaming Pokémon, legendary zones and raids get no berry.

Below it, under **Keep on**, tap the buff berries to keep working, such as Golden Razz, Pinap, Lansat, Pomeg or Enigma; the one working shows its time left. While a lit berry's family has none working, one is eaten from your bag, the strongest first when several of a family are lit; with under 2 minutes left, another of the same goes in, which adds its hour. A different berry of the family you ate yourself is left to run out, and rarity berries are left to the switch above while it picks them. Both parts eat only on the game's Adventure screen.

Every move waits a random 1.5–4 seconds and uses the game's own controls. Berries are eaten by tapping them in the game's Consumables box.

## Good to know

- **Automation leaves a trail.** The save the game syncs records every run, item and catch, each catch with its battle number.
- **It can stand out.** Replaying much faster than by hand is visible, and the random waits do not hide automation. Steering restarts chapters many times around one battle.
- **It can be seen.** The script's hook, panel and storage keys are visible to any code on the page.
- **No guarantees.** What the server checks is not visible from the client. Nothing here guarantees against detection or penalties.
- **Server warnings.** The server can warn an account about a tool; the game then shows a red banner counting down to a ban. The script does not stop on its own: whether to keep using it is your call.

## Privacy

- **No save edits of its own.** Changes go through the game's own controls (chapter switches, legendary zone entry, the chapter loop, tapping a berry, tapping the Coin Pusher table) and the **Apply** buttons (or the queue before a Mega Raid or a legendary zone), which set a team the way the game's team pickers do.
- **Advice only where it says so.** Slots and pachinko never spin or launch, and the Coin Pusher drops only while Auto drop is on, and works out odds on copies of the table; Mining never sends, recalls or collects; fights are worked out on a copy of your save in the game's sandbox, and the copy is never saved or sent.
- **Own storage.** Settings and the queue live under `cc-*` keys, plus a few shared with Egg Stargazing.
- **Network.** Only the game's own files, and a check for new releases on GitHub at most every 6 hours (turn it off in Settings). No analytics; `@grant none`.
- **Checked builds only.** It runs only on the game build it has been checked against, and stays off after a game update until a compatible version is out.

## Troubleshooting

- **No button after a game update:** check for updates in your manager, then refresh the game. The browser console says why the script stopped.
- **Installed while the game was open:** refresh, so the script starts before the game.
- **The game is open in another tab:** the tools run in the tab that has the game; the panel in the other tab saves no changes.
- **Coming from Catch Compass:** nothing to do; the update renames it and keeps your settings, targets and queue.
- **Coming from Egg Stargazing:** uninstall it and use **Eggs** instead.
- Something else? [Open an issue](https://github.com/SeaL773/pokecatch-tools/issues).

## License

[MIT](LICENSE) © 2026 [SeaL773](https://github.com/SeaL773)

You may use, modify, share or sell PokeCatch Tools. Every copy and every modified version must keep the copyright and license notice; please also credit the original author with a link to this repository. A star on GitHub is appreciated.

---

<div align="center">
<sub>Made by <a href="https://github.com/SeaL773">SeaL773</a>. Not affiliated with Poke'Catch, Nintendo, Game Freak, or The Pokémon Company.</sub>
</div>
