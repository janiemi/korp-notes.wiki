# Kielipankki Korp backend: structural attributes for aligned regions in parallel corpora

_Created by Claude (Opus 5.5) with Claude Code on 2026-12-17, from the code of `sb-dev` (`368cef1`), the CWB source and tests with CWB 3.5.1, at Jyrki Niemi's request. Later edits may be by others._

**This page covers the Korp backend only** (with a note on the frontend changes it needs). It is the plan for item 2 of [Kielipankki Korp backend: new features](Kielipankki-Korp-backend-new-features), the branch `feature/aligned-structs`. The conventions of the [porting plan](Kielipankki-Korp-backend-porting-plan) for branches, commits, code style and checks apply. Line numbers refer to `sb-dev` at `368cef1` (2026-12-15) and go stale as `sb-dev` moves.

Jira: none yet. SB issue: none yet (no existing SB issue covers this; checked 2026-12-17).

A `feature/` branch, as it adds data to the `/concordance` response.

## Problem

When searching a parallel corpus (`corpora=BASE|ALIGNED`), the aligned part of a KWIC row has only positional attributes. The structural attributes requested with `struct_attributes` (the per-row `structs`, typically `text_*` and `sentence_*`) are missing for it.

The cause is in CQP (`cqp/print_align.c`, `print_all_aligned_lines`, and `compose_kwic_token` in `cqp/concordance.c`):
- `PrintStructures` is never printed for aligned lines. The source says: “printing structural attribute values in the aligned regions doesn't seem to make a lot of sense”.
- Structural attributes in `show` are copied to the aligned line, but only as tags where a structure starts or ends inside the aligned region (the alignment bead). A 1:1 sentence bead gets `<sentence_id t5>…</sentence_id>`, but enclosing structures such as `text` or `paragraph` never appear.

The backend already parses such tags in aligned lines (`query_parse_lines`, `concordance.py:1644–1646`, computes `s_attrs` per corpus), but the frontend drops them (see [Frontend](#frontend)).

## CQP’s translation of query results

CQP 3.4.9 and newer can “translate” a named query result to an aligned corpus (CQP Manual, section 5.3, `cwb-doc/manuals/cqp_manual/aligned.tex`):

```
Time = from Zeit to EUROPARL-EN;
tabulate EUROPARL-EN:Time match text_date;
```

Details that matter here, from `do_translate` in `cqp/parse_actions.c` and tests with CWB 3.5.1:
- Each match is replaced by the whole bead aligned to the **match start** (`cl_cpos2alg` of `range[i].start` only). `cat` instead shows the beads from the match start to the match end.
- Matches whose start is not aligned are **silently dropped**, so the result can have fewer rows than the source.
- Duplicates are kept: several matches in one bead give identical target ranges.
- The source’s **sort order is ignored**: the result follows the corpus order of the source matches.
- `tabulate` with an attribute that the target corpus lacks fails as a whole: `Can't find attribute ``x'' for named query Trans`, with no output.
- Do not `cat` the translated result without activating the target corpus first (it corrupts the context descriptor). `dump` and `tabulate` are safe.
- An empty source gives an empty result without errors.

## Design

### CQP commands

Appended in `query_corpus` (`concordance.py:1187–1448`) after `cat Last {start} {end};` (`concordance.py:1399`), for a linked pair with `struct_attributes` and without `no_results`. `TGT` is the uppercase aligned corpus id; one `tabulate` per attribute in `struct_attributes`:

```
.EOL.;
KorpPage = Last;
cut KorpPage {start} {end};
KorpPage;
KorpPageAl = <match> [] :TGT [] !;
dump KorpPageAl;
.EOL.;
KorpAligned = from KorpPageAl to TGT;
tabulate TGT:KorpAligned match, matchend;
.EOL.;
tabulate TGT:KorpAligned match text_title;
.EOL.;
tabulate TGT:KorpAligned match sentence_id;
.EOL.;
```

How each step handles the details above:
- **Page only:** `cut` limits the translation to the hits of the current page. It follows the sort order of `Last` (including `sort randomize`) since CQP 3.4.15. With `free_order`, `Last` is already cut to the page (`concordance.py:1377–1381`), so the `cut` is skipped.
- **Dropped rows:** the alignment-constraint subquery `<match> [] :TGT [] !` (the manual’s own recipe) keeps only the matches whose start is aligned. `<match> []` makes the constraint test the bead of the match start, the same bead that the translation uses, and the keep operator `!` returns the whole matches. After it, nothing is dropped, so the rows of `dump KorpPageAl` and of each `tabulate` correspond one to one.
- **Sort order:** the result is in corpus order, not in the order of the KWIC rows. So the backend builds a map from the source match start to the aligned values and looks each row up by `match["position"]` (the cpos in the `cat` header, i.e. the match start). Duplicate starts map to the same bead, so the map is unambiguous. With CQP 3.4.12–3.4.14, where `cut` ignores the sort order, a sorted page would get the wrong hits translated: values would be missing for some rows, but never wrong.
- **Missing attributes:** a separate `tabulate` per attribute, so that a missing one only gives an empty block between the `.EOL.` markers. `struct_attributes` is the union over all selected corpora, so this is common. The error message must be ignored in `run_cqp` (`korp/cwb.py:220`), e.g. by treating `Can't find attribute` like `No such attribute:` under `ignore_missing_display_attributes`. Filtering the attributes beforehand is not possible in one CQP run: the commands are written before the output of `show cd` is read.
- **Value at the start of the bead:** `match <attr>`, as `PrintStructures` gives the value at the match start for the base row. `match .. matchend <attr>` would give one value per token, separated by spaces, which is ambiguous.
- **No separator ambiguity:** one value per line, so spaces, `/`, `<`, `>` and TABs in values are harmless, unlike in the KWIC lines ([KWIC separators](Kielipankki-Korp-backend-KWIC-separators)).
- **`tabulate … match, matchend`** gives the bead’s cpos range. It is not needed for the response, but it serves as a check that the blocks have the same number of rows; it can be dropped if not wanted.

The cost is one subquery, one translation and a few `tabulate` commands over at most one page of hits, in the same CQP process.

**Several aligned corpora per entry** ([multiple-aligned](Kielipankki-Korp-backend-multiple-aligned), `BASE|AL1|AL2`): repeat the block from `KorpPage;` on for each aligned corpus, with names numbered per corpus (`KorpPageAl1`, `KorpAligned1`, …). `KorpPage;` must be reactivated before each subquery. Tested with CWB 3.5.1 on 2026-12-17 on a sorted page with two targets: each target got the values of its own beads, and a hit unaligned in only one target was dropped only for that target. The cost is then multiplied by the number of aligned corpora.

### Python

In `korp/api/routers/concordance.py`:
- **`query_corpus`:** append the commands above. Use names that cannot clash with the cache’s named queries (`concordance_data_…`).
- **`query_parse_lines`** (`concordance.py:1617–1708`): stop at `cqp.END_OF_LINE` instead of consuming all lines, as `cat` is no longer the last command. A KWIC line never equals the marker, as it starts with a cpos or `-->`.
- **New helper**, e.g. `_read_aligned_structs(lines, aligned_corpus, struct_attributes)`: reads the `dump` block and the `tabulate` blocks and returns `{source match start: {attr: value}}`. An attribute with an empty block is omitted. Convert undefined values as `cqp.translate_undef` does elsewhere (to be checked in the tests).
- **`query_and_parse`** (`concordance.py:1711–1752`): add the values to each row that has `aligned`, as `aligned_structs[aligned corpus id]`.
- **`KWICRow`** (`concordance.py:422–443`): new field `aligned_structs: dict[str, dict[str, str | None]]`, “Structural annotations requested with `struct_attributes` for the aligned region, keyed by aligned corpus id”. A new field next to `aligned` instead of a change to the type of `aligned`, which would break the API.
- **Route description** (`concordance.py:74–89`): mention `aligned_structs`.
- **CHANGELOG** entry under “Unreleased”.

### Alternatives rejected

- **`cat` of the translated result with `PrintStructures`:** CQP tolerates missing attributes there, but it reuses the fragile `PrintStructures` parsing (`><` in values) and requires activating the target corpus and changing the display settings.
- **A second CQP run** with `undump` of the page’s match positions: it could tabulate only the attributes the target corpus has, in one command, but it costs another CQP process and a temporary file (or the cached query).
- **Translating the whole `Last`:** no `cut` needed, but the cost grows with the total number of hits.

### Limitations

- **A match spanning several beads:** the values come from the bead of the match start, while `cat` shows all the beads from start to end. Translating the match end too (`set … match matchend`) would be possible, but not worth it for a rare case.
- **A 1:2 bead** (one base sentence, two aligned sentences): the value of the first aligned sentence, consistent with `PrintStructures` for the base row.
- **Several aligned corpora per row:** with `BASE|ALIGNED` pairs, each row has one aligned corpus. [Multiple-aligned](Kielipankki-Korp-backend-multiple-aligned) allows several per entry; the field is keyed by corpus id, like `aligned`, so it needs no change, only the loop described above.

## Frontend

`frontend-vue` needs changes for the values to be shown (`src/core/kwic/kwic.ts:164–184`):
- The linked row gets no `structs`: set them from `aligned_structs`.
- The aligned tokens drop their `structs` (`omit(token, "structs")`), so the tags of `show`n structural attributes in aligned lines are lost too; convert them as for the base row.
- The sidebar must show the structural attributes of a linked row.
- `row.aligned` is read only for its first entry; with one aligned corpus per row this is enough, but [multiple-aligned](Kielipankki-Korp-backend-multiple-aligned#frontend) needs one linked row per entry.

## Tests

- **Aligned test corpora:** `tests/corpusutils.CWBEncoder` does not support them yet. The same support is commit 1 of [KWIC separators](Kielipankki-Korp-backend-KWIC-separators#tests); whichever branch comes first adds it. `cwb-align-encode` does not add `ALIGNED <target>` to the source corpus’s registry file: it fails with “alignment attribute … not declared in registry file” until the line is added.
- **Test corpora:** a pair with `text_title` and `sentence_id` in both, and at least:
  - a 1:1 bead;
  - a 2:1 bead (two base sentences, one aligned);
  - a 1:2 bead;
  - an unaligned base sentence;
  - a base text spanning several beads, so that `text_*` values come from enclosing structures;
  - a structural attribute only in the base corpus (missing in the target), and one only in the target.
- **Functional tests** (`tests/functional/test_concordance.py`):
  - `aligned_structs` for each bead type, and none for the unaligned hit;
  - sorted results (`sort`, including `random`), where the corpus order and the row order differ, and a page that starts after the first hit;
  - free-order queries;
  - an attribute missing in the target is omitted, without an error;
  - an undefined value (a token outside any region of the structure, if the test corpora allow it);
  - cached results (`use_cache`);
  - no `aligned_structs` without `struct_attributes`, and the base row’s `structs` unchanged.

A scratch pair (`SRC` aligned to `TGT`: 1:1, 2:1, unaligned and 1:1 beads) was used for the tests with CWB 3.5.1 on 2026-12-17, encoded with `cwb-encode`, `cwb-make` and `cwb-align-encode -D` from a hand-written alignment file. The hits of the commands above for `[lemma="cat"]` at cpos 0, 6, 10 and 13 gave `t1`, `t2` (the 2:1 bead), nothing (unaligned) and `t5`, with the right `text_title` values.

## Proposed commit series

1. ~~Support aligned corpora in the test corpus encoding (`tests/corpusutils.py`).~~ Done in `fix/kwic-separators` (`3155f9d` in SB `dev`), with the aligned test corpora `testcorpus8` and `testcorpus9`.
2. Make `query_parse_lines` stop at `.EOL.` (no behaviour change).
3. Ignore missing attributes in `tabulate` in `run_cqp` when `ignore_missing_display_attributes` is set.
4. Add `aligned_structs` to `/concordance` rows: CQP commands, reading the output, response model, route description, tests and a CHANGELOG entry.

## Order and dependencies

- Independent of the plugin work.
- `fix/kwic-separators` (PR #82) and PR #79 (`feature/secondary-contexts`) changed `query_corpus` and `query_parse_lines`; both were merged into SB `dev` on 2026-12-21, so base this branch on `dev` from then on.
- Do this branch after `feature/multiple-aligned`, which changes the handling of aligned corpora in `query_corpus`, so that the commands are written with the loop over aligned corpora from the start.
- On the Flask `future` branch (Korp 8.2) the same code is in `korp/views/query.py` (`query_corpus` and `query_parse_lines`), with `show_struct` as the parameter name; a backport is straightforward if KP needs this before Korp 9.

## For SB (the PR description)

- Parallel corpora get the same `struct_attributes` values for the aligned region as for the base row, e.g. the title or the sentence id of the translation.
- It uses CQP’s own translation of query results (CQP 3.4.9+; `cut` following the sort order needs 3.4.15+), only for the current page.
- The response gets a new field, so existing clients are not affected.

## Open questions

- Should KP need this in the interim deployment (`kp/deploy`, Flask), or only after the move to Korp 9?
- Value for an undefined structure in `tabulate`: to be checked and converted consistently with `structs`.
- Raise the minimum CWB version to 3.4.15 for this, or accept missing values with older versions? `fix/kwic-separators` raised the minimum to 3.4.25 anyway (merged 2026-12-21), so the question is moot.
