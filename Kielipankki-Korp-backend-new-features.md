# Kielipankki Korp backend: new features

_Created by Claude (Opus 5.5) with Claude Code on 2026-12-16, from the code of `sb-dev` (`368cef1`) and tests with CWB 3.5.1, at Jyrki Niemi's request. Later edits may be by others._

**This page covers the Korp backend only.** It plans features and fixes that the current Kielipankki Korp does not have, to be proposed to SB. Ports of existing KP features are in the [porting plan](Kielipankki-Korp-backend-porting-plan); its conventions for branches, commits, code style and checks apply here too. The overall plan and the inventory are in [Kielipankki Korp backend: current state](Kielipankki-Korp-backend-current-state). Each feature has a summary here; a longer plan goes on a page of its own.

| # | Feature | Branch | Status |
|---|---|---|---|
| 1 | [Unambiguous KWIC output with CQP’s separator options](Kielipankki-Korp-backend-KWIC-separators) | `fix/kwic-separators` | planned 2026-12-16; SB issue [#80](https://github.com/spraakbanken/korp-backend/issues/80) opened 2026-12-17; not started |


## 1. Unambiguous KWIC output with CQP’s separator options (`fix/kwic-separators`)

Plan: [Kielipankki Korp backend: unambiguous KWIC output with CQP’s separator options](Kielipankki-Korp-backend-KWIC-separators). Jira: [KP-12446](https://jira.eduuni.fi/browse/KP-12446). SB issue: [#80](https://github.com/spraakbanken/korp-backend/issues/80). Related: the `charcoder` port in the porting plan ([KP-12264](https://jira.eduuni.fi/browse/KP-12264)).

- **Problem:** the backend parses CQP’s default KWIC output (tokens separated by spaces, values by `/`, structure tags `<name value>`) with heuristics. A space, `/`, `<` or `>` in an attribute value therefore drops the row without an error or puts the values out of sync. The same applies to aligned rows. KP has worked around this with `charcoder` and encoded corpora, SB with Sparv’s CWB export, which replaces spaces with `_` and removes `/` in positional attributes (except in `word`).
- **Fix:** set CQP’s `AttributeSeparator`, `TokenSeparator` and `StructureDelimiter` to the C0 information separators US, RS and GS, and the match delimiters to STX and ETX, all as constants in `korp/cqp.py`. Then rewrite the KWIC parsing to split on them.
- **Requires:** CWB 3.4.25 or newer (now 3.4.12). Recommendation: raise the minimum and ask SB whether the old parser should be kept for older CWB versions.
- **Effect on KP:** `charcoder` stays for the existing corpora; the fix makes it possible to retire it after re-encoding the corpora without the special-character encoding (except possibly for `|`).
- **Order:** independent of the plugin work; start after PR #79 is merged, as both change `concordance.py`.
