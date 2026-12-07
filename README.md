<p align="center"><img src="docs/favicon.svg" width="96" alt="Hyrule Journal icon"></p>

# Hyrule Journal

**A completion tracker for *The Legend of Zelda: Ocarina of Time* (remake) that reads your save file and shows exactly what you have and what is still missing.**

Hyrule Journal is a single HTML file. Open it in any modern browser, load your save, and it shows your progress: every Gold Skulltula, every Piece of Heart, items, songs, masks, bosses and quests, plus a hand-drawn map of Hyrule and a card you can share with friends.

<p align="center"><a href="https://walfrido-oliveira.github.io/Hyrule-Journal/"><b>▶ Open Hyrule Journal online</b></a><br><sub>walfrido-oliveira.github.io/Hyrule-Journal</sub></p>

Everything runs locally in your browser. Your save is never uploaded anywhere.

> Unofficial fan project. Not affiliated with or endorsed by Nintendo. It only **reads** saves; it never modifies them.

![Overview of a loaded save: Triforce completion, save thumbnail, hearts, rupees and Gold Skulltulas](docs/images/02-overview.png)

---

## Features

- **Overall completion.** A Triforce splits your progress into Power (items, equipment, upgrades), Wisdom (stones, medallions, songs, quests) and Courage (masks, trading, hearts).
- **Save overview.** Shows the save thumbnail and location, hearts, rupees and wallet capacity, magic (including double magic), play time, equipped sword and shield, and the current story objective.
- **Inventory and quest status.** Items, ocarinas, songs, Spiritual Stones, medallions, swords, shields, tunics, boots, strength and scale upgrades, masks and both trading sequences.
- **Your Scarecrow's Song.** The 8 notes you taught Pierre, read from the save and shown as controller buttons (LB, RB, B, X, Y) with the note names.
- **Ammo and bottles.** Counts and capacities for bombs, bombchus, arrows, Deku seeds, sticks, nuts and magic beans, plus all five bottle slots.
- **Dungeon items.** Small keys held, map, compass and boss key for every dungeon, including Gerudo Training Ground, Gerudo's Fortress and Ganon's Castle.
- **Magic Beans.** All 12 soft-soil spots, with the ones where a bean is planted, plus how many beans you bought and still carry.
- **Missions and minigames.** Story steps, side quests and minigames (Fishing Pond, Dampé's race, Horseback Archery, Bombchu Bowling and more), with prize progress such as "1/2 prizes".
- **100% checklist (273 entries in 15 categories).**
  - **All 100 Gold Skulltulas**, each one read individually from the save, with area, location and the age needed to reach it.
  - **All 36 Pieces of Heart**, each one read individually from the save.
  - Heart Containers, songs, equipment, items, masks, bottles, Great Fairies, capacity upgrades, stones and medallions, dungeons, bosses, mini-bosses and side quests (including Bombchu Bowling, read from its three prize flags).
  - Anything the save can confirm is ticked automatically and tagged "from save". Everything else can be ticked by hand, and your ticks are kept in your browser.
  - You can search by name or region and hide completed entries.
- **Map of Hyrule.** An ink-on-parchment map you can drag and zoom. Each region shows a completion ring with its percentage, plus Gold Skulltula, Piece of Heart and Heart Container counters. Click a region to see what it holds.
- **"Still missing" list.** Everything left to collect, grouped by type.
- **Share card.** Turn your save into a 1200×630 image with your screenshot, Triforce completion and key numbers. Copy it to the clipboard, download it as PNG, or share it from your phone.
- **Discovery mode.** Load a save from right before and right after picking something up, and the app shows exactly what changed. This is how the mappings below were built.
- **Three languages: English (default), Portuguese and Spanish.** Use the buttons at the top to switch. You can also link straight to a language with `#en`, `#pt` or `#es`.

---

## How to use

1. Open **[walfrido-oliveira.github.io/Hyrule-Journal](https://walfrido-oliveira.github.io/Hyrule-Journal/)**, or download `hyrule-journal.html` and open it in Chrome, Edge, Firefox or Safari.
2. Load your save in any of these ways:
   - **Open save folder:** pick the folder that holds your save slots. The app finds `progress.sav` and `caption.sav` on its own. If the folder has several slots, it uses the most recent one.
   - **Open save:** select `progress.sav` and `caption.sav` together (Ctrl or Shift + click).
   - **Drag and drop** both files onto the page.

`caption.sav` is optional. It adds the thumbnail and the place where you saved.

![Start screen with the Open save and Open save folder buttons](docs/images/01-load-save.png)

No installation, server or internet connection is needed. Without internet, the page shows a default font for the headings.

---

## A quick tour

### 1. Overview

Right after loading, the top of the page sums up your adventure:

- **Your status:** age, songs, stones, medallions and current objective.
- **Completion:** the Triforce with your overall percentage and the Power, Wisdom and Courage split.
- **Your save:** the thumbnail from `caption.sav` and your hearts, rupees, magic, Gold Skulltulas and equipped gear.

See the screenshot at the top of this page.

### 2. Inventory, quest status and equipment

Owned items are lit and missing ones are greyed out, in the style of the in-game subscreen. Capacity upgrades show their level and how much they hold.

![Inventory panel with owned items lit and missing items greyed out](docs/images/03-inventory.png)

### 3. Map of Hyrule

The map is drawn in ink on parchment, with watercolour washes for fields, desert, forest and water. Drag to pan, and use the mouse wheel or the **+ / −** buttons to zoom. Each region has a completion ring (it turns green with a check mark at 100%) and its Gold Skulltula, Piece of Heart and Heart Container counters. Click a region to zoom in and open its details: area completion and every entry it holds, which you can tick right there.

![Map zoomed in on Kakariko Village, with region counters and the area panel listing its Heart Pieces](docs/images/04-map.png)

### 4. 100% checklist

Pick a category tile to open its list. Entries confirmed by your save are ticked and tagged **from save**. You can tick the rest by hand, search by name or region, or hide what is already done.

![Checklist with category tiles and the Gold Skulltula list, showing entries ticked from the save](docs/images/05-checklist.png)

### 5. Discovery mode

At the bottom of the checklist, open **Discover a Gold Skulltula or Heart Piece**. Load the save from right before and right after a pickup, and the app shows what changed. If the pickup is already mapped, it tells you which one it was. If it isn't, you choose it from the list and get a code to share.

![Discovery mode recognising a Gold Skulltula between two saves](docs/images/06-discovery.png)

### 6. Languages

The app opens in English. Switch to Portuguese or Spanish with the **PT / EN / ES** buttons. The interface, items, songs and regions are translated. The Gold Skulltula and Piece of Heart locations stay in English.

![The app switched to Spanish](docs/images/07-languages.png)

### 7. Share card

Click **Share card** at the top and pick an option:

- **Copy image:** puts the card on your clipboard, ready to paste with Ctrl+V in WhatsApp, Discord or anywhere else.
- **Download PNG:** saves `hyrule-journal-card.png`.
- **Share…:** opens your system's share sheet, where the browser supports sharing images (mostly on phones).

The card uses the language you picked in the app.

![Share card with the save screenshot, Triforce completion and six progress numbers](docs/images/08-share-card.png)

---

## Save format notes

These notes are for anyone building tools for this game.

- **Key-value table.** The save is a table of entries. Each entry is identified by the **Murmur3 (32-bit, seed 0)** hash of its name, for example `IsGet.Item_Hookshot`, and has a type: bool, int, float, enum, string, array, binary, and so on.
- **Items.** Items use `IsGet.<ActorName>`, for example `IsGet.Item_Medal_Forest`, `IsGet.Armor_Adult_HoverBoot` or `IsGet.Item_Melody_ZeldaLullaby`.
- **Equipment and stats.** These sit under `PlayerStatus.*`, for example `PlayerStatus.MaxLife` (in quarter hearts), `PlayerStatus.CurrentRupee`, `PlayerStatus.MP` and `PlayerStatus.EquipWeapon`.
- **Item counts.** Ammo and other stock use `PouchData.<ActorName>.StockNum`, for example `PouchData.Item_Bombchu.StockNum` or `PouchData.Item_Arrow_Normal.StockNum`.
- **Play time.** Stored in seconds as an unsigned int with hash `0xe573f564`. Its growth between saves matches the wall-clock time between them; another counter, `0x3f8d9d86`, grows faster and is not play time.
- **Enemy counters.** `DefeatedEnemyNum.Enemy_*` counts how many of each enemy you have defeated, for example `Enemy_DungeonBoss_Gohma` or `Enemy_Skulltula_Gold`.
- **Gold Skulltulas.** They live in the **Bool64bitKey list** at the end of the file. Each collected Skulltula adds a **pair of 64-bit keys, `k` and `k + 2`**. The number of pairs always matched the in-game token count.
- **Bottles.** Each slot (A to E) has a "bottle present" bool and an enum with its contents. The enum values are Murmur3 hashes of names such as `Empty`, `RedPotion`, `BlueFire`, `Fish`, `Letter`, `BigPoe`, `Poe`, `Bug`, `Fairy` and `HalfMilk`.
- **Dungeon items.** Each dungeon has `DungeonInfo.<Name>.SmallKeyNum` (keys held now), plus `IsGetMap`, `IsGetCompass` and `IsGetBossKey`. Names include `InsideTheDekuTree`, `DodongoCavern`, `InsideJabuJabuBelly`, `BottomOfTheWell`, `GerudoTrainingGround`, `GerudoFortress` and `InsideGanonCastle`.
- **Lens of Truth.** `IsGet.Armor_GlassTruth` and `HavePlayedGetEvent.Armor_GlassTruth`.
- **Scarecrow's Song.** An array of 8 values with hash `0xcc535536`. Each value is the note's pitch in semitones: 4 = D, 7 = F, 11 = A, 13 = B, 16 = high D. Unused saves hold 0.
- **Magic Beans.** One bool per soft-soil spot, `Gimmick_MagicBeanSoil_<place>`, plus `Get_MagicBeans` (beans bought) and `PouchData.Item_MagicBean.StockNum` (beans carried).
- **Pieces of Heart.** These are a mix: world pickups add one 64-bit key, events use named bools such as `SubEvent_FindRichard_GetHeartPiece`, and chest pieces use the chest's opened flag.
- **Mapping method.** The individual Skulltula and Piece of Heart mappings were made by marking one entry at a time in a save editor, applying the change, and comparing the automatic backups in order.

---

## Known limitations

- **House of Skulltula:** marked only at 100 tokens; no flag for the individual rewards (10, 20, 30, 40, 50) has been found yet.
- **Magic Beans:** each soft-soil spot is read from its own flag (`Gimmick_MagicBeanSoil_<place>`), but it is not yet confirmed whether the flag stays on after the plant grows.
- **Bombchu capacity:** the save has no capacity field for Bombchus, so 50 is assumed.
- **Copy image** can be blocked by the browser inside embedded viewers; use **Download PNG** there.
- **Your ticks stay in one browser:** manual ticks are kept in the browser where you made them and don't move between devices.
- **Tested on one build:** the mappings were checked against saves from one version of the remake. Other versions or platforms may differ.

---

## Contributing

Found a mapping that is wrong or missing? You can help in two ways:

- Open an issue with the code that discovery mode gives you, for example `gs27:k07e6e21142cc54d9`.
- Attach a save from right before and right after picking up the item.

---

## Credits

- **[ZeldaOOTRemakeSaveEditor](https://github.com/Cloowney/ZeldaOOTRemakeSaveEditor) by Cloowney.** Its Gold Skulltula and Piece of Heart lists (names, ages and types) and its automatic backups made the individual mappings possible. That editor credits IGN for its location data.
- **Hookshot save editor.** It showed the readable names of many save entries, which confirmed the hashing scheme.
- **Thanks** to everyone who shared saves for testing.

*The Legend of Zelda* and *Ocarina of Time* are trademarks of Nintendo. This project is not affiliated with Nintendo.
