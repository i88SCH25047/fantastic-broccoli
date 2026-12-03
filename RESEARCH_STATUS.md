# Research Status — Black Ops Archive

Status file for the `BLACK_OPS_ARCHIVE` reference collection built from the
Call of Duty Wiki (`callofduty.fandom.com`). This file tracks what has been
retrieved, what still needs work, and which items are blocked.

Date tracked: 2026-12-03

---

## Legend

| Status | Meaning |
|---|---|
| NOT STARTED | No work begun |
| IN PROGRESS | Retrieval/writing started, not yet landed |
| COLLECTED | Verbatim wiki extract written to disk |
| VERIFIED | Extract cross-checked against live wiki |
| INCOMPLETE | Present but missing required fields |
| BLOCKED | Cannot proceed until something is resolved |

Rules applied throughout:
- Any required field not present in the source extract is marked `UNKNOWN`;
  it is never inferred.
- BO1/BO2/BO3 content and original vs remaster content are never mixed.
- One Markdown file per campaign mission; separate directories per Zombies
  map and per BO3 MP map.

---

## Archive-wide summary

| Item | Status | Notes |
|---|---|---|
| Repo remote / branch | — | `origin` = `https://github.com/i88SCH25047/fantastic-broccoli.git`, branch `main`, latest commit `0de05aa` |
| Wiki data source | VERIFIED | Live browser tab on `callofduty.fandom.com`; `/api.php` returns HTTP 200 for page-parse and revisions queries |
| BO1 Verrückt directory corruption | VERIFIED | Resolved at filesystem level; canonical `Verrückt` (eszett) directory holds the cleaned wiki extract |
| Dedupe / corrupt-file checks | IN PROGRESS | Pending before final commit |
| Push verification | NOT STARTED | Pending after final commit |

---

## Campaign missions

| Game | Mission count | Status | Notes |
|---|---|---|---|
| BO1 | 15 | COLLECTED | `BLACK_OPS_ARCHIVE/BO1/CAMPAIGN/MISSIONS/*.md` |
| BO2 | 11 | COLLECTED | `BLACK_OPS_ARCHIVE/BO2/CAMPAIGN/MISSIONS/*.md` |
| BO3 | 11 | COLLECTED | `BLACK_OPS_ARCHIVE/BO3/CAMPAIGN/MISSIONS/*.md` |

---

## Zombies maps

### BO1 Zombies (11 maps)

| Map | File | Status | Notes |
|---|---|---|---|
| Ascension | `BO1/ZOMBIES/Ascension/MAP.md` | COLLECTED | |
| Call of the Dead | `BO1/ZOMBIES/Call_of_the_Dead/MAP.md` | COLLECTED | |
| Dead Ops Arcade | `BO1/ZOMBIES/Dead_Ops_Arcade/MAP.md` | COLLECTED | |
| Der Riese | `BO1/ZOMBIES/Der_Riese/MAP.md` | COLLECTED | |
| Five | `BO1/ZOMBIES/Five/MAP.md` | COLLECTED | |
| Kino der Toten | `BO1/ZOMBIES/Kino_der_Toten/MAP.md` | COLLECTED | |
| Moon | `BO1/ZOMBIES/Moon/MAP.md` | COLLECTED | |
| Nacht der Untoten | `BO1/ZOMBIES/Nacht_der_Untoten/MAP.md` | COLLECTED | |
| Shangri-La | `BO1/ZOMBIES/Shangri-La/MAP.md` | COLLECTED | |
| Shi No Numa | `BO1/ZOMBIES/Shi_No_Numa/MAP.md` | COLLECTED | |
| Verrückt | `BO1/ZOMBIES/Verrückt/MAP.md` | COLLECTED | Canonical eszett directory; cleaned wiki extract on disk |

### BO2 Zombies (12 maps)

| Map | File | Status | Notes |
|---|---|---|---|
| Borough | `BO2/ZOMBIES/Borough/MAP.md` | COLLECTED | |
| Buried | `BO2/ZOMBIES/Buried/MAP.md` | COLLECTED | |
| Bus Depot | `BO2/ZOMBIES/Bus_Depot/MAP.md` | COLLECTED | |
| Cell Block | `BO2/ZOMBIES/Cell_Block/MAP.md` | COLLECTED | |
| Die Rise | `BO2/ZOMBIES/Die_Rise/MAP.md` | COLLECTED | |
| Diner | `BO2/ZOMBIES/Diner/MAP.md` | COLLECTED | |
| Farm | `BO2/ZOMBIES/Farm/MAP.md` | COLLECTED | |
| Mob of the Dead | `BO2/ZOMBIES/Mob_of_the_Dead/MAP.md` | COLLECTED | |
| Nuketown Zombies | `BO2/ZOMBIES/Nuketown_Zombies/MAP.md` | COLLECTED | |
| Origins | `BO2/ZOMBIES/Origins/MAP.md` | COLLECTED | |
| Town | `BO2/ZOMBIES/Town/MAP.md` | COLLECTED | |
| TranZit | `BO2/ZOMBIES/TranZit/MAP.md` | COLLECTED | |

### BO3 Zombies (14 maps)

| Map | File | Status | Notes |
|---|---|---|---|
| Ascension | `BO3/ZOMBIES/Ascension/MAP.md` | COLLECTED | |
| Der Eisendrache | `BO3/ZOMBIES/Der_Eisendrache/MAP.md` | COLLECTED | |
| Gorod Krovi | `BO3/ZOMBIES/Gorod_Krovi/MAP.md` | COLLECTED | |
| Kino der Toten | `BO3/ZOMBIES/Kino_der_Toten/MAP.md` | COLLECTED | |
| Moon | `BO3/ZOMBIES/Moon/MAP.md` | COLLECTED | |
| Nacht der Untoten | `BO3/ZOMBIES/Nacht_der_Untoten/MAP.md` | COLLECTED | |
| Origins | `BO3/ZOMBIES/Origins/MAP.md` | COLLECTED | |
| Revelations | `BO3/ZOMBIES/Revelations_(map)/MAP.md` | COLLECTED | |
| Shadows of Evil | `BO3/ZOMBIES/Shadows_of_Evil/MAP.md` | COLLECTED | |
| Shangri-La | `BO3/ZOMBIES/Shangri-La/MAP.md` | COLLECTED | |
| Shi No Numa | `BO3/ZOMBIES/Shi_No_Numa/MAP.md` | COLLECTED | |
| The Giant | `BO3/ZOMBIES/The_Giant/MAP.md` | COLLECTED | |
| Verrückt | `BO3/ZOMBIES/Verrückt/MAP.md` | COLLECTED | |
| Zetsubou No Shima | `BO3/ZOMBIES/Zetsubou_No_Shima/MAP.md` | COLLECTED | |

---

## BO3 multiplayer maps (35)

All 35 under `BLACK_OPS_ARCHIVE/BO3/MULTIPLAYER/MAPS/<map>/MAP.md`.

| # | Map | Status | Notes |
|---|---|---|---|
| 1 | Aquarium | COLLECTED | |
| 2 | Berserk | COLLECTED | |
| 3 | Breach | COLLECTED | |
| 4 | Citadel | COLLECTED | |
| 5 | Combine | COLLECTED | |
| 6 | Cryogen | COLLECTED | |
| 7 | Empire | COLLECTED | |
| 8 | Evac | COLLECTED | |
| 9 | Exodus | COLLECTED | |
| 10 | Firing Range | COLLECTED | |
| 11 | Fringe | COLLECTED | |
| 12 | Fringe Nightfall | COLLECTED | DLC/variant |
| 13 | Gauntlet | COLLECTED | |
| 14 | Havoc | COLLECTED | |
| 15 | Hunted | COLLECTED | |
| 16 | Infection | COLLECTED | |
| 17 | Jungle | COLLECTED | |
| 18 | Knockout | COLLECTED | |
| 19 | Metro | COLLECTED | |
| 20 | Micro | COLLECTED | |
| 21 | Nuk3town | COLLECTED | |
| 22 | Outlaw | COLLECTED | |
| 23 | Redwood | COLLECTED | |
| 24 | Redwood Snow | COLLECTED | DLC/variant |
| 25 | Rift | COLLECTED | |
| 26 | Rise | COLLECTED | |
| 27 | Rumble | COLLECTED | |
| 28 | Rupture | COLLECTED | |
| 29 | Skyjacked | COLLECTED | |
| 30 | Slums | COLLECTED | |
| 31 | Spire | COLLECTED | |
| 32 | Splash | COLLECTED | |
| 33 | Stronghold | COLLECTED | |
| 34 | Summit | COLLECTED | |
| 35 | Verge | COLLECTED | |

---

## Weapons

### BO1 weapons (142, 13 categories)

| Category | Count | Status |
|---|---|---|
| Assault_Rifles | 15 | COLLECTED |
| Submachine_Guns | 14 | COLLECTED |
| Shotguns | 9 | COLLECTED |
| Light_Machine_Guns | 6 | COLLECTED |
| Sniper_Rifles | 7 | COLLECTED |
| Specials | 6 | COLLECTED |
| Handguns | 7 | COLLECTED |
| Launchers | 5 | COLLECTED |
| Mounted_Weapons | 12 | COLLECTED |
| Single_Player_Weapons | 26 | COLLECTED |
| Cut_Weapons | 6 | COLLECTED |
| Unusable_Weapons | 1 | COLLECTED |
| Attachments | 33 | COLLECTED |

`weapon_index.json` regenerated and staged.

### BO2 weapons (162, 14 categories)

| Category | Count | Status |
|---|---|---|
| Assault_Rifles | 14 | COLLECTED |
| Submachine_Guns | 10 | COLLECTED |
| Shotguns | 7 | COLLECTED |
| Light_Machine_Guns | 6 | COLLECTED |
| Sniper_Rifles | 6 | COLLECTED |
| Specials | 11 | COLLECTED |
| Handguns | 9 | COLLECTED |
| Launchers | 5 | COLLECTED |
| Mounted_Weapons | 8 | COLLECTED |
| Single_Player_Weapons | 33 | COLLECTED |
| Cut_Weapons | 8 | COLLECTED |
| Unusable_Weapons | 2 | COLLECTED |
| Zombies_Weapons | 4 | COLLECTED |
| Attachments | 27 | COLLECTED |

`weapon_index.json` regenerated and staged.

### BO3 weapons (106, 14 categories)

| Category | Count | Status |
|---|---|---|
| Assault_Rifles | 13 | COLLECTED |
| Submachine_Guns | 13 | COLLECTED |
| Shotguns | 6 | COLLECTED |
| Light_Machine_Guns | 6 | COLLECTED |
| Sniper_Rifles | 8 | COLLECTED |
| Specials | 6 | COLLECTED |
| Handguns | 8 | COLLECTED |
| Launchers | 5 | COLLECTED |
| Mounted_Weapons | 3 | COLLECTED |
| Single_Player_Weapons | 6 | COLLECTED |
| Cut_Weapons | 5 | COLLECTED |
| Unusable_Weapons | 1 | COLLECTED |
| Zombies_Weapons | 4 | COLLECTED |
| Attachments | 24 | COLLECTED |

`weapon_index.json` regenerated and staged.

---

## Perk-a-Cola reference

| File | Status | Notes |
|---|---|---|
| `Perk-a-Cola-summary.md` | VERIFIED | Persian full summary, committed at `0de05aa` |
| `Perk-a-Cola-raw-links.md` | VERIFIED | Raw-link index, committed at `0de05aa` |
| `assets/perk-a-cola/*.webp` | VERIFIED | 40 webp images, committed at `0de05aa` |
| `Juggernog_WunderfizzIcon_BOCW.webp` | VERIFIED | Top-level icon, committed at `0de05aa` |

---

## Reference docs still to create (non-campaign / non-Zombies / non-MP)

These are descriptive reference docs that have not yet been generated from the
wiki. Status reflects current work state.

| Doc area | Status | Notes |
|---|---|---|
| Optics reference | NOT STARTED | |
| HUD / menus reference | NOT STARTED | |
| Perks / Pack-a-Punch reference | NOT STARTED | beyond Perk-a-Cola summary above |
| Mystery Box reference | NOT STARTED | |
| GobbleGum reference | NOT STARTED | |
| Apothicon / Wonder Weapon reference | NOT STARTED | |
| Wonder Weapon / Wonder weapon variants | NOT STARTED | |
| Mode/gameplay-mechanic reference (rounds, points, upgraders) | NOT STARTED | |

---

## Meta docs

| File | Status | Notes |
|---|---|---|
| `BUGS_AND_REQUIRED_FIXES.md` | IN PROGRESS | 30 defects planned; symptom / expected / acceptance test |
| `IMPLEMENTATION_GUIDE.md` | IN PROGRESS | Architecture, conventions, data contract |
| `README.md` | IN PROGRESS | Top-level archive README |
| `SOURCES.md` | IN PROGRESS | Wiki source pages and retrieval method |
| `ASSET_LICENSES.md` | IN PROGRESS | Image/asset licensing notes |
| `BLACK_OPS_ARCHIVE_REFERENCE_SUMMARY.md` | IN PROGRESS | Final descriptive summary of the whole archive |

---

## Not part of the archive (left on disk, excluded from commit)

| File | Reason |
|---|---|
| `CH-DE.json` | Clash/Mihomo proxy config; not archive content |
| `MAX-3.zip` | Reference baseline present in repo (context only) |
| `Max-N-N.zip` | Untracked reference archive; leave alone |
| `claude-N-N.zip` | Untracked reference archive; leave alone |
| `.split_manifest.ps1` | Helper used to split manifest downloads; leave alone |

---

## Proof statistics (computed from disk)

Computed directly from the on-disk tree prior to final commit.

| Measure | Value |
|---|---|
| Total `.md` files in `BLACK_OPS_ARCHIVE/` | 519 |
| Total bytes of `.md` files in archive | 4,929,103 |
| BO1 `.md` files | 168 |
| BO2 `.md` files | 185 |
| BO3 `.md` files | 166 |
| Weapon `.md` files (BO1+BO2+BO3) | 410 |
| Weapon `.md` files BO1 | 142 |
| Weapon `.md` files BO2 | 162 |
| Weapon `.md` files BO3 | 106 |
| Campaign mission `.md` files (BO1+BO2+BO3) | 37 |
| Zombies map `.md` files (BO1+BO2+BO3) | 37 |
| BO3 MP map `.md` files | 35 |
| New weapon-index `.json` files staged | 3 (BO1/BO2/BO3) |

---

## Notes

- The BO3 Zombies Chronicles remasters of earlier maps are not treated as
  identical to the originals; each BO3 Zombies map has its own directory and
  `MAP.md`.
- The corrected BO1 Zombies Verrückt directory uses the German eszett
  character (`ß`); the archive path field in the placeholder previously used a
  literal `?` replacement, which has been corrected.
- Source page for BO1 Verrückt is the wiki page `Verrückt`; the wiki also
  exposes `Verruckt` as a redirect. The two are not conflated when citing
  source pages.
