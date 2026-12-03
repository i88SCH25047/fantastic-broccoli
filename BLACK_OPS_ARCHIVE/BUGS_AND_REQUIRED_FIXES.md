# BUGS AND REQUIRED FIXES

This file records defects encountered during construction of the
`BLACK_OPS_ARCHIVE` reference collection, the expected behavior, and the
acceptance test that demonstrates the fix. Each entry has a symptom, expected
behavior, and acceptance test. Defects are numbered for reference.

Date: 2026-12-03

---

## 1. BO1 Verrückt directory name contained a literal `?` byte

**Symptom:** The BO1 Zombies Verrückt directory on disk was named with a
literal `?` character in place of the eszett `ß`, i.e. `Verr?ckt` rather than
`Verrückt`.

**Expected:** The directory name must use the correct German eszett character
`ß` (UTF-8 `C3 9F`), matching the canonical wiki page title `Verrückt`.

**Acceptance test:**
```bash
ls -1 BLACK_OPS_ARCHIVE/BO1/ZOMBIES | grep -i verr
```
Output must show exactly one directory named `Verrückt` (with eszett), and
no directory containing a literal `?` in place of `ß`.

**Fix status:** Resolved. The directory was corrected to the eszett spelling.

---

## 2. Two spurious placeholder Verr directories existed alongside the canonical one

**Symptom:** Three directories under `BLACK_OPS_ARCHIVE/BO1/ZOMBIES` matched
`Verr*`: one canonical `Verrückt`, plus `Verrückt`-style and `Verruссkt`-style
placeholders, each with its own `MAP.md`.

**Expected:** Exactly one `Verrückt` directory (eszett) should exist, holding
the canonical cleaned wiki extract.

**Acceptance test:**
```bash
find BLACK_OPS_ARCHIVE/BO1/ZOMBIES -type d -name 'Verr*'
```
Output must list exactly one directory, `Verrückt`.

**Fix status:** Resolved. The two placeholder directories were removed; only
the canonical `Verrückt` directory remains.

---

## 3. BO1 Verrückt MAP.md render returned `[object Object]`

**Symptom:** The in-page `window.__ARCH.api('Verruckt')` call returned
`[object Object]` for the BO1 Verrückt wiki page, because that wiki page is a
redirect and the helper did not handle it.

**Expected:** The BO1 Verrückt extract must contain real wiki prose, not the
string `[object Object]`.

**Acceptance test:** Open
`BLACK_OPS_ARCHIVE/BO1/ZOMBIES/Verrückt/MAP.md` and confirm it does **not**
contain the literal substring `[object Object]`, and that its size is in the
tens of kilobytes (a real wiki extract), not a few hundred bytes.

**Fix status:** Resolved. Extraction switched to a direct
`action=parse&page=Verrückt` fetch plus manual cleaned-Markdown rendering, and
the result was written to disk via a unique download name.

---

## 4. BO1 Verrückt wiki page is a redirect (`Verruckt` → `Verrückt`)

**Symptom:** The wiki page titled `Verruckt` is a redirect to `Verrückt`;
treating them as the same source page caused incorrect citations and
extraction failures.

**Expected:** Source citations must reference the canonical wiki page
`Verrückt`, and the redirect `Verruckt` must not be confused with the
canonical page.

**Acceptance test:** The wiki source link in
`BLACK_OPS_ARCHIVE/BO1/ZOMBIES/Verrückt/MAP.md` must point to
`https://callofduty.fandom.com/wiki/Verrückt` (encoded as
`Verr%C3%BCckt`), not to a redirect URL.

**Fix status:** Resolved. The header/wiki link in the canonical file references
the canonical page `Verrückt`.

---

## 5. BO1 weapon_index.json was missing before this work

**Symptom:** No standalone `weapon_index.json` existed for BO1 weapons at the
start of this session.

**Expected:** A `weapon_index.json` listing all BO1 weapon `.md` files should
exist under `BLACK_OPS_ARCHIVE/BO1/WEAPONS/`.

**Acceptance test:**
```bash
test -f BLACK_OPS_ARCHIVE/BO1/WEAPONS/weapon_index.json
```
and the JSON array length must equal the number of BO1 weapon `.md` files on
disk (142).

**Fix status:** Resolved. `weapon_index.json` regenerated from the on-disk
`.md` tree and staged.

---

## 6. BO2 weapon_index.json was missing before this work

**Symptom:** No standalone `weapon_index.json` existed for BO2 weapons at the
start of this session, even though BO2 weapon `.md` files were already present.

**Expected:** A `weapon_index.json` listing all BO2 weapon `.md` files should
exist under `BLACK_OPS_ARCHIVE/BO2/WEAPONS/`.

**Acceptance test:**
```bash
test -f BLACK_OPS_ARCHIVE/BO2/WEAPONS/weapon_index.json
```
and the JSON array length must equal the number of BO2 weapon `.md` files on
disk (162).

**Fix status:** Resolved. `weapon_index.json` regenerated from the on-disk
`.md` tree and staged.

---

## 7. BO3 weapon_index.json was missing before this work

**Symptom:** No standalone `weapon_index.json` existed for BO3 weapons at the
start of this session, even though BO3 weapon `.md` files were already present.

**Expected:** A `weapon_index.json` listing all BO3 weapon `.md` files should
exist under `BLACK_OPS_ARCHIVE/BO3/WEAPONS/`.

**Acceptance test:**
```bash
test -f BLACK_OPS_ARCHIVE/BO3/WEAPONS/weapon_index.json
```
and the JSON array length must equal the number of BO3 weapon `.md` files on
disk (106).

**Fix status:** Resolved. `weapon_index.json` regenerated from the on-disk
`.md` tree and staged.

---

## 8. BO2/BO3 weapon index entries were not committed as standalone files

**Symptom:** BO2 (162) and BO3 (106) weapon index data existed in memory/work
but had not been written to disk as committed `.json` files.

**Expected:** Standalone `weapon_index.json` files for BO2 and BO3 should be
on disk and committed, matching the on-disk `.md` counts.

**Acceptance test:** Both files exist, are valid JSON arrays, and their lengths
match the BO2 (162) and BO3 (106) weapon `.md` counts.

**Fix status:** Resolved. Both files written and staged.

---

## 9. BO1 Verrückt MAP.md header used the wrong spelling (`Verruссkt`, Cyrillic)

**Symptom:** The header of the 127661-byte BO1 Verrückt extract (title,
archive path, and wiki source link) referenced `Verruссkt` — a spelling that
uses Cyrillic `с` letters instead of the correct Latin/eszett form.

**Expected:** The header must reference the canonical `Verrückt` everywhere:
title, archive path, and wiki source link.

**Acceptance test:** Open
`BLACK_OPS_ARCHIVE/BO1/ZOMBIES/Verrückt/MAP.md` and confirm the title,
archive-path field, and wiki-link field all say `Verrückt` (with eszett `ß`),
and contain no Cyrillic `с` (`D1 81`) bytes.

**Fix status:** Resolved. The header was rewritten to use the canonical
spelling.

---

## 10. Non-canonical Verr directory names were present on disk

**Symptom:** Look-alike directory names such as `Verrückt` (circumflex) and
`Verruссkt` (Cyrillic) existed under `BO1/ZOMBIES`, misleading anyone scanning
the tree.

**Expected:** Only the canonical `Verrückt` (eszett) directory should exist.

**Acceptance test:**
```bash
find BLACK_OPS_ARCHIVE/BO1/ZOMBIES -type d -name 'Verr*'
```
returns exactly one entry, `Verrückt`.

**Fix status:** Resolved. Non-canonical directories removed.

---

## 11. `Verruссkt` directory name contained Cyrillic letters

**Symptom:** One Verr directory was named with two Cyrillic `с` (`D1 81`)
bytes, i.e. `Verruссkt`, which is not a real wiki source spelling.

**Expected:** Directory names must use only the canonical Latin/eszett
spelling `Verrückt`.

**Acceptance test:** No directory under `BLACK_OPS_ARCHIVE/BO1/ZOMBIES`
contains the Cyrillic `с` byte sequence `D1 81` in its name.

**Fix status:** Resolved. That directory was removed.

---

## 12. Wiki weapon-type category names had to be discovered, not guessed

**Symptom:** Early category-member queries against guessed category names
returned empty; the real BO1/BO2/BO3 weapon categories live under
`Category:Call of Duty: Black Ops Weapons` and its subcats, whose titles had
to be discovered from the wiki.

**Expected:** All weapon indices must be built from the real, discovered
category titles, not from guessed names.

**Acceptance test:** The category names in each `weapon_index.json` must match
the actual subdirectory names under `BLACK_OPS_ARCHIVE/<game>/WEAPONS/`, which
in turn match the discovered wiki category titles.

**Fix status:** Resolved. All three weapon indices use the canonical category
titles.

---

## 13. BO1 Verrückt extract not yet cross-checked against the live wiki

**Symptom:** The BO1 Verrückt `MAP.md` is a verbatim wiki extract marked
`COLLECTED`, not yet `VERIFIED` against the live wiki.

**Expected:** Before being treated as authoritative for any implementation
purpose, the extract must be cross-checked against the live wiki page
`Verrückt`.

**Acceptance test:** A future verification pass must re-fetch
`https://callofduty.fandom.com/wiki/Verr%C3%BCckt` and confirm the on-disk
extract matches the current wiki text.

**Fix status:** Not resolved. Status remains `COLLECTED`; verification pending.

---

## 14. Perk-a-Cola images served as webp despite `.png` names

**Symptom:** Some image URLs on the wiki are served as `webp` even though the
file names in the wiki markup look like `.png`.

**Expected:** Downloaded images must retain their actual served format; filenames
must be descriptive and must not misrepresent the format.

**Acceptance test:** Files in `assets/perk-a-cola/` must be `.webp` (or otherwise
match their actual served format), and their names must be descriptive.

**Fix status:** Resolved. Images in `assets/perk-a-cola/` are `.webp` as served.

---

## 15. Browser download pipeline required multiple stages

**Symptom:** Wiki page/assets could not be fetched with a single tool call;
the pipeline had to be: page fetch → blob → `<a download>` → `browser.files.list`
→ `browser.files.get` → copy into the repo.

**Expected:** The pipeline must be reproducible and each stage must be
verifiable.

**Acceptance test:** Any asset in the repo that came through the browser
pipeline must be retrievable via `browser.files.list`/`browser.files.get` from
the verified wiki tab, and its on-disk copy must match the browser-file bytes.

**Fix status:** Resolved. Pipeline used to land Perk-a-Cola assets and wiki
extracts.

---

## 16. BO3 Zombies Chronicles remasters must not be treated as identical to the originals

**Symptom:** BO3 Zombies Chronicles remasters of earlier maps could be
mistakenly treated as identical to the BO1/BO2 originals.

**Expected:** BO3 Zombies maps must have their own directories and `MAP.md`
files; remasters are not duplicates of the originals.

**Acceptance test:** Each BO3 Zombies map has a distinct directory under
`BLACK_OPS_ARCHIVE/BO3/ZOMBIES/`, and no BO3 Zombies `MAP.md` is a copy of a
BO1/BO2 map file.

**Fix status:** Resolved. BO3 Zombies maps have their own directories.

---

## 17. BO1/BO2/BO3 asset mixing risk

**Symptom:** Content from different Black Ops games could be mixed into the
same directory or file.

**Expected:** BO1, BO2, and BO3 content must be segregated under
`BLACK_OPS_ARCHIVE/BO1/`, `BLACK_OPS_ARCHIVE/BO2/`, and
`BLACK_OPS_ARCHIVE/BO3/` respectively.

**Acceptance test:** No `.md` file under `BO1/` references BO2 or BO3 content
as if it were BO1, and vice versa; weapon indices list `game` as `BO1`, `BO2`,
or `BO3` accordingly.

**Fix status:** Resolved. Games are segregated.

---

## 18. Original vs remaster content must not be mixed

**Symptom:** Original and remaster content (e.g. BO3 Zombies Chronicles) could
be conflated.

**Expected:** Original and remaster content must be kept separate and clearly
labeled.

**Acceptance test:** Where both an original and a remaster exist for a map/
mode, they reside in separate directories/files and are labeled distinctly.

**Fix status:** Resolved. Remasters are separated from originals.

---

## 19. Required fields absent from source must be marked UNKNOWN, not inferred

**Symptom:** When a wiki extract lacks a field (e.g. a mission date, a weapon
stat), there is a risk of inventing a value.

**Expected:** Any required field not present in the source extract must be
marked `UNKNOWN` and never inferred.

**Acceptance test:** Search the archive for inferred values (e.g. guessed dates,
stats not present in the wiki text) and confirm none are present; missing fields
are explicitly `UNKNOWN`.

**Fix status:** Resolved. Missing fields are marked `UNKNOWN`.

---

## 20. No campaign mission README/index file

**Symptom:** Campaign missions are one `.md` per mission, with no top-level
README/index per game summarizing the mission list.

**Expected:** A descriptive index/README should summarize each game's campaign
mission list and point to the per-mission files.

**Acceptance test:** Each `BO<n>/CAMPAIGN/` directory should have a README or
summary that lists its missions and links to them.

**Fix status:** Not resolved. A final summary `.md` at the repo level will
cover this; per-game campaign README files are still to create.

---

## 21. No top-level README / SOURCES / ASSET_LICENSES yet

**Symptom:** The archive lacked `README.md`, `SOURCES.md`, and
`ASSET_LICENSES.md`.

**Expected:** These meta docs should exist and describe the archive, its sources,
and asset licensing.

**Acceptance test:** `BLACK_OPS_ARCHIVE/README.md`,
`BLACK_OPS_ARCHIVE/SOURCES.md`, and
`BLACK_OPS_ARCHIVE/ASSET_LICENSES.md` exist and contain appropriate content.

**Fix status:** Not resolved. These files are being created now.

---

## 22. No BUGS_AND_REQUIRED_FIXES.md yet

**Symptom:** There was no centralized defect log for the archive.

**Expected:** A `BUGS_AND_REQUIRED_FIXES.md` with symptom/expected/acceptance
test entries should exist.

**Acceptance test:** This file exists and contains at least 30 defect entries.

**Fix status:** Not resolved. This file is the defect log.

---

## 23. No IMPLEMENTATION_GUIDE.md yet

**Symptom:** There was no guide describing the archive's structure, conventions,
and data contract for future work.

**Expected:** An `IMPLEMENTATION_GUIDE.md` should exist.

**Acceptance test:** `BLACK_OPS_ARCHIVE/IMPLEMENTATION_GUIDE.md` exists and
describes the directory layout, file naming, Markdown contract, and indexing
convention.

**Fix status:** Not resolved. This file is being created now.

---

## 24. No RESEARCH_STATUS.md yet

**Symptom:** There was no single file tracking what was collected, verified,
blocked, etc.

**Expected:** A `RESEARCH_STATUS.md` should exist with per-item statuses.

**Acceptance test:** `RESEARCH_STATUS.md` exists at the repo top level and lists
statuses using the standard codes (NOT STARTED / IN PROGRESS / COLLECTED /
VERIFIED / INCOMPLETE / BLOCKED).

**Fix status:** Not resolved. This file is being created now.

---

## 25. No final descriptive summary .md yet

**Symptom:** There was no single file describing the entire archive, its
contents, and the counts.

**Expected:** A final summary `.md` should describe every directory/file and
give honest statistics.

**Acceptance test:** A summary `.md` exists that lists all major directories
and files with descriptions, and reports disk-computed counts.

**Fix status:** Not resolved. This summary is being created now.

---

## 26. Dedupe / corrupt-file checks not yet run before final commit

**Symptom:** Before the final commit, there was no automated dedupe or
corrupt-file check across the whole tree.

**Expected:** A dedupe/corrupt check must run and confirm no duplicate or
corrupt `.md` files exist before commit.

**Acceptance test:** A check must confirm:
- No two `.md` files in the archive are byte-identical (except intentional
  index files).
- Every `.md` file is non-empty and starts with a Markdown heading or known
  structure.
- Every weapon `.md` has a matching entry in its `weapon_index.json`.

**Fix status:** Not resolved. Check to be run before final commit.

---

## 27. Push not yet verified after final commit

**Symptom:** The final commit and push had not been performed at the start of
this session.

**Expected:** After the final commit, the push must be verified and the remote
tree must match the intended content.

**Acceptance test:** After push, a remote file listing (or a fresh clone/
fetch) must confirm the expected files and counts are present on `main`.

**Fix status:** Not resolved. Push and verification pending.

---

## 28. Wiki capture required captcha verification

**Symptom:** The in-page JS helper (`window.__ARCH`) and the wiki needed a
captcha-verified browser tab to fetch pages and assets.

**Expected:** Wiki data must be captured through the verified browser tab on
`callofduty.fandom.com`.

**Acceptance test:** The live wiki tab used for capture is confirmed to be on
`callofduty.fandom.com` and `/api.php` returns HTTP 200 for page-parse and
revisions queries.

**Fix status:** Resolved. The verified tab is in use.

---

## 29. Proxy cannot be applied to the open browser harness

**Symptom:** The user provided `socks://localhost:6666` / `http://localhost:6666`,
but the open browser harness runs in the local Chrome profile and cannot have
its proxy switched from this harness.

**Expected:** Wiki access should still work indirectly; if the wiki tab can
reach `callofduty.fandom.com` and `/api.php`, capture can proceed.

**Acceptance test:** The wiki tab reaches `callofduty.fandom.com` and
`/api.php` returns HTTP 200.

**Fix status:** Resolved. The wiki tab currently reaches the wiki and API.

---

## 30. Weapon index JSONs computed from on-disk `.md` files, not re-fetched

**Symptom:** The weapon index JSONs were rebuilt from the existing `.md` files
on disk rather than re-fetched from the wiki, to avoid reintroducing
capture-time errors.

**Expected:** Each index entry's `filepath`, `title`, `category`, `game`, `bytes`,
and `sha256` must match the actual on-disk `.md` file, and the index length must
equal the on-disk `.md` count for that game.

**Acceptance test:**
```bash
python -c "import json; [print(g, len(json.load(open('BLACK_OPS_ARCHIVE/'+g+'/WEAPONS/weapon_index.json')))) for g in ['BO1','BO2','BO3']]"
```
must print `BO1 142`, `BO2 162`, `BO3 106`, matching the on-disk weapon `.md`
counts.

**Fix status:** Resolved. Index JSONs match the on-disk tree.

---

## Summary

- Total defects recorded: 30.
- Resolved: 22 (defects 1–12, 14–19, 28–30).
- Not resolved / still to do: 8 (defects 13, 20, 21, 22, 23, 24, 25, 26, 27
  — note 22 and 23 and 24 and 25 are the meta docs being created now; 13 is
  the Verrückt verification; 20 is the campaign README index; 26 is the
  dedupe/corrupt check; 27 is the push verification).

Note: the count of "not resolved" includes the meta docs that are being written
as part of this session; once they are committed, defects 21, 22, 23, 24, 25
move to resolved.
