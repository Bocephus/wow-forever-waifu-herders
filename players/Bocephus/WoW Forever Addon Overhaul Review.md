---
tags: [gaming, wow-forever, addons, review]
created: 2026-12-01
updated: 2027-01-01
---

# WoW Forever: Addon Overhaul Review

The addons I have **enabled right now** (Jan 1, 2027), checked for duplicates and overlapping features, with a CurseForge link for each one. This replaces the Dec 1 plan to swap EllesmereUI for individual addons: EllesmereUI is back as the base UI. Related: [WoW Forever Addon Conflicts](WoW%20Forever%20Addon%20Conflicts.md) (module-by-module EllesmereUI settings).

**Verdict:** nothing is listed twice, and the main conflicts are sorted. What's left are smaller overlaps, where I can turn off a repeated option when it bothers me.

> [!warning] How sure is this?
> Feature descriptions come from each addon's CurseForge page (Polestar's from GitHub), some of them saved copies from October. **Nothing was tested in game.** Overlaps are my reading of the feature lists, not reported conflicts. Familiar addons such as Pawn, MoveAny and Chattynator are described from how they usually work.

## Conflicts already sorted (Dec 22, 2026)

- **Auction prices:** removed Auctionator TSM Bridge, kept Auctionator.
- **Damage predictions:** removed DoesItDie, kept DoesItDiePlus.
- **Chat:** turned off in EllesmereUI and OakUI, so Chattynator owns the chat window.
- **Bags:** turned off in EllesmereUI and OakUI, so Baganator owns the bags.
- **World map:** removed Forever Maps, kept OpenMap with Flightmap and No Dungeon Map.
- **Navigation arrow:** using Polestar's. EasyFind: GPS Navigation and GearQuest Forever can show arrows too, so leave theirs off.
- **Questie's database:** QuestieDB is installed. Update it together with Questie.

## Changed Jan 1, 2027: TSM replaced

**Removed:** TradeSkillMaster, EasyFind: TSM Extension (it requires TSM), EasyFind: Notes Extension (only EasyFind: TSM needed it), Profession Planner and TrackMe. **Added:** the four addons below. **Not tested in game yet.**

| Job | Was | Now |
|---|---|---|
| Crafting queue, materials and disenchanting | TradeSkillMaster | ProfessionsForever |
| Mailing set items to alts | TradeSkillMaster | ForeverMail |
| Sales and gold ledger | TradeSkillMaster, TrackMe | Journalator |
| Leveling professions | Profession Planner | ProfessionsForever's Skill Up Route (`/pf route`) |
| Buying, posting and cancelling auctions | Auctionator, TradeSkillMaster | Auctionator |

- **[ProfessionsForever](https://www.curseforge.com/wow/addons/professionsforever)** (0.15.0, Dec 31): profession window with a crafting queue, shopping list, alt transfers, cooldowns and recipe sources. Open it with `/pf`. It uses Auctionator's prices, Syndicator's alt inventories, Questie's locations and Polestar's arrow, and has an EllesmereUI skin.
- **[Blackwater Forever](https://www.curseforge.com/wow/addons/blackwater-forever)** (0.1.0, Nov 30): keeps Blackwater (neutral) auction prices apart from my faction's and shows both in tooltips. It needs Auctionator, though CurseForge doesn't list it as a dependency.
- **[ForeverMail](https://www.curseforge.com/wow/addons/forevermail)** (2.0.28, Jan 1): replaces the mail window. Rule groups send chosen items to chosen characters, with keep and maximum amounts.
- **[Journalator](https://www.curseforge.com/wow/addons/journalator)** (12.1.7, Dec 7): records auctions, vendor sales, repairs, loot, mail gold and trades. Open it with `/jnr`. Requires Auctionator. List my alts under **Journalator** > **Ignore Transfers** so gold sent between them isn't counted.

To check in game:

- **ForeverMail and ProfessionsForever:** the Transfer Planner's **Mail** and **Collect from Mailbox** buttons still work with ForeverMail's window open.
- **ForeverMail and Journalator:** a sale collected with ForeverMail's **Open All** shows up in `/jnr`.
- **ProfessionsForever and Forever Fishing:** both swap fishing gear, so leave One-Click Fishing unused and check that my normal gear comes back.
- **Price source:** set SellAdvisor and Forever Fishing to Auctionator if either was using TSM.

## Changed Jan 1, 2027: GuildHelper replaces Guild Roster Manager

[GuildHelper](https://www.curseforge.com/wow/addons/guildhelper) (1.0.22, Dec 31) is a guild window with a roster, main and alt detection, guild log, guild bank view, events, group and raid finder, soft reserves and crafting orders. It has no dependencies. Open it with `/guhe` or Shift+J. **Not tested in game yet.**

Guildmates don't need it to appear in the roster, but item level, professions, specs and mains only show for members who also run it.

- **Lost with Guild Roster Manager:** GuildHelper's page doesn't mention a ban list, join and promotion date history, or mass kick and promote macros.
- **GTax Forever:** keep it. GuildHelper's page doesn't mention guild contributions. Both show the guild bank's items.
- **LFG Forever (repeated feature):** both find groups and handle raid invites. Use one for listing and inviting.
- **OneForAll (repeated feature):** both can show guildmates on the world map and find who knows a recipe. Turn the guild map off in one of them.
- **ProfessionsForever:** not a duplicate. GuildHelper handles guild crafting orders, and ProfessionsForever handles my own crafting queue and alts.

## Added Jan 1, 2027: DynamicCam

[DynamicCam](https://www.curseforge.com/wow/addons/dynamiccam) (2.22.1, Dec 3) changes the camera by situation: smoother zoom, an over-the-shoulder view, and focus on enemies or NPCs. It needs no other addons. Open its settings with `/dc`. **Not tested in game yet.**

- **DialogueUI (possible conflict):** both can move the camera when I talk to an NPC. Turn off camera movement in DialogueUI's settings, or turn off DynamicCam's NPC interaction situation.
- **OneForAll:** its **Farther camera zoom** option also changes zoom. Leave it off and set zoom in DynamicCam.

## Added Dec 30, 2026: HunterPetSpells and Ellesmere Pet Plus

Both are for hunters only and made for WoW Forever. **Not tested in game yet.**

[HunterPetSpells](https://www.curseforge.com/wow/addons/hunterpetspells) (1.1.0, Nov 19) tracks which pet abilities and ranks I've learned: all 23 taught by wild beasts, plus the Pet Trainer ones. It alerts me when I learn a new one. Open it with `/petspells` or `/hps`; `/petspells config` opens the settings. CurseForge lists LibDBIcon-1.0 as a required dependency.

- **Hunter Pet Atlas:** the Atlas lists every ability and which beasts teach it, and HunterPetSpells shows which ones I'm missing. They work as a pair: find the gap in HunterPetSpells, then the beast in the Atlas.
- **HunterSuite (repeated feature):** both have a low ammo warning. Keep HunterSuite's, which also estimates how many minutes of shooting are left, and turn off the ammo icon in HunterPetSpells.
- **Minimap button:** hide it with `/petspells minimap` if the minimap gets crowded.

[Ellesmere Pet Plus](https://www.curseforge.com/wow/addons/ellesmere-pet-plus) (1.2.0, Dec 16) adds an XP bar to EllesmereUI's pet frame, with XP per hour and time to next level on hover, and shows pet happiness as an icon, a coloured border or both. Open it with `/petplus`, or **Pet Frame Plus** at the bottom of EllesmereUI's sidebar.

- **EllesmereUI:** required, with the **Unit Frames** module and its pet frame turned on. Hover text, click-to-feed, size and position stay in EllesmereUI under **Unit Frames** > **Pet** > **Pet Happiness**.
- **HunterSuite and Hunter Pet Atlas (repeated feature):** HunterSuite's Pet Card also shows happiness and feeds on click, and the Atlas has a hunger alert with its own Feed button. Use Ellesmere Pet Plus for the XP bar and the happiness border, and HunterSuite for feeding and warnings.
- **EUI Pet XP Bar:** Ellesmere Pet Plus replaces it. It isn't on my list, but running both would show two bars.

## Added Dec 26, 2026: Forever Dungeon Routes

[Forever Dungeon Routes](https://www.curseforge.com/wow/addons/forever-dungeon-routes) (1.8.0, Dec 24) draws a route, boss order and tips on maps of all 34 Forever dungeons and raids, ticks bosses off as they die, shows quest goals on the dungeon map, and adds animated guides for 23 raid bosses. It has no dependencies. Open it with `/fdr`; settings are behind its gear button.

**Tested in game Dec 26: it works without issue** alongside the rest of the list. Nothing in my list does the same thing outright, but it overlaps with four addons:

- **DungeonJournal and OpenMap - No Dungeon Map:** DungeonJournal already shows dungeon maps with bosses and quests, and No Dungeon Map hands dungeon maps to DungeonJournal instead of OpenMap. Forever Dungeon Routes also draws dungeon maps, but in testing they didn't clash. Keep DungeonJournal for its loot lists and the EasyFind extension.
- **Questie:** both mark quest objectives inside dungeons. Turn off quest goals in one of them if the dungeon map gets crowded.
- **Polestar and EasyFind: GPS Navigation:** Forever Dungeon Routes has an experimental position arrow on the dungeon map. It's off by default and only works inside dungeons, so leave it off unless I want it.
- **AtlasLoot:** no loot overlap. Forever Dungeon Routes covers routes and fights, AtlasLoot covers raid loot and BiS lists.

Its minimap button joins the others on EllesmereUI's minimap.

## Overlapping features

These can run together, but they repeat each other. Pick one for each job and turn the option off in the rest.

| Job | Addons | Suggestion |
|---|---|---|
| Auction prices in tooltips | Auctionator, Blackwater Forever, Journalator, SellAdvisor | Not duplicates: Blackwater Forever splits Auctionator's price into home and neutral, Journalator shows my own past prices, and SellAdvisor gives advice. Turn lines off if tooltips get crowded. |
| Mailbox | ForeverMail, ProfessionsForever | Use ForeverMail for set items and opening mail, and ProfessionsForever's Transfer Planner for materials its crafting queues need. |
| Disenchant advice | ProfessionsForever, SellAdvisor | Both advise in tooltips. Keep one. |
| Profession cooldowns | ProfessionsForever, AltStable | Both track cooldowns on alts and alert when they're ready. Keep one set of alerts. |
| Recipe sources | ProfessionsForever, AltStable, What's Training? | Harmless. What's Training? adds its tab to the standard professions window, so I may not see it in ProfessionsForever's. |
| Fishing | Forever Fishing, ProfessionsForever (One-Click Fishing) | Both swap gear and apply lures. Use Forever Fishing and leave One-Click Fishing unused. |
| Whispers | Whisper Messenger, Chattynator | Fine together. Use Whisper Messenger's "hide from default chat" option so whispers don't show twice. |
| Gear upgrades and BiS | Pawn, GearQuest Forever, Polestar, DoesItDiePlus, AtlasLoot | The first four add upgrade arrows, and AtlasLoot adds BiS lines to tooltips. Keep **Pawn** for arrows (EasyFind's Pawn extension needs it). Keep GearQuest only for finding where gear comes from. |
| Item tooltips | TipTac, EllesmereUI tooltip reskin, SellAdvisor, ItemTooltipProfessionIcons, ProfessionsForever, AltStable, DoesItDiePlus, AtlasLoot, Attune | Let TipTac style the tooltip and turn off EllesmereUI's tooltip reskin. The rest add lines, so trim whichever I don't read. |
| Buff reminders | Manners, Glowing Bars, EllesmereUI AuraBuff Reminders, HunterSuite, ShamanPower | Pick one general addon. Manners also buffs other players, so it's the best fit. Leave class reminders to HunterSuite and ShamanPower. |
| Action button glows | Glowing Bars, DoesItDiePlus, EllesmereUI Action Bars | Use one. Glowing Bars' page only mentions Blizzard's own bars, so check that it works on EllesmereUI's. |
| Nameplate extras | EllesmereUI Nameplates, Aggro Gauge, DoesItDiePlus | EllesmereUI draws the plates and the other two add to them. Turn off extras if plates get crowded. |
| Quest pins and tracker | Questie, Polestar, EllesmereUI Quest Tracker, Forever Dungeon Routes (dungeons only) | Turn off quest map markers in Questie or Polestar. Use only one tracker. Inside dungeons, Forever Dungeon Routes also marks quest goals. |
| Auto accept / turn in | Polestar, Questie, DialogueUI, EllesmereUI QoL | Turn it on in **one** place. Polestar makes sense while following its guides. |
| Dungeon info | DungeonJournal, AtlasLoot, Attune, Forever Dungeon Routes | DungeonJournal and AtlasLoot both list boss loot. Keep DungeonJournal (OpenMap - No Dungeon Map and an EasyFind extension use it). Keep AtlasLoot only for raid loot and BiS lists. Attune tracks attunements, so it's separate. Forever Dungeon Routes adds routes, boss order and raid boss guides, but no loot. |
| Dungeon maps | DungeonJournal, Forever Dungeon Routes, OpenMap (blocked by No Dungeon Map) | Fine together: no clash when tested on Dec 26. See "Added Dec 26, 2026" above. |
| Sell or keep advice | SellAdvisor, Loot Triage | Different moments: SellAdvisor advises in tooltips, Loot Triage helps when bags are full. Keep both, or drop Loot Triage if bags rarely fill. |
| Gathering nodes | GatherLite, Lueur | Keep GatherLite for nodes and leave Lueur's optional minimap icons off (`/lueur`). |
| Pet happiness and feeding | HunterSuite, Hunter Pet Atlas, Ellesmere Pet Plus (on EllesmereUI's pet frame) | All three show or warn about happiness. Use HunterSuite for feeding and warnings, the Atlas for finding pets, and Ellesmere Pet Plus for the pet XP bar and happiness border. |
| Pet abilities | HunterPetSpells, Hunter Pet Atlas | Not a duplicate: HunterPetSpells tracks what I've learned, the Atlas shows which beasts teach it. |
| Ammo warning | HunterSuite, HunterPetSpells | Keep HunterSuite's and turn off the ammo icon in HunterPetSpells. |
| Notes | ForeverNotes, Social Diary | Both can keep notes on players. Pick one place for player notes. |
| Trainer alerts | What's Training?, Talents Forever, ShamanPower | Keep What's Training? and turn off the trainer card in Talents Forever and the reminder in ShamanPower. |
| Gold and history | Journalator, GTax Forever, AltStable | Journalator covers sales, income and spending, GTax covers guild contributions, AltStable compares alts. Drop any I don't open. |
| Alt inventories | AltStable, Syndicator, ProfessionsForever | All track bags and banks on alts. Syndicator has to stay for Baganator, and ProfessionsForever reads from it. |
| Group finder and raid invites | LFG Forever, GuildHelper | Use one for listing groups and sending raid invites. |
| Guildmates on the map | GuildHelper, OneForAll | Turn it on in one. OneForAll's only shows members who use OneForAll or OpenMap. |
| Guild recipes | GuildHelper, OneForAll | Both find which guildmates know a recipe. GuildHelper also takes crafting orders. |
| Camera | DynamicCam, DialogueUI, OneForAll | Let DynamicCam control the camera. Turn off camera movement in DialogueUI and **Farther camera zoom** in OneForAll. |
| Moving frames | MoveAny, EllesmereUI (Unlock Mode), OakUI's Edit Mode layout | Use MoveAny only for frames EllesmereUI doesn't control. |
| Macros | GSE, Ronin, Macro Toolkit | Not a duplicate: Ronin supplies sequences to GSE, and Macro Toolkit edits normal macros. |

## Alert and invite settings

Which addon handles each one, so the same alert doesn't show twice.

| Feature | Handled by | In the other addon |
|---|---|---|
| Auto accept group invites (friends and guild) | **OneForAll** | EllesmereUI has the option too, but I couldn't find its Friends List settings |
| Low durability warning | **EllesmereUI** | Leave off in OneForAll |
| Time left while crafting | **EllesmereUI** | Leave off in OneForAll |

Type `/eui` to open EllesmereUI's settings.

**Low durability warning**

1. Open **Quality of Life**, then the **QoL** tab.
2. Turn on **Low Durability Warning**. It only warns out of combat.
3. Use the cog beside it to adjust the warning.

**Time left while crafting**

1. Open **Resource Bars**, then the **Cast Bar** tab.
2. Under **LAYOUT**, check that **Enable Player Cast Bar** is on.
3. Set **Craft Batches** to **Full Time Text** (the timer counts down the whole batch) or **Merge Bar** (one bar fills across the whole batch).

If I use the small cast bar under the player frame instead, the setting is **Full Craft Time**, in the cog beside the cast bar's duration text under **Unit Frames** > **Player**.

## Fine together

- **EllesmereUI and OakUI:** OakUI installs layouts into EllesmereUI and requires it.
- **Baganator, BaganatorPlus and Syndicator:** BaganatorPlus adds item locking, and Syndicator is the data backend.
- **OpenMap - No Dungeon Map:** it exists to stop OpenMap and DungeonJournal fighting over the map. Keep it while I run both. Forever Dungeon Routes also draws dungeon maps and works alongside them (tested Dec 26).
- **Polestar Guides and Polestar Arcade:** the Arcade is only minigames for flights, so it's safe to remove.
- **Masque, OPie and OPie Masque** work as a set.
- **BugGrabber and BugSack** are a pair. AddonProfiler is only needed when checking what's slow.
- **Class addons:** disable HunterSuite, Hunter Pet Atlas, HunterPetSpells and Ellesmere Pet Plus on non-hunters, and ShamanPower on non-shamans.
- **LayerSwap:** with hosting on, it automatically invites players who ask for a layer. Turn hosting off if I don't want that.

## Enabled addons by type

### Action Bars

- [Glowing Bars](https://www.curseforge.com/wow/addons/glowing-bars): button glows for missing buffs, procs and cooldowns
- [Masque](https://www.curseforge.com/wow/addons/masque): button skins
- [OPie](https://www.curseforge.com/wow/addons/opie): radial menus
- [OPie Masque](https://www.curseforge.com/wow/addons/opie-masque-revived): Masque skins for OPie rings

### Alts and Character Tracking

- [AltStable](https://www.curseforge.com/wow/addons/altstable): gear, professions, gold and lockouts across alts

### Auction and Economy

- [Auctionator](https://www.curseforge.com/wow/addons/auctionator): auction house scanning and posting
- [Blackwater Forever](https://www.curseforge.com/wow/addons/blackwater-forever): separate home and neutral auction prices in tooltips
- [Journalator](https://www.curseforge.com/wow/addons/journalator): auction, vendor and gold ledger
- [SellAdvisor](https://www.curseforge.com/wow/addons/selladvisor): vendor, auction or disenchant advice in tooltips

### Bags and Loot

- [Baganator](https://www.curseforge.com/wow/addons/baganator): combined bags and bank
- [BaganatorPlus](https://www.curseforge.com/wow/addons/baganatorplus): item locking for Baganator
- [Loot Triage](https://www.curseforge.com/wow/addons/loot-triage): shows what to drop when bags are full
- [Syndicator](https://www.curseforge.com/wow/addons/syndicator): inventory data for Baganator

### Chat

- [Chattynator](https://www.curseforge.com/wow/addons/chattynator): chat window replacement
- [Whisper Messenger](https://www.curseforge.com/wow/addons/whisper-messenger): whispers in a messenger-style window

### Class Tools

- [Ellesmere Pet Plus](https://www.curseforge.com/wow/addons/ellesmere-pet-plus): pet XP bar and happiness display for EllesmereUI's pet frame
- [Hunter Pet Atlas](https://www.curseforge.com/wow/addons/hunter-pet-atlas): tameable beasts, spawn maps and pet advice
- [HunterPetSpells](https://www.curseforge.com/wow/addons/hunterpetspells): which pet abilities and ranks I've learned
- [HunterSuite](https://www.curseforge.com/wow/addons/huntersuite): shot timer, range, pet card and reminders
- [ShamanPower](https://www.curseforge.com/wow/addons/shamanpower): totem bar, shields and imbues
- [Talents Forever](https://www.curseforge.com/wow/addons/talents-forever): talent planner
- [What's Training?](https://www.curseforge.com/wow/addons/whats-training): available trainer spells

### Combat

- [Aggro Gauge](https://www.curseforge.com/wow/addons/aggro-gauge): aggro range and threat on nameplates
- [DoesItDiePlus](https://www.curseforge.com/wow/addons/doesitdieplus): damage and healing predictions, glows and tooltips
- [Manners](https://www.curseforge.com/wow/addons/manners): one-click buffs and buff reminders

### Dungeons, Loot Tables and Gear

- [AtlasLoot Forever](https://www.curseforge.com/wow/addons/atlasloot-forever): loot tables and BiS lists
- [Attune](https://www.curseforge.com/wow/addons/attune): attunement progress
- [DungeonJournal](https://www.curseforge.com/wow/addons/dungeonjournal): dungeon bosses, loot and quests
- [Forever Dungeon Routes](https://www.curseforge.com/wow/addons/forever-dungeon-routes): dungeon and raid routes, boss order and raid boss guides
- [GearQuest Forever](https://www.curseforge.com/wow/addons/gearquest-forever): gear recommendations and where to get them
- [Pawn](https://www.curseforge.com/wow/addons/pawn): upgrade comparison

### Group and Guild

- [GTax Forever](https://www.curseforge.com/wow/addons/gtax): guild contributions and gold
- [GuildHelper](https://www.curseforge.com/wow/addons/guildhelper): guild roster, log, bank view, events and crafting orders
- [LFG Forever](https://www.curseforge.com/wow/addons/lfg-forever): group finder filters
- [Social Diary](https://www.curseforge.com/wow/addons/social-diary): log of players I've met

### Instance Layers

- [LayerSwap](https://www.curseforge.com/wow/addons/layer): shows and swaps layers

### Macros

- [GSE](https://www.curseforge.com/wow/addons/gse-gnome-sequencer-enhanced-advanced-macros): macro sequences
- [Macro Toolkit](https://www.curseforge.com/wow/addons/macro-toolkit): macro editor
- [Ronin - GSE Suite](https://www.curseforge.com/wow/addons/ronin): ready-made GSE sequences

### Mail

- [ForeverMail](https://www.curseforge.com/wow/addons/forevermail): mailbox window with rules for sending items to alts

### Maps and Navigation

- [OpenMap](https://www.curseforge.com/wow/addons/openmap): seamless world map
- [OpenMap Flightmap](https://www.curseforge.com/wow/addons/openmap-flightmap): flight master map
- [OpenMap - No Dungeon Map](https://www.curseforge.com/wow/addons/openmap-nodungeonmap): hands dungeon maps to DungeonJournal

### Professions and Gathering

- [Forever Fishing](https://www.curseforge.com/wow/addons/forever-fishing): fishing and cooking tools
- [GatherLite](https://www.curseforge.com/wow/addons/gatherlite): gathering nodes and routes
- [ItemTooltipProfessionIcons](https://www.curseforge.com/wow/addons/itemtooltipprofessionicons): shows which professions use an item
- [Lueur](https://www.curseforge.com/wow/addons/lueur): glow on the object I'm about to interact with
- [ProfessionsForever](https://www.curseforge.com/wow/addons/professionsforever): profession window, crafting queue, shopping list and leveling routes

### Questing and Leveling

- [DialogueUI](https://www.curseforge.com/wow/addons/dialogueui): quest and gossip window
- [Polestar Guides](https://www.curseforge.com/wow/addons/polestar): free 1-60 leveling guides with an arrow
- [Polestar Arcade](https://www.curseforge.com/wow/addons/polestar-arcade): minigames for flights
- [Questie](https://www.curseforge.com/wow/addons/questie): quest data and map icons
- [QuestieDB](https://www.curseforge.com/wow/addons/questiedb): quest database that Questie needs

### Search and Notes

- [EasyFind](https://www.curseforge.com/wow/addons/easyfind): search bar for everything in game
- [EasyFind: DungeonJournal Extension](https://www.curseforge.com/wow/addons/easyfind-dungeonjournal-extension)
- [EasyFind: GPS Navigation Extension](https://www.curseforge.com/wow/addons/easyfind-gps-navigation-extension)
- [EasyFind: Pawn Extension](https://www.curseforge.com/wow/addons/easyfind-pawn-extension)
- [EasyFind: Questie Extension](https://www.curseforge.com/wow/addons/easyfind-questie-extension)
- [ForeverNotes](https://www.curseforge.com/wow/addons/forevernotes): notebook, checklists and player notes

### UI and Tooltips

- [DynamicCam](https://www.curseforge.com/wow/addons/dynamiccam): camera zoom, angle and focus by situation
- [EllesmereUI](https://www.curseforge.com/wow/addons/ellesmereui): full UI (bars, frames, nameplates, minimap and more)
- [MoveAny](https://www.curseforge.com/wow/addons/moveany): moves windows and frames
- [OakUI](https://www.curseforge.com/wow/addons/oakui): layouts for EllesmereUI
- [TipTac Reborn](https://www.curseforge.com/wow/addons/tiptac-reborn): tooltip styling

### Utilities and Debugging

- [AddonProfiler](https://www.curseforge.com/wow/addons/numy-addon-profiler): CPU use per addon
- [BugGrabber](https://www.curseforge.com/wow/addons/bug-grabber): catches errors
- [BugSack](https://www.curseforge.com/wow/addons/bugsack): shows caught errors
- [OneForAll](https://www.curseforge.com/wow/addons/oneforall-forever): modular helpers, used for auto accepting group invites

## What changed since the Dec 1-2 list

- **Added:** Aggro Gauge, AddonProfiler, Attune, Auctionator, DoesItDiePlus, DungeonJournal, EllesmereUI, ForeverNotes, GatherLite, GTax Forever, Hunter Pet Atlas, HunterSuite, LayerSwap, LFG Forever, OakUI, OneForAll, OpenMap Flightmap, OpenMap - No Dungeon Map, OPie Masque, Polestar Guides, Polestar Arcade, Ronin, SellAdvisor, ShamanPower, Talents Forever, Whisper Messenger
- **No longer enabled:** AdvancedInterfaceOptions, Details!, DoesItDie, Dominos, EasyFind: Notes Extension, EasyFind: RestedXP, EasyFind: TSM, Forever Dungeon Quest Journal, ForeverAuras, GatherMate2, Guild Roster Manager, Leatrix Plus, MinimapButtonButton, OpenMap - Minimap, OpenMap Tweaks, Platynator, Quartz Redux, RestedXP Guide, RestedXP Professions, RestedXP-Navigator, Shadowed Unit Frames Redux, Shortest Path Forever, Spoken and its audio packs, Titan Panel, TradeSkillMaster, zTalentPlanner
