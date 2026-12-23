---
tags: [gaming, wow-forever, addons, reference]
created: 2026-11-14
sources: [realmfirst.net, timesaver.gg, kami-labs.fr, forevermeta.me, mmonster.co, conquestcapped.com, wowforeverguides.com, bindonforever.com, wowforevertierlist.com, skycoach.gg, warcraft.wiki.gg]
---

# WoW Forever: Best Free Addons

A shortlist of the addons recommended most often for **World of Warcraft: Forever**, focused on quality of life and questing, with the other common categories after. Paid addons and paid guide packs (RestedXP, Zygor, Journey) are left out on purpose; see [Left out on purpose](#left-out-on-purpose).

> [!warning] Data confidence
> Forever launched on **Nov 4, 2026**, so everything here comes from launch-window fan sites read on Nov 14, 2026.
> - "Has a Forever build" means the addon's download page lists a Forever (1.60.1) file. Almost no source tested addons in game, and several say a Forever file "doesn't guarantee every feature works".
> - Picks marked ⭐ are recommended by three or more independent guides. The rest have one or two.
> - Several sources sell gold, boosts or RestedXP referrals. I leaned on the overlap between them rather than any single list.

## Before you install

- **Forever has its own client.** Game version 1.60.1, interface number **16001**. Classic Era, TBC, MoP and Retail files of an addon will not load (or will throw errors). On CurseForge, pick the file marked *Forever*.
- **Addon folder:** `World of Warcraft/_forever_/Interface/AddOns`.
- **Avoid "Load out of date AddOns"** except as a last resort. It is the usual cause of errors.
- **Combat restrictions:** addons cannot read the combat log, and some values (health, threat, auras) are "secret" during combat. This is why WeakAuras-style and some healing addons are limited.
- **Built in already, so you may not need an addon:** Edit Mode (move and resize UI), Cooldown Manager (Options > Gameplay Enhancement), a Damage Meter (Options > Advanced), click casting, a threat display, and quest objective areas on the world map.
- Install **BugSack + BugGrabber** first so errors get caught quietly instead of popping up.

## Questing and leveling

| Addon                                     | What it does                                                                                            | Forever status                                                   | Notes                                                                                                                                                                                                                                                                                       |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ⭐ **Questie**                             | Shows quest givers, objectives and mob/object spawns on the map and minimap; party progress in tooltips | Official Forever build since v12.0.1 (Sep 25). v12.7.0 on Nov 11 | The single most recommended addon. Install **Questie and QuestieDB from the same release** or it stops at startup. New Forever quests are still incomplete (many show wrongly; ~57 open Forever issues on Nov 12). Use the Questie team's release, not unofficial "Questie Forever" uploads |
| ⭐ **TomTom**                              | Waypoint arrow you can set from coordinates or other addons                                             | Forever file (v4.3.13+)                                          | Pairs with Questie and guide addons                                                                                                                                                                                                                                                         |
| ⭐ **Guidelime** + **TUGs Leveling Guide** | Step-by-step leveling route in game                                                                     | Forever builds (Guidelime 6.019, TUGs 1.29, Nov 9-10)            | The best **fully free** route guide. TUGs covers Forever levels 1-30                                                                                                                                                                                                                        |
| **What's Training?**                      | Shows which spells your trainer has for you and their cost                                              | Forever build 11.4.2 (Nov 10)                                    | Recommended by three guides                                                                                                                                                                                                                                                                 |
| **Forever Quest Tint**                    | Marks quests that are new in Forever                                                                    | Made for Forever                                                 | Small, handy alongside Questie                                                                                                                                                                                                                                                              |
| **GearQuest Forever**                     | Suggests gear upgrades from quests and dungeons as you level                                            | Made for Forever                                                 | Large (200-400 MB)                                                                                                                                                                                                                                                                          |
| **Dialogue UI**                           | Cleaner, game-style quest dialogue window                                                               | Forever build (Nov 4)                                            | Optional, cosmetic. *Immersion* is an alternative                                                                                                                                                                                                                                           |

> [!tip] Do you still need Questie?
> Forever's map shows objective areas for quests you already have, quest levels and difficulty colours. It does **not** show quests you haven't picked up, exact spawn points, or party progress. Questie still fills those gaps.

## General quality of life

| Addon | What it does | Forever status | Notes |
|---|---|---|---|
| ⭐ **Leatrix Plus** | Big bundle of toggles: auto-repair, auto-sell junk, faster looting, hide clutter, and more | Separate Forever file (1.60.25) | Best single QoL install |
| ⭐ **Leatrix Maps** | Better world map: coordinates, unexplored areas, zone levels, smaller window | Forever file (1.60.25) | Use **one** world map addon only |
| **BlizzMove** or **MoveAny** | Move (and save) any window or UI frame | Forever builds | Edit Mode covers much of this now |
| **ClassicUI Forever** | Classic-style bars and art on top of the default UI | Made for Forever | Conflicts with DarkMode |
| **Talents Forever** | Talent planning | Made for Forever | |
| **Pawn** | Arrows on tooltips showing gear upgrades for your spec | Forever build (2.14.1) | Recommended by three guides |
| **Chattynator** or **Prat 3.0** | Chat improvements (tabs, copy, URLs, timestamps) | Forever files | |
| **MinimapButtonButton** | Gathers addon minimap buttons into one | Works | |

### Action combat / mouselook

| Addon | What it does | Forever status | Notes |
|---|---|---|---|
| **Action Combat Mode** (Combat Mode) | Mouselook toggle, crosshair targeting, target lock, click casting, auto-free cursor for windows | Has a Forever file: CombatMode-5.5.1 (Nov 13, 2026) | Same addon you'd use on Retail or Classic. Pick the Forever file on CurseForge. ~119K downloads |
| **Forever Action Combat** | Over-the-shoulder camera, centre reticle, LMB attack, ALT frees the cursor, `/fac` commands | Forever only, v1.1 (Oct 24) | Small (under 1K downloads) |
| **Mouselook Forever** | Mouselook modes (toggle, always, in combat, hold key), crosshair, auto-release for loot, NPCs and bags | Forever only, 2.1.3 (Oct 12) | A lighter mouselook tool, with no action camera or reticle targeting |

None of these were tested in game by the sources. Combat restrictions may limit target-lock features.

> [!note] Without an addon (untested on Forever)
> Retail's built-in action-camera and soft-target console commands may also work, since Forever uses a modern client, but no source confirms it:
> `/console ActionCam full` (over-the-shoulder camera, `/console ActionCam off` to undo) and `/console SoftTargetEnemy 3` (soft targeting).

### Radial / ring ability menus

Hold a key, and a ring of spells, items or mounts opens at your cursor. Point at one and release to use it. All of these have Forever files and are free (CurseForge, checked Nov 15, 2026).

| Addon | Downloads | Latest | Notes |
|---|---|---|---|
| **OPie** | ~12.3M | 8.10.2 (Oct 22) | By far the most popular. Rings for spells, items, professions, macros, markers and a quest-item ring. Same file serves Forever |
| **RL: Radial Menu** | ~890 | 1.1.3 (Nov 15) | Ping-wheel style. The only one with controller support (Forever gamepad UI, ConsolePort). Editing menus still needs mouse and keyboard |
| **xeR's Forever Ring & Bar Menu** | ~640 | 1.4.1 (Nov 14) | Forever only. Grid (3x3 to 7x7) or ring. Slots can only be changed out of combat |
| **Ability Wheel** | ~370 | 1.5.8 (Sep 23) | Multiple wheels of 4-12 slots, toggle or hold to open |
| **ForeverRings** | ~70 | Nov 7 | Forever only. Fills rings automatically from your bags and spellbook |

## Bags, auction house and professions

| Addon | Notes |
|---|---|
| ⭐ **Baganator** (needs **Syndicator**) or ⭐ **Bagnon** | One combined bag window with search and alts. Pick one. AdiBags has no Forever version |
| ⭐ **Auctionator** | Simple auction house scanning and posting. The common free choice |
| **TradeSkillMaster** | Forever support since 4.15 (Nov 4). Heavier; price data from its desktop app is not confirmed for Forever yet |
| **ForeverArtisan** | Crafting helper made for Forever (Wago) |
| **GatherMate2** | Gathering node history. Forever file exists but its pre-filled data isn't Forever, and a Nov 7 change reportedly broke minimap node reading for similar addons |

## Dungeons, raids and combat

| Addon | Notes |
|---|---|
| ⭐ **Deadly Boss Mods** *or* ⭐ **BigWigs** (+ LittleWigs) | Boss timers and warnings. **Install only one.** DBM had Forever boss modules first; BigWigs added them later. Raids unlock Dec 9 |
| ⭐ **Details!** | Damage/healing meter. Blizzard's built-in meter covers the basics |
| **ThreatClassic2** | Threat meter (Forever build) |
| ⭐ **DungeonJournal** | Dungeon bosses and loot, made for Forever |
| ⭐ **AtlasLoot Classic Forever** | Loot tables (fork for Forever, data still being filled). The original AtlasLootClassic has no Forever version |
| **Bartender4** | Action bar replacement (Forever build). *Dominos* is the alternative |
| **Plater** or **BetterBlizzPlates** | Nameplates |

## Full UI replacements (optional)

- **EllesmereUI**: the most-cited full UI with Forever support.
- **ElvUI**: has initial Forever support in 16.00, but sources disagree on whether it's an official release. Install from tukui.org or GitHub, not CurseForge.

## Avoid for now

- **WeakAuras (official)**: no Forever version. Forks (*Musca Auras*, *ForeverAuras*) exist, but combat-log triggers don't fire. Install only one fork if you try them.
- **pfQuest, Mapster, OmniCC, Postal, Cell, AdiBags, Auctioneer, ClassicCastbars, NovaWorldBuffs, Spy Classic**: no working Forever version reported.
- **Clique, Grid2**: sources disagree (Forever files exist, but early tests reported them broken).
- **FPS "optimizer" addons**: reported to narrow the field of view and cause pop-in.

## Left out on purpose

- **RestedXP**: the addon is free but Forever guides are paid after about level 20-22.
- **Zygor Guides** and **Journey**: paid.
- **BoF Leveling Guide**: free only to level 30 and still in beta.

## Suggested starter set

BugSack + BugGrabber, Questie (+ QuestieDB), TomTom, Guidelime + TUGs, Leatrix Plus, Leatrix Maps, What's Training?, Pawn, Baganator, Auctionator, and Deadly Boss Mods + Details! once you start dungeons.

## Sources

- [Realm First: does Questie work in Forever](https://realmfirst.net/news/wow-forever-does-questie-work/) (updated Nov 12)
- [Timesaver: Forever addons that work](https://timesaver.gg/blog/wow-forever-addons-save-beta-ui-before-launch) (updated Nov 9)
- [MMOnster: questing and leveling addons](https://mmonster.co/wow-forever/guides/addons/questing-and-leveling) (updated Nov 10)
- [Conquest Capped: Forever addons](https://conquestcapped.com/guides/wow-forever/wow-forever-addons/) (updated Nov 13)
- [Kami-labs: verified addon list](https://kami-labs.fr/en/addons-wow-forever/) (checked Oct 20)
- [ForeverMeta: addons and UI guide](https://forevermeta.me/en/guides/wow-forever-addons-interface) (Oct 23)
- [WoW Forever Guides: addons](https://wowforeverguides.com/addons)
- [Bind on Forever: Questie and the built-in quest helper](https://bindonforever.com/articles/questie-wow-forever)
- [WoW Forever Tier List: Questie](https://wowforevertierlist.com/addons/questie)
- [Skycoach: best Forever addons](https://skycoach.gg/blog/wow-forever/articles/forever-best-addons)
- [CurseForge: Action Combat Mode](https://www.curseforge.com/wow/addons/combat-mode), [Forever Action Combat](https://www.curseforge.com/wow/addons/forever-action-combat), [Mouselook Forever](https://www.curseforge.com/wow/addons/mouselook-forever)
- [Warcraft Wiki: World of Warcraft: Forever](https://warcraft.wiki.gg/wiki/World_of_Warcraft:_Forever)
