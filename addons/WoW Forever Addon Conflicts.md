---
tags: [gaming, wow-forever, addons, troubleshooting]
created: 2026-11-16
sources: [curseforge.com/wow/addons/naowhforever, curseforge.com/wow/addons/ellesmereui, curseforge.com/wow/addons/lueur]
---

# WoW Forever: Addon Conflicts in My Setup

A review of my loaded addon list (Nov 16, 2026) for features that two or more addons both do. The goal is to keep every addon I like and turn off the **duplicate module or option** instead of removing whole addons. Related: [WoW Forever Best Free Addons](WoW%20Forever%20Best%20Free%20Addons.md).

**My chosen split:** Questie for quest data and map icons, EllesmereUI for the quest tracker, Naowh Forever for navigation.

> [!warning] How sure is this?
> - **Checked on the addon pages:** EllesmereUI is built from standalone modules you enable one by one, and each module is its own folder (`EllesmereUIBags`, `EllesmereUIChat`…), so it can be unticked in the AddOns list. Naowh Forever says "turn on the tools you want in the settings" and lists a dungeon journal, BiS lists, a training planner, buff/consumable reminders, junk selling and repairs, action bar sets, and threat and swing timers. Lueur glows the object your Interact key would use, can optionally draw gathering icons on the minimap, and changes several `SoftTarget*` game settings while loaded.
> - **From how these addons usually work (not checked for the Forever builds):** exact option names for Questie, Baganator, Auctionator, Pawn, DialogueUI and DialogKey. Menus may be worded a little differently.
> - **Inferred:** what the smaller Forever-only addons do (LootTriage, ForeverDungeonJournal, GearQuestForever, NaowhForever_Market) from their names and the usual pattern. Neither page gave per-option names for EllesmereUI or Naowh.

## Fix these first (real conflicts)

These are cases where two addons try to own the same frame or key, which is what causes flicker, taint errors or double popups.

| Area | Addons involved | Keep | Turn off |
|---|---|---|---|
| Quest tracker | Questie, EllesmereUIQuestTracker | Ellesmere tracker | Questie: `/questie` → **Tracker** tab → untick **Enable Questie Tracker**. Questie's quest data and map icons keep working. |
| Bags | Baganator (+ Syndicator), EllesmereUIBags | Pick one. Baganator is the more complete bag addon. | Untick **EllesmereUIBags** in the AddOns list (or, if you prefer Ellesmere's look, untick Baganator but keep Syndicator only if something else needs it). |
| Chat | BetterForeverChat, EllesmereUIChat | Pick one | Untick **EllesmereUIChat**, or untick BetterForeverChat. Two chat skins fighting over the chat frame is a common cause of doubled timestamps and lost tabs. |
| Quest/gossip dialog | DialogueUI, DialogKey_Numy | DialogueUI | DialogueUI already does Space/number-key choices. Either untick **DialogKey_Numy**, or in its options turn off the number-key and Space bindings so the two don't both fire on one press. |
| Moving frames | MoveAny, EllesmereUI (Unlock Mode) | Ellesmere for anything Ellesmere draws | In MoveAny, **disable every frame Ellesmere already handles** (action bars, unit frames, minimap, chat, tracker, bags). Use MoveAny only for Blizzard frames Ellesmere doesn't touch. |
| Minimap | EllesmereUIMinimap, Lueur minimap icons, GatherLite, HandyNotes, Questie | Ellesmere minimap, GatherLite for nodes | `/lueur` → turn off the **minimap gathering icons** (GatherLite already shows nodes). See [The black minimap flash](#the-black-minimap-flash). |

## Duplicate features (pick one, turn off the other)

These don't break anything, but you get two popups, two tooltip lines or two sell attempts.

| Feature | Addons | Suggestion |
|---|---|---|
| Quest navigation / arrow | Naowh, Questie | Use Naowh's navigation. Questie has no arrow of its own (it hands off to TomTom, which you don't have), so nothing to turn off. Optional: `/questie` → **Icons** → turn off minimap icons if the minimap gets crowded. |
| Auto accept / turn in quests | Questie, DialogueUI, Naowh QoL, Ellesmere QoL | Enable in **one** place only. Questie: **General** → untick **Auto accept** and **Auto turn in** if another addon does it. |
| Trainer | WhatsTraining, NaowhForever_Training | Pick one. Untick **NaowhForever_Training** to keep WhatsTraining, or untick **WhatsTraining**. |
| Dungeon journal | ForeverDungeonJournal, NaowhForever_DungeonJournal | Pick one. Naowh's marks BiS items and links to its BiS list, so I'd untick **ForeverDungeonJournal**. |
| BiS / upgrade tooltips | Pawn, GearQuestForever (+ class files), NaowhForever_BiS | Three addons add lines to item tooltips. Keep Pawn for upgrade arrows and **one** BiS list. If keeping Naowh BiS, untick **GearQuestForever** and its class and language files (all go together). Also untick class files for classes you don't play to save memory. |
| Auction house | Auctionator, NaowhForever_Market, NaowhForever_AuctionData | Keep Auctionator for the AH window. Untick **NaowhForever_Market** and **NaowhForever_AuctionData** unless you use Naowh's price data; otherwise turn off Auctionator's tooltip prices or Naowh's, so you don't get two price lines. |
| Auto repair / sell junk | EllesmereUIQoL, EllesmereUIForeverEssentials, NaowhForever_QoL / Utilities, LootTriage | Turn on auto-repair and junk selling in **one** addon only (two can try to sell at once, and LootTriage may have its own keep/sell rules). |
| Buff / consumable reminders | EllesmereUIAuraBuffReminders, NaowhForever (reminders) | Keep one. Untick **EllesmereUIAuraBuffReminders**, or turn off reminders in Naowh's settings. |
| Action bar glows | GlowingBars, EllesmereUIActionBars | If Ellesmere's bars already show proc/usable glows, untick **GlowingBars**; double glows look messy and cost a little CPU. |
| Action bar layouts | NaowhForever (action bar sets), GSE_Actionbar, EllesmereUIActionBars | Not a conflict as long as only Ellesmere draws the bars. Avoid loading a Naowh bar set and a GSE bar override onto the same buttons. |

## Fine together

No overlap worth acting on: BugGrabber + BugSack, CombatMode, EasyMarksForever, ForeverForge, GSE (all parts), OPie, OpenMap, HandyNotes (with Questie icons), Syndicator, zTalentPlanner, EllesmereUI's frames, nameplates, cooldowns, damage meters and data bars, NaowhForever_Combat, Discovery and Professions.

**Optional:** `QuestieTrace` is a debugging helper; untick it unless asked to send Questie logs.

## The black minimap flash

Earlier I suspected Lueur of making the minimap flash black every 5 to 10 seconds. I couldn't find a report of this online, so this is a guess at the likely cause and a way to test it:

1. Lueur's optional minimap gathering icons, GatherLite's node pins, and Questie/HandyNotes pins all draw on a minimap that EllesmereUI reshapes and skins. Repeated redraws on a refresh timer could show as a flash.
2. **Test:** turn off Lueur's minimap icons (`/lueur`), `/reload`, watch for a few minutes.
3. Still flashing? Disable Lueur entirely (it restores the game settings it changed), `/reload`, and watch again. Then try with GatherLite off, then Questie minimap icons off, one at a time.
4. Whichever change stops it is the culprit. BugSack may also catch an error each time it flashes.

## Suggested order

1. Questie tracker off, MoveAny limited to non-Ellesmere frames, Lueur minimap icons off. `/reload`.
2. Choose one each for bags, chat, dialog keys. Untick the losers.
3. Clean up duplicates: trainer, journal, BiS, auction, auto-repair/sell, buff reminders, glows.
4. Watch BugSack for a session to catch anything left.
