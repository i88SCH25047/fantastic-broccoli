# SOURCES

This file lists the data sources used to build `BLACK_OPS_ARCHIVE` and the
method used to retrieve them.

Date: 2026-12-03

---

## Primary source

**Call of Duty Wiki** — `https://callofduty.fandom.com`

The wiki is the primary source for all campaign mission, Zombies map, BO3
multiplayer map, and weapon reference content in this archive. Content is
retrieved through the live browser tab on the wiki and the MediaWiki API
(`/api.php`).

Retrieval method:
- Live browser tab verified on `callofduty.fandom.com`.
- `/api.php` used for page-parse and revisions queries (HTTP 200).
- Categorymembers queries used on the discovered weapon-type categories to
  build the weapon indices.
- In-page JS helper `window.__ARCH` (with `api()`, `download()`, and
  campaign/zombies/MP/weapon generators) used to fetch pages, render
  structured Markdown, and download docs as browser files.
- Browser download pipeline: page fetch → blob → `<a download>` →
  `browser.files.list` → `browser.files.get` → copy into repo.

---

## Wiki pages used — BO1 campaign missions

Each BO1 campaign mission `.md` is a wiki extract. Source pages include:

- `Call_of_Duty:_Black_Ops` (overview) and per-mission wiki pages.

Mission files:

| File | Source page |
|---|---|
| `BO1/CAMPAIGN/MISSIONS/01_Operation_40.md` | Operation 40 (wiki) |
| `BO1/CAMPAIGN/MISSIONS/02_Vorkuta_(level).md` | Vorkuta (wiki) |
| `BO1/CAMPAIGN/MISSIONS/03_U.S.D.D..md` | U.S.D.D. (wiki) |
| `BO1/CAMPAIGN/MISSIONS/04_Executive_Order.md` | Executive Order (wiki) |
| `BO1/CAMPAIGN/MISSIONS/05_S.O.G..md` | S.O.G. (wiki) |
| `BO1/CAMPAIGN/MISSIONS/06_The_Defector.md` | The Defector (wiki) |
| `BO1/CAMPAIGN/MISSIONS/07_Numbers.md` | Numbers (wiki) |
| `BO1/CAMPAIGN/MISSIONS/08_Project_Nova.md` | Project Nova (wiki) |
| `BO1/CAMPAIGN/MISSIONS/09_Victor_Charlie.md` | Victor Charlie (wiki) |
| `BO1/CAMPAIGN/MISSIONS/10_Crash_Site_(Black_Ops).md` | Crash Site (Black Ops) (wiki) |
| `BO1/CAMPAIGN/MISSIONS/11_WMD_(mission).md` | WMD (mission) (wiki) |
| `BO1/CAMPAIGN/MISSIONS/12_Payback.md` | Payback (wiki) |
| `BO1/CAMPAIGN/MISSIONS/13_Rebirth.md` | Rebirth (wiki) |
| `BO1/CAMPAIGN/MISSIONS/14_Redemption.md` | Redemption (wiki) |
| `BO1/CAMPAIGN/MISSIONS/15_Revelations_(mission).md` | Revelations (mission) (wiki) |

---

## Wiki pages used — BO2 campaign missions

| File | Source page |
|---|---|
| `BO2/CAMPAIGN/MISSIONS/01_Pyrrhic_Victory.md` | Pyrrhic Victory (wiki) |
| `BO2/CAMPAIGN/MISSIONS/02_Suffer_With_Me.md` | Suffer With Me (wiki) |
| `BO2/CAMPAIGN/MISSIONS/03_Achilles'_Veil.md` | Achilles' Veil (wiki) |
| `BO2/CAMPAIGN/MISSIONS/04_Cordis_Die_(mission).md` | Cordis Die (mission) (wiki) |
| `BO2/CAMPAIGN/MISSIONS/05_Karma.md` | Karma (wiki) |
| `BO2/CAMPAIGN/MISSIONS/06_Old_Wounds.md` | Old Wounds (wiki) |
| `BO2/CAMPAIGN/MISSIONS/07_Strike_Force.md` | Strike Force (wiki) |
| `BO2/CAMPAIGN/MISSIONS/08_Celerium_(mission).md` | Celerium (mission) (wiki) |
| `BO2/CAMPAIGN/MISSIONS/09_Judgment_Day.md` | Judgment Day (wiki) |
| `BO2/CAMPAIGN/MISSIONS/10_Odysseus.md` | Odysseus (wiki) |
| `BO2/CAMPAIGN/MISSIONS/11_Time_and_Fate.md` | Time and Fate (wiki) |

---

## Wiki pages used — BO3 campaign missions

| File | Source page |
|---|---|
| `BO3/CAMPAIGN/MISSIONS/01_Life.md` | Life (wiki) |
| `BO3/CAMPAIGN/MISSIONS/02_In_Darkness.md` | In Darkness (wiki) |
| `BO3/CAMPAIGN/MISSIONS/03_Provocation.md` | Provocation (wiki) |
| `BO3/CAMPAIGN/MISSIONS/04_Sand_Castle.md` | Sand Castle (wiki) |
| `BO3/CAMPAIGN/MISSIONS/05_Lotus_Towers.md` | Lotus Towers (wiki) |
| `BO3/CAMPAIGN/MISSIONS/06_Vengeance_(level).md` | Vengeance (level) (wiki) |
| `BO3/CAMPAIGN/MISSIONS/07_Rise_&_Fall.md` | Rise & Fall (wiki) |
| `BO3/CAMPAIGN/MISSIONS/08_Demon_Within.md` | Demon Within (wiki) |
| `BO3/CAMPAIGN/MISSIONS/09_Hypocenter.md` | Hypocenter (wiki) |
| `BO3/CAMPAIGN/MISSIONS/10_New_World.md` | New World (wiki) |
| `BO3/CAMPAIGN/MISSIONS/11_Black_Ops_(level).md` | Black Ops (level) (wiki) |

---

## Wiki pages used — BO1 Zombies maps

| File | Source page |
|---|---|
| `BO1/ZOMBIES/Ascension/MAP.md` | Ascension (wiki) |
| `BO1/ZOMBIES/Call_of_the_Dead/MAP.md` | Call of the Dead (wiki) |
| `BO1/ZOMBIES/Dead_Ops_Arcade/MAP.md` | Dead Ops Arcade (wiki) |
| `BO1/ZOMBIES/Der_Riese/MAP.md` | Der Riese (wiki) |
| `BO1/ZOMBIES/Five/MAP.md` | Five (wiki) |
| `BO1/ZOMBIES/Kino_der_Toten/MAP.md` | Kino der Toten (wiki) |
| `BO1/ZOMBIES/Moon/MAP.md` | Moon (wiki) |
| `BO1/ZOMBIES/Nacht_der_Untoten/MAP.md` | Nacht der Untoten (wiki) |
| `BO1/ZOMBIES/Shangri-La/MAP.md` | Shangri-La (wiki) |
| `BO1/ZOMBIES/Shi_No_Numa/MAP.md` | Shi No Numa (wiki) |
| `BO1/ZOMBIES/Verrückt/MAP.md` | Verrückt (wiki) |

Note: The BO1 Zombies Verrückt wiki page is `Verrückt`; the wiki also exposes
`Verruckt` as a redirect. The two are not conflated when citing source pages.

---

## Wiki pages used — BO2 Zombies maps

| File | Source page |
|---|---|
| `BO2/ZOMBIES/Borough/MAP.md` | Borough (wiki) |
| `BO2/ZOMBIES/Buried/MAP.md` | Buried (wiki) |
| `BO2/ZOMBIES/Bus_Depot/MAP.md` | Bus Depot (wiki) |
| `BO2/ZOMBIES/Cell_Block/MAP.md` | Cell Block (wiki) |
| `BO2/ZOMBIES/Die_Rise/MAP.md` | Die Rise (wiki) |
| `BO2/ZOMBIES/Diner/MAP.md` | Diner (wiki) |
| `BO2/ZOMBIES/Farm/MAP.md` | Farm (wiki) |
| `BO2/ZOMBIES/Mob_of_the_Dead/MAP.md` | Mob of the Dead (wiki) |
| `BO2/ZOMBIES/Nuketown_Zombies/MAP.md` | Nuketown Zombies (wiki) |
| `BO2/ZOMBIES/Origins/MAP.md` | Origins (wiki) |
| `BO2/ZOMBIES/Town/MAP.md` | Town (wiki) |
| `BO2/ZOMBIES/TranZit/MAP.md` | TranZit (wiki) |

---

## Wiki pages used — BO3 Zombies maps

| File | Source page |
|---|---|
| `BO3/ZOMBIES/Ascension/MAP.md` | Ascension (wiki) |
| `BO3/ZOMBIES/Der_Eisendrache/MAP.md` | Der Eisendrache (wiki) |
| `BO3/ZOMBIES/Gorod_Krovi/MAP.md` | Gorod Krovi (wiki) |
| `BO3/ZOMBIES/Kino_der_Toten/MAP.md` | Kino der Toten (wiki) |
| `BO3/ZOMBIES/Moon/MAP.md` | Moon (wiki) |
| `BO3/ZOMBIES/Nacht_der_Untoten/MAP.md` | Nacht der Untoten (wiki) |
| `BO3/ZOMBIES/Origins/MAP.md` | Origins (wiki) |
| `BO3/ZOMBIES/Revelations_(map)/MAP.md` | Revelations (map) (wiki) |
| `BO3/ZOMBIES/Shadows_of_Evil/MAP.md` | Shadows of Evil (wiki) |
| `BO3/ZOMBIES/Shangri-La/MAP.md` | Shangri-La (wiki) |
| `BO3/ZOMBIES/Shi_No_Numa/MAP.md` | Shi No Numa (wiki) |
| `BO3/ZOMBIES/The_Giant/MAP.md` | The Giant (wiki) |
| `BO3/ZOMBIES/Verrückt/MAP.md` | Verrückt (wiki) |
| `BO3/ZOMBIES/Zetsubou_No_Shima/MAP.md` | Zetsubou No Shima (wiki) |

---

## Wiki pages used — BO3 multiplayer maps

All 35 BO3 MP map `.md` files are under `BO3/MULTIPLAYER/MAPS/<map>/MAP.md`.

See `BLACK_OPS_ARCHIVE/BO3/MULTIPLAYER/MAPS/` for the full list.

---

## Wiki categories used — weapons

Weapon indices were built from the real wiki weapon-type categories, discovered
via `Category:Call of Duty: Black Ops Weapons` and its subcats (and the
analogous `...Black Ops II Weapons` / `...Black Ops III Weapons` categories).

Canonical category titles used:

- Assault Rifles
- Submachine Guns
- Shotguns
- Light Machine Guns
- Sniper Rifles
- Specials
- Handguns
- Launchers
- Mounted Weapons
- Single Player Weapons
- Cut Weapons
- Unusable Weapons
- Zombies Weapons (BO2/BO3)
- Attachments

These match the subdirectory names under `BLACK_OPS_ARCHIVE/<game>/WEAPONS/`.

---

## Reference images

Reference images are sourced from the Call of Duty Wiki and used only for
reference. See `ASSET_LICENSES.md` for licensing notes.

Perk-a-Cola reference images are in `assets/perk-a-cola/` (40 `.webp` files)
plus `Juggernog_WunderfizzIcon_BOCW.webp` at the repo top level.

---

## Reference baseline (context only, not modified)

- `MAX-3.zip` — present in the repo at
  `https://raw.githubusercontent.com/i88SCH25047/fantastic-broccoli/main/MAX-3.zip`
  as context only.

---

## Not a source

The following are not data sources for the archive and are not modified:

- `MAX-3.zip`
- `Max-N-N.zip`
- `claude-N-N.zip`
- `CH-DE.json` (proxy config, not archive content)
- `.split_manifest.ps1` (helper)

---

## Retrieval date

All wiki extracts in this archive were retrieved on 2026-12-03, unless a file's
own header states otherwise.
