# Hyrule Journal

**A completion tracker for *The Legend of Zelda: Ocarina of Time* (remake) that reads your save file and shows exactly what you have and what is still missing.**

Hyrule Journal is a single HTML file. Open it in any modern browser, load your save, and it shows your progress: every Gold Skulltula, every Piece of Heart, items, songs, masks, bosses and quests, plus an interactive map of Hyrule.

Everything runs locally in your browser. Your save is never uploaded anywhere.

> Unofficial fan project. Not affiliated with or endorsed by Nintendo. It only **reads** saves; it never modifies them.

---

## Features

- **Overall completion.** A Triforce splits your progress into Power (items, equipment, upgrades), Wisdom (stones, medallions, songs, quests) and Courage (masks, trading, hearts).
- **Save overview.** Shows the save thumbnail and location, hearts, rupees and wallet capacity, magic (including double magic), equipped sword and shield, and the current story objective.
- **Inventory and quest status.** Items, ocarinas, songs, Spiritual Stones, medallions, swords, shields, tunics, boots, strength and scale upgrades, masks and both trading sequences.
- **Ammo and bottles.** Counts and capacities for bombs, Deku seeds, sticks and nuts, plus all five bottle slots.
- **100% checklist (273 entries in 15 categories).**
  - **All 100 Gold Skulltulas**, each one read individually from the save, with area, location and the age needed to reach it.
  - **All 36 Pieces of Heart**, each one read individually from the save.
  - Heart Containers, songs, equipment, items, masks, bottles, Great Fairies, capacity upgrades, stones and medallions, dungeons, bosses, mini-bosses and side quests.
  - Anything the save can confirm is ticked automatically and tagged "from save". Everything else can be ticked by hand, and your ticks are kept in your browser.
  - You can search by name or region and hide completed entries.
- **Interactive map of Hyrule.** You can drag and zoom the map. Each region shows Gold Skulltula, Piece of Heart and Heart Container counters. Click a region to see what it holds and its own completion percentage.
- **"Still missing" list.** Everything left to collect, grouped by type.
- **Discovery mode.** Load a save from right before and right after picking something up, and the app shows exactly what changed. This is how the mappings below were built.
- **Three languages: English (default), Portuguese and Spanish.** Use the buttons at the top to switch. You can also link straight to a language with `#en`, `#pt` or `#es`.

---

## How to use

1. Download `hyrule-journal.html` and open it in Chrome, Edge, Firefox or Safari.
2. Load your save in any of these ways:
   - **Open save folder:** pick the folder that holds your save slots. The app finds `progress.sav` and `caption.sav` on its own. If the folder has several slots, it uses the most recent one.
   - **Open save:** select `progress.sav` and `caption.sav` together (Ctrl or Shift + click).
   - **Drag and drop** both files onto the page.

`caption.sav` is optional. It adds the thumbnail and the place where you saved.

No installation, server or internet connection is needed. Without internet, the page shows a default font for the headings.

---

## Save format notes

These notes are for anyone building tools for this game.

- **Key-value table.** The save is a table of entries. Each entry is identified by the **Murmur3 (32-bit, seed 0)** hash of its name, for example `IsGet.Item_Hookshot`, and has a type: bool, int, float, enum, string, array, binary, and so on.
- **Items.** Items use `IsGet.<ActorName>`, for example `IsGet.Item_Medal_Forest`, `IsGet.Armor_Adult_HoverBoot` or `IsGet.Item_Melody_ZeldaLullaby`.
- **Equipment and stats.** These sit under `PlayerStatus.*`, for example `PlayerStatus.MaxLife` (in quarter hearts), `PlayerStatus.CurrentRupee`, `PlayerStatus.MP` and `PlayerStatus.EquipWeapon`.
- **Enemy counters.** `DefeatedEnemyNum.Enemy_*` counts how many of each enemy you have defeated, for example `Enemy_DungeonBoss_Gohma` or `Enemy_Skulltula_Gold`.
- **Gold Skulltulas.** They live in the **Bool64bitKey list** at the end of the file. Each collected Skulltula adds a **pair of 64-bit keys, `k` and `k + 2`**. The number of pairs always matched the in-game token count.
- **Pieces of Heart.** These are a mix: world pickups add one 64-bit key, events use named bools such as `SubEvent_FindRichard_GetHeartPiece`, and chest pieces use the chest's opened flag.
- **Mapping method.** The individual Skulltula and Piece of Heart mappings were made by marking one entry at a time in a save editor, applying the change, and comparing the automatic backups in order.

---

## Known limitations

- **Not read from the save yet:**
  - **Items:** Lens of Truth.
  - **Mini-bosses:** Big Octo, Flare Dancer, Dark Link, Iron Knuckle and Nabooru-Knuckle.
  - **Dungeons:** Gerudo Training Ground.
  - **Side quests:** Anju's Cuccos and the Running Man race.
  - **Bottles:** the contents of bottles B to E.

  You can still tick these by hand.
- **Estimated from enemy counters:** some mini-bosses and two dungeons (Bottom of the Well and Ice Cavern) are marked when the matching enemy is defeated. For example, defeating any Stalfos ticks the Forest Temple's Stalfos.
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
