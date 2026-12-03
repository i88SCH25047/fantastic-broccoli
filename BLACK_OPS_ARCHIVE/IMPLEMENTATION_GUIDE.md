# IMPLEMENTATION GUIDE

This guide describes the structure, conventions, and data contract of the
`BLACK_OPS_ARCHIVE` reference collection. It is intended for future agents
and humans adding to or reading from the archive.

Date: 2026-12-03

---

## 1. Purpose

`BLACK_OPS_ARCHIVE` is a reference/research collection of Call of Duty: Black
Ops (2010), Black Ops II, and Black Ops III wiki content. It is a foundation
for a future game-dev agent. No game code is written here.

The archive is reference-only: it reproduces Call of Duty Wiki extracts for
campaign missions, Zombies maps, BO3 multiplayer maps, and weapons, plus
selected reference images. It does not redistribute copyrighted game data
beyond what is needed for reference.

---

## 2. Repository layout

```
BLACK_OPS_ARCHIVE/
├── BO1/
│   ├── CAMPAIGN/
│   │   └── MISSIONS/
│   │       └── <mission>.md            (one per BO1 campaign mission)
│   ├── ZOMBIES/
│   │   └── <map>/
│   │       └── MAP.md                  (one per BO1 Zombies map)
│   └── WEAPONS/
│       ├── <category>/
│       │   └── <weapon>.md             (one per BO1 weapon)
│       └── weapon_index.json           (index of all BO1 weapon .md files)
├── BO2/
│   ├── CAMPAIGN/
│   │   └── MISSIONS/
│   │       └── <mission>.md            (one per BO2 campaign mission)
│   ├── ZOMBIES/
│   │   └── <map>/
│   │       └── MAP.md                  (one per BO2 Zombies map)
│   └── WEAPONS/
│       ├── <category>/
│       │   └── <weapon>.md             (one per BO2 weapon)
│       └── weapon_index.json           (index of all BO2 weapon .md files)
├── BO3/
│   ├── CAMPAIGN/
│   │   └── MISSIONS/
│   │       └── <mission>.md            (one per BO3 campaign mission)
│   ├── ZOMBIES/
│   │   └── <map>/
│   │       └── MAP.md                  (one per BO3 Zombies map)
│   ├── MULTIPLAYER/
│   │   └── MAPS/
│   │       └── <map>/
│   │           └── MAP.md              (one per BO3 MP map)
│   └── WEAPONS/
│       ├── <category>/
│       │   └── <weapon>.md             (one per BO3 weapon)
│       └── weapon_index.json           (index of all BO3 weapon .md files)
├── BUGS_AND_REQUIRED_FIXES.md          (defect log)
├── IMPLEMENTATION_GUIDE.md             (this file)
├── README.md                            (top-level archive README)
├── SOURCES.md                           (wiki source pages and retrieval method)
└── ASSET_LICENSES.md                    (image/asset licensing notes)

Perk-a-Cola reference (at repo top level, alongside BLACK_OPS_ARCHIVE/):
    Perk-a-Cola-summary.md
    Perk-a-Cola-raw-links.md
    assets/perk-a-cola/*.webp
    Juggernog_WunderfizzIcon_BOCW.webp

Research status (at repo top level):
    RESEARCH_STATUS.md
    BLACK_OPS_ARCHIVE_REFERENCE_SUMMARY.md
```

---

## 3. Top-level segregation rule

- `BO1/`, `BO2/`, and `BO3/` are strictly separate. No file under `BO1/`
  references BO2 or BO3 content as if it were BO1, and vice versa.
- Original content and remaster content are kept separate. For example, BO3
  Zombies Chronicles remasters of earlier maps have their own directories and
  are not treated as identical to the originals.

---

## 4. File naming

### Campaign missions

- One Markdown file per campaign mission.
- Naming: `<num>_<MissionName>.md`, with disambiguation in parentheses where
  needed (e.g. `02_Vorkuta_(level).md`, `10_Crash_Site_(Black_Ops).md`).
- Files live under `BO<n>/CAMPAIGN/MISSIONS/`.

### Zombies maps

- One directory per Zombies map, named after the map.
- Each directory contains a single `MAP.md`.
- Special case: the BO1 Zombies map `Verrückt` uses the German eszett
  character (`ß`) in its directory name, matching the canonical wiki page
  title `Verrückt`.

### BO3 multiplayer maps

- One directory per BO3 MP map, under `BO3/MULTIPLAYER/MAPS/<map>/`.
- Each directory contains a single `MAP.md`.

### Weapons

- One Markdown file per weapon, under `BO<n>/WEAPONS/<category>/<weapon>.md`.
- Category directory names are the canonical wiki weapon-type category titles
  (e.g. `Assault_Rifles`, `Submachine_Guns`, `Light_Machine_Guns`,
  `Sniper_Rifles`, `Specials`, `Handguns`, `Launchers`, `Mounted_Weapons`,
  `Single_Player_Weapons`, `Cut_Weapons`, `Unusable_Weapons`,
  `Zombies_Weapons`, `Attachments`).
- The weapon index `weapon_index.json` is regenerated from the on-disk `.md`
  files whenever the tree changes.

---

## 5. Markdown contract

### Header block (YAML-style table)

Every reference `.md` begins with a header block of the form:

```markdown
# <Game> <Type>: <Name>

| Field | Value |
|---|---|
| Archive path | <path relative to repo root> |
| Game / version | <game and version> |
| Category | <category> |
| Source page(s) | [<title>](<url>) |
| Retrieved | <date> |
| Verification status | <status> |
```

Fields:

| Field | Required | Notes |
|---|---|---|
| Archive path | Yes | Relative path to this file in the repo |
| Game / version | Yes | e.g. `Call of Duty: Black Ops (2010) - Zombies` |
| Category | Yes | e.g. `Zombies map`, `Campaign mission`, `Weapon` |
| Source page(s) | Yes | Wiki page title + URL |
| Retrieved | Yes | Date the extract was retrieved |
| Verification status | Yes | One of the standard statuses (see Section 7) |

### Source extract

After the header block, the verbatim wiki extract is reproduced under a
`## Source extract` heading. The extract is verbatim source text; it must be
verified against the live wiki before being treated as authoritative for any
implementation purpose.

### Required fields / UNKNOWN

Any required field not present in the source extract must be marked `UNKNOWN`.
It is never inferred.

### Images

Reference screenshots/images are permitted where they are wiki-provided and
used only for reference. They must not constitute redistribution of copyrighted
game data. Filenames must be descriptive.

---

## 6. Verification statuses

| Status | Meaning |
|---|---|
| NOT STARTED | No work begun |
| IN PROGRESS | Retrieval/writing started, not yet landed |
| COLLECTED | Verbatim wiki extract written to disk |
| VERIFIED | Extract cross-checked against live wiki |
| INCOMPLETE | Present but missing required fields |
| BLOCKED | Cannot proceed until something is resolved |

---

## 7. Weapon index JSON contract

Each `weapon_index.json` is a JSON array of objects with the following
fields:

```json
{
  "filepath": "BO1/WEAPONS/Assault_Rifles/AK-47.md",
  "title": "Call of Duty: Black Ops (2010) - AK-47",
  "category": "Assault_Rifles",
  "game": "BO1",
  "bytes": 13849,
  "sha256": "f8eac41de383b5c16707d7ccc472a762da7027b379bf956f52f5e8ea0d129e1e"
}
```

Fields:

| Field | Required | Notes |
|---|---|---|
| filepath | Yes | Relative path to the `.md` file, from repo root |
| title | Yes | From the Markdown H1 of the `.md` file |
| category | Yes | Parent directory name |
| game | Yes | `BO1`, `BO2`, or `BO3` |
| bytes | Yes | On-disk byte size of the `.md` file |
| sha256 | Yes | SHA-256 of the `.md` file bytes |

The index must be regenerated whenever the `.md` tree changes, and the index
length must equal the on-disk `.md` count for that game.

---

## 8. Data sources

The primary data source is the Call of Duty Wiki on
`callofduty.fandom.com`, fetched through the live browser tab and the MediaWiki
API (`/api.php`).

API endpoints used:
- `action=parse&page=<title>&prop=text|images&format=json` — page parse
- Revisions queries
- Categorymembers queries on the discovered weapon-type categories

The BO1 Zombies Verrückt wiki page is `Verrückt`; the wiki also exposes
`Verruckt` as a redirect. The two are not conflated when citing source pages.

---

## 9. Browser download pipeline

For assets that must be downloaded through the browser:

1. Fetch the page/asset through the verified wiki tab.
2. Create a blob and trigger a download via an `<a download>` element.
3. List the downloaded file via `browser.files.list`.
4. Retrieve the file via `browser.files.get`.
5. Copy the bytes into the repo at the correct path.

Some image URLs are served as `webp` despite `.png`-like names in the wiki
markup. Downloaded images must retain their actual served format.

---

## 10. Splitting downloaded manifests

When wiki content is downloaded as a manifest file delimited by
`@@@ARCHIVE_FILE@@@` markers, the helper `.split_manifest.ps1` splits the
manifest into the archive tree. Each marker line has the form:

```
@@@ARCHIVE_FILE@@@ <relative path>
```

followed by the file content until the next marker.

---

## 11. Integrity checks before commit

Before a final commit, run:

1. Dedupe check: confirm no two `.md` files in the archive are byte-identical
   (except intentional index/map files that are deliberately identical by
   design).
2. Corrupt-file check: confirm every `.md` file is non-empty and starts with a
   Markdown heading or known structure.
3. Index match: confirm every weapon `.md` has a matching entry in its
   `weapon_index.json`, and the index length equals the on-disk `.md` count.
4. Eszett check: confirm the BO1 Zombies Verrückt directory uses the eszett
   character and its MAP.md header references `Verrückt` with no Cyrillic
   bytes.

---

## 12. What not to do

- Do not write game code in this archive.
- Do not mix BO1/BO2/BO3 content.
- Do not mix original and remaster content.
- Do not infer missing fields; mark them `UNKNOWN`.
- Do not treat BO3 Zombies Chronicles remasters as identical to the originals.
- Do not redistribute copyrighted game data beyond reference use.
- Do not rename the BO1 Verrückt directory away from the eszett spelling.

---

## 13. Future work

See `RESEARCH_STATUS.md` for the current status of each item. In particular:

- Campaign mission README/index files per game (one `.md` per mission exists;
  a summary per game is still to create).
- `README.md`, `SOURCES.md`, `ASSET_LICENSES.md` (being created now).
- Remaining non-campaign/non-Zombies/non-MP reference docs:
  optics, HUD/menus, perks/Pack-a-Punch, Mystery Box, GobbleGum, etc.
- Verification of the BO1 Verrückt extract against the live wiki.
- Final dedupe/corrupt check, commit, push, and verification.
