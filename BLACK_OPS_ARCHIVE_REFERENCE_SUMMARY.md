# BLACK_OPS_ARCHIVE — Reference Summary

A descriptive summary of the entire `BLACK_OPS_ARCHIVE` reference collection,
with descriptions of every major directory and file.

Date: 2026-12-03

---

## About this file

This file describes the whole archive: what each directory and file contains,
how the pieces fit together, and the honest statistics computed from disk. It
is the single place to look for a high-level map of the archive.

For structure and conventions, see `BLACK_OPS_ARCHIVE/IMPLEMENTATION_GUIDE.md`.
For per-item work status, see `RESEARCH_STATUS.md` (repo top level).
For sources, see `BLACK_OPS_ARCHIVE/SOURCES.md`.
For licensing notes, see `BLACK_OPS_ARCHIVE/ASSET_LICENSES.md`.
For defects, see `BLACK_OPS_ARCHIVE/BUGS_AND_REQUIRED_FIXES.md`.

---

## Repository root (outside the archive)

| File / directory | Description |
|---|---|
| `BLACK_OPS_ARCHIVE/` | The reference collection itself (see below). |
| `RESEARCH_STATUS.md` | Tracks per-item research status (NOT STARTED / IN PROGRESS / COLLECTED / VERIFIED / INCOMPLETE / BLOCKED). |
| `BLACK_OPS_ARCHIVE_REFERENCE_SUMMARY.md` | This file — descriptive summary of the whole archive. |
| `Perk-a-Cola-summary.md` | Persian full summary of Perk-a-Cola lore/mechanics (committed at `0de05aa`). |
| `Perk-a-Cola-raw-links.md` | Raw-link index for Perk-a-Cola reference (committed at `0de05aa`). |
| `assets/perk-a-cola/` | 40 reference `.webp` images for Perk-a-Cola (committed at `0de05aa`). |
| `Juggernog_WunderfizzIcon_BOCW.webp` | Top-level Perk-a-Cola icon reference (committed at `0de05aa`). |
| `MAX-3.zip` | Reference baseline present in the repo (context only; not modified). |
| `Max-N-N.zip` | Untracked reference archive (leave alone). |
| `claude-N-N.zip` | Untracked reference archive (leave alone). |
| `CH-DE.json` | Clash/Mihomo proxy config (not archive content; leave alone). |
| `.split_manifest.ps1` | Helper used to split `@@@ARCHIVE_FILE@@@`-delimited manifest downloads (leave alone). |

---

## `BLACK_OPS_ARCHIVE/` — top level

| File / directory | Description |
|---|---|
| `README.md` | Top-level archive README: what's in here, how to read a file, directory layout, important notes, and disk-computed stats. |
| `SOURCES.md` | Lists the Call of Duty Wiki pages used for every mission, map, and weapon, the wiki categories used for weapons, the retrieval method, and the reference images. |
| `ASSET_LICENSES.md` | Licensing notes for wiki text and reference images; general disclaimer. |
| `IMPLEMENTATION_GUIDE.md` | Structure, conventions, Markdown contract, weapon-index JSON contract, data sources, browser download pipeline, splitting helper, and integrity checks. |
| `BUGS_AND_REQUIRED_FIXES.md` | Defect log with 30 entries: symptom / expected / acceptance test. |

---

## `BLACK_OPS_ARCHIVE/BO1/` — Black Ops (2010)

### `BO1/CAMPAIGN/MISSIONS/` — 15 campaign mission files

One Markdown file per BO1 campaign mission. Each file is a wiki extract with a
header block (archive path, game/version, category, source page(s), retrieved,
verification status) followed by the verbatim source extract.

| File | Description |
|---|---|
| `01_Operation_40.md` | BO1 campaign mission 01: Operation 40 |
| `02_Vorkuta_(level).md` | BO1 campaign mission 02: Vorkuta (level) |
| `03_U.S.D.D..md` | BO1 campaign mission 03: U.S.D.D. |
| `04_Executive_Order.md` | BO1 campaign mission 04: Executive Order |
| `05_S.O.G..md` | BO1 campaign mission 05: S.O.G. |
| `06_The_Defector.md` | BO1 campaign mission 06: The Defector |
| `07_Numbers.md` | BO1 campaign mission 07: Numbers |
| `08_Project_Nova.md` | BO1 campaign mission 08: Project Nova |
| `09_Victor_Charlie.md` | BO1 campaign mission 09: Victor Charlie |
| `10_Crash_Site_(Black_Ops).md` | BO1 campaign mission 10: Crash Site (Black Ops) |
| `11_WMD_(mission).md` | BO1 campaign mission 11: WMD (mission) |
| `12_Payback.md` | BO1 campaign mission 12: Payback |
| `13_Rebirth.md` | BO1 campaign mission 13: Rebirth |
| `14_Redemption.md` | BO1 campaign mission 14: Redemption |
| `15_Revelations_(mission).md` | BO1 campaign mission 15: Revelations (mission) |

### `BO1/ZOMBIES/` — 11 Zombies map directories

One directory per BO1 Zombies map, each containing a `MAP.md` with the wiki
extract for that map.

| Directory | Description |
|---|---|
| `Ascension/` | BO1 Zombies map: Ascension |
| `Call_of_the_Dead/` | BO1 Zombies map: Call of the Dead |
| `Dead_Ops_Arcade/` | BO1 Zombies map: Dead Ops Arcade |
| `Der_Riese/` | BO1 Zombies map: Der Riese |
| `Five/` | BO1 Zombies map: Five |
| `Kino_der_Toten/` | BO1 Zombies map: Kino der Toten |
| `Moon/` | BO1 Zombies map: Moon |
| `Nacht_der_Untoten/` | BO1 Zombies map: Nacht der Untoten |
| `Shangri-La/` | BO1 Zombies map: Shangri-La |
| `Shi_No_Numa/` | BO1 Zombies map: Shi No Numa |
| `Verrückt/` | BO1 Zombies map: Verrückt — canonical eszett directory with the cleaned wiki extract (127661 bytes) |

### `BO1/WEAPONS/` — 142 weapon files across 13 categories

One Markdown file per BO1 weapon, organized by the canonical wiki weapon-type
category. Each category directory contains the weapon `.md` files and the game-
level `weapon_index.json` lists them all.

Categories and counts:

| Category | Count |
|---|---|
| `Assault_Rifles/` | 15 |
| `Submachine_Guns/` | 14 |
| `Shotguns/` | 9 |
| `Light_Machine_Guns/` | 6 |
| `Sniper_Rifles/` | 7 |
| `Specials/` | 6 |
| `Handguns/` | 7 |
| `Launchers/` | 5 |
| `Mounted_Weapons/` | 12 |
| `Single_Player_Weapons/` | 26 |
| `Cut_Weapons/` | 6 |
| `Unusable_Weapons/` | 1 |
| `Attachments/` | 33 |

`weapon_index.json` — index of all 142 BO1 weapon `.md` files (filepath,
title, category, game, bytes, sha256).

---

## `BLACK_OPS_ARCHIVE/BO2/` — Black Ops II

### `BO2/CAMPAIGN/MISSIONS/` — 11 campaign mission files

One Markdown file per BO2 campaign mission.

| File | Description |
|---|---|
| `01_Pyrrhic_Victory.md` | BO2 campaign mission 01: Pyrrhic Victory |
| `02_Suffer_With_Me.md` | BO2 campaign mission 02: Suffer With Me |
| `03_Achilles'_Veil.md` | BO2 campaign mission 03: Achilles' Veil |
| `04_Cordis_Die_(mission).md` | BO2 campaign mission 04: Cordis Die (mission) |
| `05_Karma.md` | BO2 campaign mission 05: Karma |
| `06_Old_Wounds.md` | BO2 campaign mission 06: Old Wounds |
| `07_Strike_Force.md` | BO2 campaign mission 07: Strike Force |
| `08_Celerium_(mission).md` | BO2 campaign mission 08: Celerium (mission) |
| `09_Judgment_Day.md` | BO2 campaign mission 09: Judgment Day |
| `10_Odysseus.md` | BO2 campaign mission 10: Odysseus |
| `11_Time_and_Fate.md` | BO2 campaign mission 11: Time and Fate |

### `BO2/ZOMBIES/` — 12 Zombies map directories

One directory per BO2 Zombies map, each containing a `MAP.md`.

| Directory | Description |
|---|---|
| `Borough/` | BO2 Zombies map: Borough |
| `Buried/` | BO2 Zombies map: Buried |
| `Bus_Depot/` | BO2 Zombies map: Bus Depot |
| `Cell_Block/` | BO2 Zombies map: Cell Block |
| `Die_Rise/` | BO2 Zombies map: Die Rise |
| `Diner/` | BO2 Zombies map: Diner |
| `Farm/` | BO2 Zombies map: Farm |
| `Mob_of_the_Dead/` | BO2 Zombies map: Mob of the Dead |
| `Nuketown_Zombies/` | BO2 Zombies map: Nuketown Zombies |
| `Origins/` | BO2 Zombies map: Origins |
| `Town/` | BO2 Zombies map: Town |
| `TranZit/` | BO2 Zombies map: TranZit |

### `BO2/WEAPONS/` — 162 weapon files across 14 categories

Categories and counts:

| Category | Count |
|---|---|
| `Assault_Rifles/` | 14 |
| `Submachine_Guns/` | 10 |
| `Shotguns/` | 7 |
| `Light_Machine_Guns/` | 6 |
| `Sniper_Rifles/` | 6 |
| `Specials/` | 11 |
| `Handguns/` | 9 |
| `Launchers/` | 5 |
| `Mounted_Weapons/` | 8 |
| `Single_Player_Weapons/` | 33 |
| `Cut_Weapons/` | 8 |
| `Unusable_Weapons/` | 2 |
| `Zombies_Weapons/` | 4 |
| `Attachments/` | 27 |

`weapon_index.json` — index of all 162 BO2 weapon `.md` files.

---

## `BLACK_OPS_ARCHIVE/BO3/` — Black Ops III

### `BO3/CAMPAIGN/MISSIONS/` — 11 campaign mission files

One Markdown file per BO3 campaign mission.

| File | Description |
|---|---|
| `01_Life.md` | BO3 campaign mission 01: Life |
| `02_In_Darkness.md` | BO3 campaign mission 02: In Darkness |
| `03_Provocation.md` | BO3 campaign mission 03: Provocation |
| `04_Sand_Castle.md` | BO3 campaign mission 04: Sand Castle |
| `05_Lotus_Towers.md` | BO3 campaign mission 05: Lotus Towers |
| `06_Vengeance_(level).md` | BO3 campaign mission 06: Vengeance (level) |
| `07_Rise_&_Fall.md` | BO3 campaign mission 07: Rise & Fall |
| `08_Demon_Within.md` | BO3 campaign mission 08: Demon Within |
| `09_Hypocenter.md` | BO3 campaign mission 09: Hypocenter |
| `10_New_World.md` | BO3 campaign mission 10: New World |
| `11_Black_Ops_(level).md` | BO3 campaign mission 11: Black Ops (level) |

### `BO3/ZOMBIES/` — 14 Zombies map directories

One directory per BO3 Zombies map, each containing a `MAP.md`.

| Directory | Description |
|---|---|
| `Ascension/` | BO3 Zombies map: Ascension |
| `Der_Eisendrache/` | BO3 Zombies map: Der Eisendrache |
| `Gorod_Krovi/` | BO3 Zombies map: Gorod Krovi |
| `Kino_der_Toten/` | BO3 Zombies map: Kino der Toten |
| `Moon/` | BO3 Zombies map: Moon |
| `Nacht_der_Untoten/` | BO3 Zombies map: Nacht der Untoten |
| `Origins/` | BO3 Zombies map: Origins |
| `Revelations_(map)/` | BO3 Zombies map: Revelations (map) |
| `Shadows_of_Evil/` | BO3 Zombies map: Shadows of Evil |
| `Shangri-La/` | BO3 Zombies map: Shangri-La |
| `Shi_No_Numa/` | BO3 Zombies map: Shi No Numa |
| `The_Giant/` | BO3 Zombies map: The Giant |
| `Verrückt/` | BO3 Zombies map: Verrückt |
| `Zetsubou_No_Shima/` | BO3 Zombies map: Zetsubou No Shima |

### `BO3/MULTIPLAYER/MAPS/` — 35 BO3 multiplayer map directories

One directory per BO3 MP map, each containing a `MAP.md`. Includes core maps
and DLC/variant maps (e.g. `Fringe_Nightfall/`, `Redwood_Snow/`).

| Directory | Description |
|---|---|
| `Aquarium/` | BO3 MP map: Aquarium |
| `Berserk/` | BO3 MP map: Berserk |
| `Breach_(Black_Ops_III)/` | BO3 MP map: Breach |
| `Citadel/` | BO3 MP map: Citadel |
| `Combine/` | BO3 MP map: Combine |
| `Cryogen/` | BO3 MP map: Cryogen |
| `Empire/` | BO3 MP map: Empire |
| `Evac/` | BO3 MP map: Evac |
| `Exodus_(Black_Ops_III)/` | BO3 MP map: Exodus |
| `Firing_Range/` | BO3 MP map: Firing Range |
| `Fringe/` | BO3 MP map: Fringe |
| `Fringe_Nightfall/` | BO3 MP map: Fringe Nightfall (DLC/variant) |
| `Gauntlet_(Black_Ops_III)/` | BO3 MP map: Gauntlet |
| `Havoc_(Black_Ops_III)/` | BO3 MP map: Havoc |
| `Hunted_(Black_Ops_III)/` | BO3 MP map: Hunted |
| `Infection_(map)/` | BO3 MP map: Infection |
| `Jungle_(Black_Ops)/` | BO3 MP map: Jungle |
| `Knockout/` | BO3 MP map: Knockout |
| `Metro/` | BO3 MP map: Metro |
| `Micro/` | BO3 MP map: Micro |
| `Nuk3town/` | BO3 MP map: Nuk3town |
| `Outlaw_(map)/` | BO3 MP map: Outlaw |
| `Redwood_(map)/` | BO3 MP map: Redwood |
| `Redwood_Snow/` | BO3 MP map: Redwood Snow (DLC/variant) |
| `Rift/` | BO3 MP map: Rift |
| `Rise/` | BO3 MP map: Rise |
| `Rumble/` | BO3 MP map: Rumble |
| `Rupture/` | BO3 MP map: Rupture |
| `Skyjacked/` | BO3 MP map: Skyjacked |
| `Slums/` | BO3 MP map: Slums |
| `Spire/` | BO3 MP map: Spire |
| `Splash/` | BO3 MP map: Splash |
| `Stronghold_(Black_Ops_III)/` | BO3 MP map: Stronghold |
| `Summit/` | BO3 MP map: Summit |
| `Verge/` | BO3 MP map: Verge |

### `BO3/WEAPONS/` — 106 weapon files across 14 categories

Categories and counts:

| Category | Count |
|---|---|
| `Assault_Rifles/` | 13 |
| `Submachine_Guns/` | 13 |
| `Shotguns/` | 6 |
| `Light_Machine_Guns/` | 6 |
| `Sniper_Rifles/` | 8 |
| `Specials/` | 6 |
| `Handguns/` | 8 |
| `Launchers/` | 5 |
| `Mounted_Weapons/` | 3 |
| `Single_Player_Weapons/` | 6 |
| `Cut_Weapons/` | 5 |
| `Unusable_Weapons/` | 1 |
| `Zombies_Weapons/` | 4 |
| `Attachments/` | 24 |

`weapon_index.json` — index of all 106 BO3 weapon `.md` files.

---

## Statistics (computed from disk)

These numbers were computed directly from the on-disk tree prior to final
commit.

### Archive `.md` files

| Measure | Value |
|---|---|
| Total `.md` files in `BLACK_OPS_ARCHIVE/` | 519 |
| Total bytes of `.md` files in archive | 4,929,103 |
| BO1 `.md` files | 168 |
| BO2 `.md` files | 185 |
| BO3 `.md` files | 166 |

### Breakdown by type

| Type | BO1 | BO2 | BO3 | Total |
|---|---|---|---|---|
| Campaign missions | 15 | 11 | 11 | 37 |
| Zombies maps | 11 | 12 | 14 | 37 |
| BO3 MP maps | 0 | 0 | 35 | 35 |
| Weapons | 142 | 162 | 106 | 410 |

### Weapon index JSONs

| File | Entries |
|---|---|
| `BO1/WEAPONS/weapon_index.json` | 142 |
| `BO2/WEAPONS/weapon_index.json` | 162 |
| `BO3/WEAPONS/weapon_index.json` | 106 |

---

## What's not in this archive (yet)

See `RESEARCH_STATUS.md` for the current status of each item. In particular,
the following reference areas have not yet been generated from the wiki:

- Optics reference
- HUD / menus reference
- Perks / Pack-a-Punch reference (beyond the Perk-a-Cola summary)
- Mystery Box reference
- GobbleGum reference
- Wonder Weapon / Apothicon reference
- Mode/gameplay-mechanic reference (rounds, points, upgraders)

And the following per-game campaign README/index files are still to create
(one `.md` per mission already exists; a summary per game is pending):

- `BO1/CAMPAIGN/` README/index
- `BO2/CAMPAIGN/` README/index
- `BO3/CAMPAIGN/` README/index

---

## Notes

- BO1, BO2, and BO3 content is strictly segregated. Do not mix them.
- Original and remaster content is kept separate. BO3 Zombies Chronicles
  remasters are not treated as identical to the originals.
- The BO1 Zombies Verrückt directory uses the German eszett character (`ß`)
  in its name, matching the canonical wiki page title `Verrückt`.
- The BO1 Verrückt wiki page is `Verrückt`; the wiki also exposes `Verruckt`
  as a redirect. The two are not conflated when citing source pages.
- Any required field not present in the source extract is marked `UNKNOWN`;
  it is never inferred.
- Reference images are used only for reference; see `ASSET_LICENSES.md`.
