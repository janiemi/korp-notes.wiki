# Kielipankki Korp backend: new features

_Created by Claude (Opus 5.5) with Claude Code on 2026-12-16, from the code of `sb-dev` (`368cef1`) and tests with CWB 3.5.1, at Jyrki Niemi's request. Later edits may be by others._

**This page covers the Korp backend only.** It plans features and fixes that the current Kielipankki Korp does not have, to be proposed to SB. Ports of existing KP features are in the [porting plan](Kielipankki-Korp-backend-porting-plan); its conventions for branches, commits, code style and checks apply here too. The overall plan and the inventory are in [Kielipankki Korp backend: current state](Kielipankki-Korp-backend-current-state). Each feature has a summary here; a longer plan goes on a page of its own.

| # | Feature | Branch | Status |
|---|---|---|---|
| 1 | [Unambiguous KWIC output with CQP’s separator options](Kielipankki-Korp-backend-KWIC-separators) | `fix/kwic-separators` | planned 2026-12-16; SB issue [#80](https://github.com/spraakbanken/korp-backend/issues/80) opened 2026-12-17, approach accepted by SB; done: PR [#82](https://github.com/spraakbanken/korp-backend/pull/82) merged by SB on 2026-12-21 |
| 2 | [Structural attributes for aligned regions in parallel corpora](Kielipankki-Korp-backend-aligned-structs) | `feature/aligned-structs` | planned 2026-12-17; not started |
| 3 | [Several aligned corpora per hit in parallel corpora](Kielipankki-Korp-backend-multiple-aligned) | `feature/multiple-aligned` | planned 2026-12-17; not started; to be done before item 2 |
| 4 | [Dates before the year 100 in `/token-distribution`](Kielipankki-Korp-backend-token-distribution-early-years) | `fix/token-distribution-early-years` | planned 2026-12-17; SB issue [#81](https://github.com/spraakbanken/korp-backend/issues/81) opened 2026-12-18; done: fixed by SB in `296ceb8` and `e877d8b` on 2026-12-21, so no branch of ours is needed |


## 1. Unambiguous KWIC output with CQP’s separator options (`fix/kwic-separators`)

Plan: [Kielipankki Korp backend: unambiguous KWIC output with CQP’s separator options](Kielipankki-Korp-backend-KWIC-separators). Jira: [KP-12446](https://jira.eduuni.fi/browse/KP-12446). SB issue: [#80](https://github.com/spraakbanken/korp-backend/issues/80). Related: the `charcoder` port in the porting plan ([KP-12264](https://jira.eduuni.fi/browse/KP-12264)).

- **Problem:** the backend parses CQP’s default KWIC output (tokens separated by spaces, values by `/`, structure tags `<name value>`) with heuristics. A space, `/`, `<` or `>` in an attribute value therefore drops the row without an error or puts the values out of sync. The same applies to aligned rows. KP has worked around this with `charcoder` and encoded corpora, SB with Sparv’s CWB export, which replaces spaces with `_` and removes `/` in positional attributes (except in `word`).
- **Fix:** set CQP’s `AttributeSeparator`, `TokenSeparator` and `StructureDelimiter` to the C0 information separators US, RS and GS, and the match delimiters to STX and ETX, all as constants in `korp/cqp.py`. Then rewrite the KWIC parsing to split on them.
- **Requires:** CWB 3.4.25 or newer (now 3.4.12). SB agreed in #80 to raise the minimum without keeping the old parser.
- **Effect on KP:** `charcoder` stays for the existing corpora; the fix makes it possible to retire it after re-encoding the corpora without the special-character encoding (except possibly for `|`).
- **Order:** independent of the plugin work; start after PR #79 is merged, as both change `concordance.py`.


## 2. Structural attributes for aligned regions in parallel corpora (`feature/aligned-structs`)

Plan: [Kielipankki Korp backend: structural attributes for aligned regions in parallel corpora](Kielipankki-Korp-backend-aligned-structs). Jira: none yet. SB issue: none yet.

- **Problem:** the aligned part of a KWIC row from a parallel corpus has only positional attributes. CQP never prints `PrintStructures` for aligned lines, and prints tags of `show`n structural attributes only where a structure starts or ends inside the aligned region, so enclosing structures such as `text` never appear.
- **Fix:** after `cat`, translate the current page of hits to the aligned corpus with CQP’s `from … to` (CQP 3.4.9+), after filtering out unaligned hits with an alignment-constraint subquery, and `tabulate` each attribute in `struct_attributes`, one command per attribute. The values are matched to the rows by the match start position and returned in a new field `aligned_structs`.
- **Requires:** CWB 3.4.15 or newer for correct values in sorted results (`cut` following the sort order); with older versions some values are missing but none are wrong.
- **Frontend:** `frontend-vue` must show `aligned_structs` for the linked row, and keep the `structs` of aligned tokens.
- **Order:** after `fix/kwic-separators`, which changes the same functions and adds aligned test corpora, and after `feature/multiple-aligned` (item 3), so that the commands are repeated for each aligned corpus from the start.


## 3. Several aligned corpora per hit in parallel corpora (`feature/multiple-aligned`)

Plan: [Kielipankki Korp backend: several aligned corpora per hit in parallel corpora](Kielipankki-Korp-backend-multiple-aligned). Jira: none yet. SB issue: none yet.

- **Problem:** a `corpora` entry is a pair `BASE|ALIGNED`, so a KWIC row has only one aligned region. Showing a hit in several languages takes several pairs, each a separate search that keeps only its own `:LINKED_CORPUS:` clause, and the same base hit appears once per pair. Parts after the second in an entry are silently ignored.
- **Fix:** let an entry name several aligned corpora, `BASE|AL1|AL2|…`, as in the CQP EuroParl demo. `query_corpus` activates each aligned corpus with `show` and appends the clause of each; the clauses combine as AND, and aligned corpora without a clause are only shown. The response shape is unchanged, as `aligned` is already keyed by aligned corpus id; it is ordered as in the entry.
- **Requires:** nothing new from CWB; CQP has always printed all aligned corpora activated with `show`.
- **Frontend:** `frontend-vue` must send one entry per main corpus instead of one pair per language, show one linked row per aligned corpus, and possibly offer display-only languages.
- **Order:** after `fix/kwic-separators` (aligned test corpora) and before `feature/aligned-structs` (item 2).


## 4. Dates before the year 100 in `/token-distribution` (`fix/token-distribution-early-years`)

Plan: [Kielipankki Korp backend: dates before the year 100 in `/token-distribution`](Kielipankki-Korp-backend-token-distribution-early-years). Jira: [KP-12458](https://jira.eduuni.fi/browse/KP-12458) (closed 2026-12-23). SB issue: [#81](https://github.com/spraakbanken/korp-backend/issues/81).

- **Problem:** period boundaries are kept as compact integers (`0001-03` at month granularity becomes `103`), and turning them back into dates restores only three-digit years. For years 1–99 at month and finer granularities, the periods are wrong (`0001-01` becomes `0101-01`) or the request fails with HTTP 500. A year-1 row together with undated data crashes even at the default year granularity. Year-0 dates count as undated at year granularity but give wrong periods at finer ones, and a row with only one date crashes `some_overlaps`. `/frequencies/time` shares the code. Korp 8.0 (KP production) and 8.2 have the same bugs.
- **Fix:** pad the compact integers to the full width of the granularity before parsing; treat year-0 and half-dated rows as undated at every granularity; skip the empty segment between undated and dated periods in `build_token_periods()`. All changes are in `korp/api/routers/token_distribution.py`, with unit tests.
- **Scope:** SB `dev` only (decided 2026-12-17); Korp 8.0 and 8.2 are not patched.
- **Order:** independent of the other items.
- **Status:** done by SB. Martin Hammarstedt implemented the proposed fix himself in `296ceb8` (2026-12-21) and closed issue #81; `e877d8b` the same day also pads unpadded years in CWB dates and corpus metadata for `/frequencies/time`. Details on the plan page.
