# BLACK_OPS_ARCHIVE

Call of Duty: Black Ops (2010), Black Ops II, and Black Ops III
reference/research collection.

This archive is a foundation for a future game-dev agent. No game code is
written here. It reproduces Call of Duty Wiki extracts for campaign missions,
Zombies maps, BO3 multiplayer maps, and weapons, plus selected reference
images. It is reference-only and does not redistribute copyrighted game data
beyond what is needed for reference.

## What's in here

- **Campaign missions** — one Markdown file per mission, per game:
  - BO1: 15 missions
  - BO2: 11 missions
  - BO3: 11 missions
- **Zombies maps** — one directory per map, each with a `MAP.md`:
  - BO1: 11 maps
  - BO2: 12 maps
  - BO3: 14 maps
- **BO3 multiplayer maps** — one directory per map, each with a `MAP.md`:
  - 35 maps (core + DLC/variants)
- **Weapons** — one Markdown file per weapon, per game, organized by category:
  - BO1: 142 weapons across 13 categories
  - BO2: 162 weapons across 14 categories
  - BO3: 106 weapons across 14 categories
- **Weapon indices** — `weapon_index.json` per game, listing every weapon
  `.md` file with filepath, title, category, game, bytes, and sha256.
- **Perk-a-Cola reference** — summary, raw links, and 40 reference `.webp`
  images (at repo top level, alongside this directory).
- **Meta docs** — `BUGS_AND_REQUIRED_FIXES.md`, `IMPLEMENTATION_GUIDE.md`,
  `README.md` (this file), `SOURCES.md`, `ASSET_LICENSES.md`.

## How to read a file

Each reference `.md` begins with a header block:

- `Archive path` — where the file lives in the repo
- `Game / version` — which game and version
- `Category` — e.g. `Zombies map`, `Campaign mission`, `Weapon`
- `Source page(s)` — the Call of Duty Wiki page(s) used
- `Retrieved` — when the extract was retrieved
- `Verification status` — `COLLECTED`, `VERIFIED`, etc.

After the header, the verbatim wiki extract is reproduced under
`## Source extract`. Any required field not present in the source is marked
`UNKNOWN`; it is never inferred.

## Verification status codes

- `NOT STARTED` — no work begun
- `IN PROGRESS` — retrieval/writing started, not yet landed
- `COLLECTED` — verbatim wiki extract written to disk
- `VERIFIED` — extract cross-checked against live wiki
- `INCOMPLETE` — present but missing required fields
- `BLOCKED` — cannot proceed until something is resolved

## Directory layout

```
BLACK_OPS_ARCHIVE/
├── BO1/
│   ├── CAMPAIGN/MISSIONS/     (15 mission .md files)
│   ├── ZOMBIES/<map>/         (11 map directories, each with MAP.md)
│   └── WEAPONS/<category>/    (142 weapon .md files + weapon_index.json)
├── BO2/
│   ├── CAMPAIGN/MISSIONS/     (11 mission .md files)
│   ├── ZOMBIES/<map>/         (12 map directories, each with MAP.md)
│   └── WEAPONS/<category>/    (162 weapon .md files + weapon_index.json)
├── BO3/
│   ├── CAMPAIGN/MISSIONS/     (11 mission .md files)
│   ├── ZOMBIES/<map>/         (14 map directories, each with MAP.md)
│   ├── MULTIPLAYER/MAPS/<map>/ (35 map directories, each with MAP.md)
│   └── WEAPONS/<category>/    (106 weapon .md files + weapon_index.json)
├── BUGS_AND_REQUIRED_FIXES.md
├── IMPLEMENTATION_GUIDE.md
├── README.md                  (this file)
├── SOURCES.md
└── ASSET_LICENSES.md
```

## Important notes

- BO1, BO2, and BO3 content is strictly segregated. Do not mix them.
- Original and remaster content is kept separate. BO3 Zombies Chronicles
  remasters are not treated as identical to the originals.
- The BO1 Zombies Verrückt directory uses the German eszett character (`ß`)
  in its name, matching the canonical wiki page title `Verrückt`.
- The BO1 Verrückt wiki page is `Verrückt`; the wiki also exposes `Verruckt`
  as a redirect. The two are not conflated when citing source pages.

## Stats (computed from disk)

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

See `IMPLEMENTATION_GUIDE.md` for the full guide and
`RESEARCH_STATUS.md` for per-item work status.
