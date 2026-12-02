# ShroomHunt: lichen masking, honest filters, name search

24 November 2026 JST. Planner-owned design doc: workers read it, they don't edit it.
Follows Bio_HP PR #70 (pre-contact fixes, merged and live).

## 1. David's decisions (2026-11-24)

| # | Decision | Status |
|---|---|---|
| M1 | 5th Red List **lichens** are masked like fungi: species level only. | Decided |
| F1 | **The month always drives the map.** The "Research filters" button goes. A square with no published estimate for the active filter shows as a hatched outline, never as empty. | Decided |
| F2 | **Kind chips come back:** すべて / きのこ類 / 地衣類 / 微小菌・DNA (pipeline kinds all / m / l / o). | Decided |
| F3 | Colour the map by genus-only share: **not now**. | Decided |
| S1 | **Name search, Phase 1 (Bio_HP only):** scientific-name search over every published species and genus, with map outlines. | Decided |
| S2 | **Name search, Phase 2 (ShroomHunt + Bio_HP):** a name index adds 和名, family and synonyms. | Decided |
| S3 | **Species by square (ShroomHunt + Bio_HP):** a named species lights up its own ~10 km squares; a tapped square lists its species. One small file, public species only, single-record pairs included. | Decided 2026-11-25 |

The masking policy is unchanged. Research covers every kind of fungus. For practical reasons
only (over-collection), species on the 5th Red List or on `taxon_mask.csv` are masked at
species level. No genus is ever masked or excluded, including from search.

S1, David's test of success (2026-11-24): a researcher types the scientific name of a
specific, obscure species and the search filters down to that one name, as long as it is not
masked. Rank wins over popularity. A masked name filters to nothing and is never confirmed
or denied. 和名 coverage is not a blocker for S2: 278 of 12,120 public species carry one
today.

S3 (2026-11-25), after David was told that 69% of species–square pairs rest on one
record: `species/squares.json` lists, per ~10 km square of the map, the `summary.json`
rows recorded there. A species sits in a square only through a record that passes the
masking gate and the map's source-precision rule; masked species have no summary row, so
they cannot appear. No species allowlist and no taxon-reviewer sign-off: this supersedes
`map-improvement-plan.md` §4 item 3 on those two points and on the several-records
rule. The index stays removable: Bio_HP works without the file (TASK-017).

## 2. Problems on the live page

1. **The research view silently drops squares.** It swaps 2,516 all-time squares for 649.
   Its support gate is ≥10 records and ≥3 events per cell, so below-threshold squares vanish
   and read as "nothing here".
2. **One colour means two things.** The research view's lightest colour means 10–24, while
   on the normal map the same colour means 1–9.
3. **With research off, month chips change the lists but not the map.**
4. **The legend promises "month & kind", but kind can't be chosen** (the slicer was removed
   in Bio_HP PR #54).
5. **Name search reaches 3 genera** (the reviewed `taxon_names.csv` rows). Meanwhile
   `species/summary.json` (12,120 public species, all names, TASK-025) and 3,049 genus files
   (和名, island/tile `area_ids`, `could_be_found_area_ids`, fruiting months) are already
   published and unused by search.
6. **A place search with no match** (波照間) still shows the masking note, which does not
   apply.
7. **Red-listed lichens are published**, including CR species, because only the fungi PDF
   feeds masking.

## 3. Tasks, in order

| Order | Repo / task | Scope | Depends on |
|---|---|---|---|
| 1 | ShroomHunt `handoff/TASK-026-redlist-lichens.md` | Parse the lichen PDF into the masking input; then Fetch data → Publish dashboard | — |
| 2 | Bio_HP `handoff/TASK-012-lichen-protection-text.md` | Protection wording and both Red List links | ShroomHunt TASK-026 published |
| 3 | Bio_HP `handoff/TASK-013-honest-filters.md` | One map rule, hatching, distinct ramp, "表示中" line, kind chips | — |
| 4 | Bio_HP `handoff/TASK-014-name-search-phase1.md` | summary.json-backed Latin search, genus and species panels, map outlines | TASK-013 merged (shares the "表示中" line) |
| 5 | ShroomHunt `handoff/TASK-027-species-name-index.md` | Publish `species/names.json` (和名, family, synonyms) | TASK-026 merged |
| 6 | Bio_HP `handoff/TASK-015-name-search-phase2.md` | 和名 / family / synonym / fuzzy search | TASK-014 merged, TASK-027 published |

One PR per task, tests first, Codex review on each PR. `handoff/verify.sh` defines
"green" in each repo.

## 4. Constraints (every task)

- **Data protection:**
  - no record-level points;
  - species-level masking only;
  - masked names never appear in diffs, PR text or public files (counts only; names go
    to the gitignored private diff);
  - the browser fetches only published bundles.
- **Bio_HP site rules:**
  - keep the CSS system and tokens (`dashboard-layout-plan.md` §4). If a distinct ramp
    truly needs a new token, stop and ask David;
  - one include serves EN and JA with full parity (`T` table);
  - 44 px targets, one polite live region, keyboard operation, 320 px check, both themes;
  - bump the CSS `?v=` stamp.
- **Existing behaviour must not regress:**
  - `selectArea()` stays the single selection path;
  - `#area-` / `#species-` deep links and history keep working;
  - street map, locate and the snapshot guards keep working.

## 5. Addendum (2026-11-25): Japanese names and last pre-contact fixes

Review of the live /ja/ page after the §3 tasks landed. All of them landed and work. Two
gaps remain before contacting Dr Hosaka:

1. **和名 coverage is 2%** (279 of 12,022 public species). Today a 和名 is only the title of
   a Japanese Wikipedia article, so common species (ハツタケ, ツキヨタケ, ブナシメジ) and all
   Japanese family and genus names are unsearchable. Catalogue of Life Japanese vernacular
   names (CC BY 4.0), keyed by the COL ids the pipeline already uses, cover them. A spot check
   through the GBIF API found 4 of 6.
2. **The page credits Katumoto 2010 as the 和名 standard**, but no name comes from it.

Polish: the inspector's 「日本全体」 panel needs the 全期間 label; the KPI tiles stack one per
row at 375 px; the species-on-map list shrinks once the 5-entry cache evicts.

| Order | Repo / task | Scope | Depends on |
|---|---|---|---|
| 7 | Bio_HP `handoff/TASK-018-attribution-and-polish.md` | Truthful attribution now, All-Japan label, mobile KPI grid, national species-on-map from summary.json | — |
| 8 | ShroomHunt `handoff/TASK-029-japanese-names-col.md` | COL jpn vernaculars → species / genus / family 和名, names.json v2 | — (stop and report if COL coverage is under ~25%) |
| 9 | Bio_HP `handoff/TASK-019-japanese-names-v2.md` | Reader accepts v1 and v2; alias / genus / family 和名 search; attribution names COL | Merge **before** TASK-029's publish |
| 10 | Planner | Publish dashboard with names.json v2 | TASK-019 merged, David's approval |

Rule: no 和名 of a masked species may appear anywhere: not as a name, an alias, or a genus
or family label.

## 6. Addendum (2026-12-02): Kahaku's Katsumoto list is the primary 和名 source

TASK-029 stopped at its coverage rule: Catalogue of Life 26.5 XR names only 12.7% of public
species. Its Report found:
- **The national 和名 list is open data**, published by Kahaku: Hosoya T (2026), *List of
  local names of fungi in based on Katsumoto (2010)*, v1.2, National Museum of Nature and
  Science / Mycological Society of Japan database committee, CC BY 4.0, doi:10.15468/crzeuv.
  3,624 species and 682 genera.
- **The COL crosswalk loader drops 15.7% of the file** (quote characters), leaving 824 public
  identities without their COL id. It fails closed, but the outputs are incomplete.

**David's decision (2026-12-02):** 和名 precedence is Katsumoto (Kahaku) > COL > Wikipedia.
Each name carries its source, and the page credits the Kahaku dataset from data. The 25%
stop rule is withdrawn. Lower-bound coverage from the Report: about 20% of all public species,
about 51% of species recorded in ≥3 areas (from 10% today).

| Order | Repo / task | Scope | Depends on |
|---|---|---|---|
| 11 | ShroomHunt `handoff/TASK-030-crosswalk-quoting.md` | `QUOTE_NONE` loader, re-key, mask map; masking must not weaken | Planner commits TASK-029 steps 1–2 on its branch first |
| 12 | Planner | Publish dashboard (re-key) | TASK-030 merged, David's approval |
| 13 | ShroomHunt `handoff/TASK-029-japanese-names-col.md` (resumed, see its 2026-12-02 section) | Katsumoto fetcher and matcher, precedence, names.json v2 with `sources` | TASK-030 published; rebase |
| 14 | Bio_HP `handoff/TASK-019-japanese-names-v2.md` (amended 2026-12-02) | v2 reader, 和名 / alias / genus / family search, attribution and DOI from data | Merge before step 15 |
| 15 | Planner | Publish dashboard (names.json v2) | TASK-029 and TASK-019 merged, David's approval |

**Ruling (2026-12-02), reference inputs vs masking outputs.** Reference files that mirror a public
source (`col_vernaculars_ja.csv`, `katsumoto_ja.csv`, `redlist_2025_parsed.csv`) stay
**unfiltered by the gate**. They may contain names and 和名 of masked species. Filtering them would
leak more, not less: the difference between our file and the public source would list exactly
which species we mask. Format rules (katakana, rank) still apply. The gate runs at build and
publish time only.

The "counts only" rule covers anything that states or implies **which species we mask**:
- commit messages, PR bodies and Reports;
- mask-map diffs;
- every published output (Bio_HP data, names.json, bundles, summary, squares).

Outreach note: when this is live, the follow-up to Dr Hosaka can say that Japanese-name search
uses Dr Hosoya's published list (his Kahaku colleague).
