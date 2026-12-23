# Kielipankki Korp backend: several aligned corpora per hit in parallel corpora

_Created by Claude (Opus 5.5) with Claude Code on 2026-12-17, from the code of `sb-dev` (`368cef1`) and `frontend-vue` (`d680f05`), the CWB source and tests with CWB 3.5.1, at Jyrki Niemi's request. Later edits may be by others._

**This page covers the Korp backend** (with a section on the frontend changes it needs). It is the plan for item 3 of [Kielipankki Korp backend: new features](Kielipankki-Korp-backend-new-features), the branch `feature/multiple-aligned`. The conventions of the [porting plan](Kielipankki-Korp-backend-porting-plan) for branches, commits, code style and checks apply. Line numbers refer to `sb-dev` at `368cef1` (2026-12-15) and go stale as `sb-dev` moves.

Jira: none yet. SB issue: none yet. As the change extends the meaning of the `corpora` parameter, open an SB issue before the PR, as with [#80](https://github.com/spraakbanken/korp-backend/issues/80).

A `feature/` branch, as it adds a way to search and show parallel corpora.

## Problem

In the parallel KWIC view, each hit can have only one aligned region. A `corpora` entry is a pair `BASE|ALIGNED`. To see a hit in several languages, the frontend sends several pairs (`BASE|EN,BASE|SV`). Each pair is a separate search, so the same base hit appears in several places in the results, once with each language. Each such search keeps only the `:LINKED_CORPUS:` clause of its own aligned corpus, so query rows for several languages do not combine.

The goal is the layout of the Erlangen EuroParl CQP demo ([frames-cqp.html](https://corpora.linguistik.uni-erlangen.de/demos/CQP/Europarl/frames-cqp.html)): one hit with the aligned regions of several languages beneath it. In Korp’s KWIC view, each aligned region would be a separate row beneath the hit row.

KP has corpora where this matters: 47 KP corpora are linked to more than one corpus, e.g. `mulcold_*` (5 languages, all aligned to each other) and `pabivus_*` (25 Bible versions, all aligned to each other). In SB, `europarl-sv` is a hub corpus (a “pivot” in the frontend) linked to 10 languages.

## The EuroParl demo

Checked on 2026-12-17 by submitting a query to its `display.pl`:
- The query form has a source language (`language`) and a checkbox per language to show (`show_en`, `show_de`, …).
- The query has no constraints on the aligned languages: they are display-only.
- Each hit is followed by one nested table with one column per aligned language ticked. Each cell has the whole aligned bead as plain words, or “not translated” (in red italics) when the hit is not aligned to that language.
- The hit row has a location line from structural attributes (speaker and date).

## What CQP and Korp already support

CQP prints all aligned corpora activated with `show` (`print_all_aligned_lines` in `cqp/print_align.c`). Tested with CWB 3.5.1 on a scratch triple, `SRC` aligned to `TGT1` and `TGT2` (see [Tests](#tests)):
- `show +tgt2 +tgt1; cat` prints one `-->tgt1:` and one `-->tgt2:` line after each hit, or `-->tgt1: (no alignment found)`.
- The aligned lines follow the order of the `ALIGNED` lines in the source corpus’s registry file, **not the order in `show`**.
- Several alignment constraints combine as AND: `[word="cat"] :TGT1 [word="kissa"] :TGT2 [word="Katze"]` keeps only the hits that satisfy both.
- Any constraint on an aligned corpus drops the hits that are not aligned in it, even a negated one (`:TGT2 ! [word="Katze"]`). Aligned corpora that are only shown drop nothing.

In Korp:
- `query_parse_lines` (`korp/api/routers/concordance.py:1678–1682`) adds every `-->` line to `kwic[-1]["aligned"][corpus]`, and `KWICRow.aligned` (`concordance.py:440–443`) is already a dict keyed by aligned corpus id. The response shape needs no change.
- The `corpora` pattern already accepts any number of parts (`_CORPUS_SELECTION_PATTERN`, `korp/api/params.py:16`), and `korp/auth.py:117` checks access for every part.
- `query_corpus` uses only `linked[1]` (`concordance.py:1283–1311`): parts after the second are silently ignored.
- The cache checksum (`_concordance_cache_checksum`, `concordance.py:1165–1184`) already includes the whole entry and the cache prefixes of all its parts.

## Design

### API

A `corpora` entry may name several aligned corpora: `BASE|AL1|AL2|…`. A two-part entry works as before. No valid request currently gets anything from a third part, so the change is backward compatible.

- The base query is run once in `BASE`.
- For each aligned corpus in the entry, the `:LINKED_CORPUS:` clause that names it (if any) is appended as an alignment constraint. The constraints combine as AND.
- An aligned corpus without a clause is display-only, as in the EuroParl demo: it drops no hits.
- The row’s `aligned` has one entry per aligned corpus for which the hit is aligned. A missing key means “no alignment”, as now.
- The row’s `corpus`, the `hits_by_corpus` keys and the keys of corpus-specific `within` and `context` values are the whole entry, e.g. `BASE|AL1|AL2:1 sentence`.
- Each base hit is counted once per entry, whereas separate pairs `BASE|AL1,BASE|AL2` return it once per pair.
- `aligned` is in the order of the entry, not in CQP’s registry order. JSON objects are nominally unordered, so clients may also order the rows themselves.

### Python

In `korp/api/routers/concordance.py`:
- **`query_corpus`** (`concordance.py:1281–1311`): loop over `linked[1:]`, with duplicates removed, instead of using `linked[1]`:
  - append the clause of each aligned corpus whose id is in a `:LINKED_CORPUS:` marker;
  - `attributes.add(...)` each aligned corpus, so that `show` activates it.
- **`query_corpus`**, attribute info (`concordance.py:1334–1336` and `1428–1429`): emit `AL; show cd; .EOL.;` for each aligned corpus and read them back in the same order. `linked_corpus` becomes a list.
- **`query_parse_lines`**: no change in the logic, as `p_attrs` and `s_attrs` are already built for every corpus in `attrs`. Reorder `aligned` to the order of the entry, e.g. at the end of the row or in `query_and_parse`.
- **Route description** (`concordance.py:73–89`): describe entries with several aligned corpora, display-only aligned corpora and the AND of constraints; the `KWICRow.aligned` description.
- **CHANGELOG** entry under “Unreleased”.

Unchanged:
- **Caching:** the checksum already covers the whole entry; entries that differ only in their display-only aligned corpora get separate cache entries, which is correct but not optimal.
- **Context and `within`:** aligned lines are the beads covering the match, independent of the context; `within` is already placed after the base query when there are clauses.
- **Unknown or non-aligned part:** as now, a CQP error with a constraint and no aligned line without one. Possibly check against `attrs[base]["a"]` (see [Open questions](#open-questions)).

### Alternatives rejected

- **A separate display parameter** (e.g. `show_aligned=BASE:AL2|AL3`): it would let entries that differ only in display-only corpora share the query cache. But it needs its own access check (`auth.py` checks the parts of `corpora` only), its own corpus-specific syntax and its own handling in the frontend.
- **Keeping pairs and merging the rows of the same base hit** in the backend: the pairs are separate searches with different constraints and their own hit counts and pagination, so merging them is complex and ambiguous.

### Limitations

- **Pairwise alignment only:** each aligned row comes from the alignment of the base corpus to that corpus; alignments between the aligned corpora are not used.
- **A match spanning several beads:** CQP shows the beads from the match start to the match end for each aligned corpus, as now. The beads of different aligned corpora may differ in extent.
- **Cost:** one aligned line per aligned corpus per hit. With `pabivus_*` and all versions selected, that is 24 aligned lines per hit; CQP keeps each aligned corpus loaded.

## Structural attributes for aligned regions

The design of [aligned-structs](Kielipankki-Korp-backend-aligned-structs) generalizes: its block of commands is repeated for each aligned corpus, reactivating the page before each alignment-constraint subquery:

```
KorpPage;
KorpPageAl1 = <match> [] :TGT1 [] !;
dump KorpPageAl1;
.EOL.;
KorpAligned1 = from KorpPageAl1 to TGT1;
tabulate TGT1:KorpAligned1 match text_title;
.EOL.;
KorpPage;
KorpPageAl2 = <match> [] :TGT2 [] !;
…
```

Tested with CWB 3.5.1 on 2026-12-17 on a sorted page: each target got the values of its own beads, and the hits unaligned in only one target were dropped only for that target. `aligned_structs` is already keyed by aligned corpus id. The cost becomes N × (2 + number of attributes) commands per page, for N aligned corpora.

## Frontend

`frontend-vue` (at `d680f05`) needs these changes; the old AngularJS frontend also reads only the first entry of `aligned` (`app/scripts/result_controllers.js:185–196`).

Request:
- **`CorpusSetParallel.stringify()`** (`src/core/corpora/CorpusSetParallel.ts`) builds one pair per language from `getLinksFromLangs`: `MAIN|EN,MAIN|SV`. Group by main corpus into `MAIN|EN|SV`.
- **`getAttributeQuery`** (`context` and `within`) must use the same entries. For a pivot corpus (`linked_to.length > 1`) it takes the value from the linked corpus’s config; with several linked corpora it needs a rule, e.g. the first one.
- **Query semantics:** with query rows for EN and SV, the clauses now combine as AND within one search, instead of one search per pair with only its own clause. This is a visible change, but arguably what the UI implies.
- **Display-only languages:** a way to show a language without a constraint, e.g. checkboxes like the demo’s, or by leaving out the clause for an empty query. A clause `[]` would drop the hits unaligned in that language.
- `getParallelCqp` (`src/core/search/parallel.ts`) already lists all corpora of a language in a marker and needs no change for the clauses themselves.

Results:
- **`massageData`** (`src/core/kwic/kwic.ts:164–184`) reads only `Object.entries(row.aligned)[0]`. Create one linked row per aligned corpus, in the order of the selected languages, optionally with a “not aligned” placeholder row for a language without an entry.
- **Heading:** `splitFirst("|", corpusId)` gives `en|sv` as the corpus id for the heading row, so `settings.corpora[id]` is undefined. Decide whose title the heading shows (now the aligned corpus’s title, which in SB names the pair).
- **`rowOut.link`** is a single id. `KwicRow.vue` uses it for the border styling and `KwicToken.vue` (`isLinkedToSelected`) for the word-link highlighting via `wordlink-<lang>`, which works per language. Both need a list, or each linked row needs to point to its main row.
- **`KwicRowLinked.vue`** centres the linked row against `previousElementSibling`, which would be the previous linked row; it must find the main row.
- **`CorpusSetParallel.get()`** takes the last part of `A|B|C`; check its callers.
- **Export** (`src/core/kwic/export.ts`) must include all linked rows.
- **Sidebar:** the structural attributes of linked rows, from aligned-structs.

## KP plugins

- The protected-structs plugin’s `filter_result` (porting plan, step 3) must mask the `structs` of every entry in `aligned` (and in `aligned_structs`), not only the first.
- `korpexport`/`kwicdownload` must export all aligned entries.

## Tests

- **Aligned test corpora:** `tests/corpusutils.CWBEncoder` does not support them yet; commit 1 of [KWIC separators](Kielipankki-Korp-backend-KWIC-separators#tests) adds the support. Here a base corpus aligned to two targets is needed. `cwb-align-encode` needs the `ALIGNED <target>` lines in the source registry file first.
- **Test corpora:** a base corpus aligned to two targets whose `ALIGNED` lines are in a different order from the order in the test request, with at least:
  - a hit aligned in both;
  - a hit aligned in only one target;
  - a 2:1 bead in one target, so that the aligned regions of the targets differ in extent.
- **Functional tests** (`tests/functional/test_concordance.py`):
  - display-only aligned corpora: no hits dropped, `aligned` without the key of an unaligned target;
  - a constraint on one target and on both (AND);
  - `aligned` in the order of the entry;
  - corpus-specific `within` and `context` keyed by the entry;
  - sorting and the cache (`use_cache`);
  - two-part entries unchanged.

The scratch triple used on 2026-12-17: `SRC` (5 sentences, two texts) aligned to `TGT1` (1:1, `s3` unaligned) and `TGT2` (`s1`+`s2` to one sentence, `s4` unaligned), encoded with `cwb-encode`, `cwb-make` and `cwb-align-encode -D` from hand-written alignment files.

## Proposed commit series

1. ~~Support aligned corpora in the test corpus encoding (`tests/corpusutils.py`).~~ Done in `fix/kwic-separators` (`3155f9d` in SB `dev`), with the aligned test corpora `testcorpus8` and `testcorpus9`.
2. Support several aligned corpora in a `corpora` entry: `query_corpus`, the order of `aligned`, route description, tests and a CHANGELOG entry.

## Order and dependencies

- After `fix/kwic-separators`, which changes the same functions and adds aligned test corpora: merged into SB `dev` on 2026-12-21 (PR #82).
- Before `feature/aligned-structs` (item 2), so that it is written with the loop over aligned corpora from the start; the backend change here is small.
- PR #79 (`feature/secondary-contexts`) changes the same file: merged into SB `dev` on 2026-12-21.
- On the Flask `future` branch (Korp 8.2) the same code is in `korp/views/query.py` (`linked[1]` at lines 421–428; the parsing at 701–702); a backport is straightforward if KP needs this before Korp 9.

## For SB (the issue and the PR description)

- A `corpora` entry can name several aligned corpora, `BASE|AL1|AL2`, to show a hit with its aligned regions in several languages, as in the CQP EuroParl demo.
- `:LINKED_CORPUS:` clauses for the aligned corpora combine as AND; aligned corpora without a clause are only shown.
- Two-part entries are unchanged, and the response shape is unchanged (`aligned` was already keyed by corpus id).

## Open questions

- Should SB accept the extended `corpora` syntax, or prefer a separate parameter?
- A configurable maximum number of aligned corpora per entry (cf. `pabivus_*`)?
- Reject an unknown or non-aligned part explicitly, with a clear error, instead of the CQP error or silence?
- Should the frontend show a “not aligned” placeholder row, and offer display-only languages?
