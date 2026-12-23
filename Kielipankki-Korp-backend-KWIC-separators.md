# Kielipankki Korp backend: unambiguous KWIC output with CQP’s separator options

_Created by Claude (Opus 5.5) with Claude Code on 2026-12-16 (moved from [new features](Kielipankki-Korp-backend-new-features) on 2026-12-17), from the code of `sb-dev` (`368cef1`) and tests with CWB 3.5.1, at Jyrki Niemi's request. Later edits may be by others._

**This page covers the Korp backend only.** It is the plan for item 1 of [Kielipankki Korp backend: new features](Kielipankki-Korp-backend-new-features), the branch `fix/kwic-separators`. The conventions of the [porting plan](Kielipankki-Korp-backend-porting-plan) for branches, commits, code style and checks apply. Line numbers refer to `sb-dev` at `368cef1` (2026-12-15) and go stale as `sb-dev` moves.

Jira: [KP-12446](https://jira.eduuni.fi/browse/KP-12446). SB issue: [#80](https://github.com/spraakbanken/korp-backend/issues/80) (opened 2026-12-17, from this plan; closed 2026-12-21). SB PR: [#82](https://github.com/spraakbanken/korp-backend/pull/82), **merged** 2026-12-21. Related: the `charcoder` port in the porting plan ([KP-12264](https://jira.eduuni.fi/browse/KP-12264)).

A `fix/` branch, as it fixes rows that are dropped or parsed wrongly; to SB it is a bug fix, even though KP has worked around the bug with `charcoder` instead of fixing it.

## Problem

CQP’s default KWIC output separates tokens with a space and the attribute values of a token with `/`, and prints structure tags as `<name value>` within tokens and in the `PrintStructures` prefix `<name value>…: `. `query_parse_lines` and its helpers (`korp/api/routers/concordance.py:1451–1700`) parse this with heuristics, so a space, `/`, `<` or `>` in a value breaks the row. KP has avoided this by encoding ` /<>|` in its corpora as U+007F–U+0083 and decoding them in the `charcoder` plugin.

SB avoids most of it in Sparv’s CWB export (`make_token_line` in `sparv/modules/cwb/cwb.py`; the handling of spaces and `/` is unchanged since 2020, the same in Sparv 5.3.1 and on the unreleased `dev` at `1afb1887`, 2026-12-09; its docstring: “Whitespace and / need to be replaced for CQP parsing to work. / is only allowed in the word itself.”):
- In `word`, whitespace and newlines become `_`, with a warning. A `/` is kept, as the backend splits a token on `/` from the right, so the word absorbs any extra slashes.
- In the other positional attributes, spaces become `_`, and `/` is **removed**.
- `<`, `>` and `&` are written as entities and decoded by `cwb-encode -x`, so the corpora do contain literal `<` and `>`.
- Structural attribute values are only XML-escaped, so they can contain spaces, `/`, `<` and `>`.
- Control characters (Unicode category Cc) are removed from the source text on import by default (the importers’ `keep_control_chars: false`), and again from token lines in the CWB export, except TAB, LF and CR. Structural attribute values are not filtered separately in the export.
- Since `dev` commits `a66df0bc` (2026-06-12) and `a8f48386` (2026-08-14), not yet released: TAB, LF and CR in annotation values, structural attribute values included, are written as `&#9;`, `&#10;` and `&#13;`. As `cwb-encode -x` decodes only the five named entities, they stay in the corpus as these literal strings, so a TAB can no longer get into a structural attribute value (the cause of SB issue #6).

So SB’s corpora lose data (spaces and underscores become indistinguishable, and slashes disappear from lemmas and tags), and a `>` in a structural attribute value can still break rows in them. Corpora not built with Sparv, such as KP’s or other Korp installations’, get none of this protection.

Reproduced on 2026-12-16 through `/concordance` with a small corpus (positional attributes `word`, `lemma`, `msd`, structural attributes `text_title`, `sentence_id`) and an aligned corpus:

| Value | Result |
|---|---|
| Space in a positional attribute (`New York`, `N N`) | Row dropped |
| `/` in a positional attribute (`and/or`, `C/C`) | Values out of sync: word `and/or/and/or`, lemma `C`, msd `C` (the token is split on `/` from the right) |
| `>` in a structural attribute shown in tokens (`sentence_id="s6>x"`) | `id` becomes `s6`, and the word becomes `x>Gamma` |
| `><` or `>:  ` in a `PrintStructures` value | Row dropped |
| Aligned line that fails to parse (e.g. a space in a value) | The aligned part of the row is dropped |
| `<b>`, `x<y`, `a>b` in token values; a space or a leading `<` in a structural attribute value | Correct, partly by luck |

Rows are dropped without an error (`query_parse_lines` catches `IndexError` and `ValueError`), while the hit counts still include them. A related limitation is already on the current-state page under Upstream issues: a structure with a value but no attribute name (`<line 1>`) drops the row.

Also found by reading the code, not reproduced: an aligned line is attached to `kwic[-1]`, so if its base row was dropped and the aligned line itself parses, it ends up in the previous row.

## CQP options

From the CQP manual (`cqp_manual/interfacing.tex`, appendix) and `cqp/concordance.c`:
- `AttributeSeparator` (CWB 3.4.18) replaces the `/` between the attribute values of a token.
- `TokenSeparator` (3.4.24) replaces the space between tokens.
- `StructureDelimiter` (3.4.25) is added before and after each structure tag within a token (default: empty). It is needed too: without it, a `>` in a structural attribute value inside a token stays ambiguous.
- None of them affect the `PrintStructures` prefix.
- The strings must be given literally in the `set` command; CQP has no escape sequences.

Chosen separators: the ASCII information separators, as constants in `korp/cqp.py`:
- `AttributeSeparator`: US `\x1f`
- `TokenSeparator`: RS `\x1e`
- `StructureDelimiter`: GS `\x1d`

Why these:
- TAB, which the CQP manual suggests, can occur in structural attribute values: `cwb-encode` keeps a TAB from an XML attribute value (checked with `cwb-s-decode`).
- Other C0 controls pass through `cwb-encode` unless the corpus is encoded with `-C`, which replaces them with `?`. In practice they do not occur in text, and Sparv removes them from the source text by default, so they are practically absent from SB’s corpora.
- Private-use characters were rejected: real text uses them (e.g. MUFI characters in historical texts). They also make Python’s decoding and splitting about 60 % slower, as a line then needs two bytes per character, although that is only about 16 ms per 1,000 KWIC lines of 60 tokens.
- Unicode noncharacters (U+FDD0–U+FDEF) would be acceptable, but `cwb-encode` does not reject them either, and as multi-byte characters they have the same cost.
- The C0 characters do not collide with `charcoder`’s U+007F–U+0083.
- `str.splitlines()` treats `\x1c`–`\x1e` as line breaks. `CWB._iter_lines` already splits on `"\n"` only (`korp/cwb.py:102–116`), but new code must not use `splitlines()`.

## Output format with the options

Observed with CQP 3.5.1 (TS, AS and SD stand for the three separators):
- Base line: `<cpos>: ` + optional `<name value>…<name value>: ` (`PrintStructures`, value-less `<name>`) + TS + tokens separated by TS.
  - In word and structure contexts, the TS after the prefix is always there, also with an empty left context. In a character context, it is not (see below).
- Aligned line: `--><corpus>: ` + tokens separated by TS, with no `PrintStructures` and no leading TS; or `--><corpus>: (no alignment found)`.
- Token: zero or more SD`<name value>`SD or SD`<name>`SD, then the attribute values separated by AS, then zero or more SD`</name>`SD.
- With `LeftKWICDelim` set to the left delimiter + TS and `RightKWICDelim` to TS + the right delimiter, the match delimiters are tokens of their own, as now with the spaces.
- `PrintStructures` values are printed in the order of the `set PrintStructures` list.

Character contexts (e.g. `default_context=20 chars`; Korp passes the unit to CQP, which accepts `char`, `chars`, `character` and `characters`) differ. Pointed out by Martin Hammarstedt in SB issue #80 and checked on 2026-12-17. They are now rejected (see Design), so this is background only:
- The left context follows the `PrintStructures` prefix (or `<cpos>: `) directly, with no TS, unless it is empty.
- The left context is always exactly N characters (code points, as Python’s `len` counts them), separators and tags included. CQP cuts it at an arbitrary character, even in the middle of a value or a structure tag (`id s2>`SD`and/or`AS`and/or`). Near the start of the corpus, CQP pads it on the left with spaces to N characters.
- The right context, after the right delimiter and TS, is also exactly N characters and cut at its end (`here`AS, SD`</sent`), except that it is shorter, without padding, when it reaches the end of the corpus.
- Aligned lines are not affected: CQP prints the whole aligned region.
- No frontend or corpus config of KP or SB uses character contexts (all use `1 sentence`, `1 paragraph` or `1 link`), so they come only from direct API use.
- The current backend already handles them badly, also with ordinary values: edge fragments become tokens (`pha`/`alpha` from a cut `Alpha`, `./.<`/`sent` from a cut `</sentence_id>`), and rows are dropped (with `20 chars`, none of the 4 hits of a test query got a row).
- CQP also gives 25 characters of context, silently, when the context unit is neither words nor a structural or alignment attribute of the corpus, such as `1 paragraph` for a corpus without `paragraph` (`verify_context_descriptor` in `cqp/context_descriptor.c`; checked 2026-12-17). This cannot be rejected in the parameters, as it depends on the corpus (see Design).
- A parser for character contexts was implemented on 2026-12-17 (about 100 lines of code: the prefix found by the left context width, partial edge tokens dropped, padding recognized by comparing the token count with the match position) before SB decided to reject them.

A value containing `-->corpus:` is harmless: the header is recognized only at the start of an output line, and a value cannot contain a newline. A proof-of-concept parser parsed all base and aligned rows of the test corpora correctly.

What remains ambiguous:
- A `PrintStructures` value containing `><` followed by the name of the next printed attribute and a space.
- An aligned region of one token whose word is exactly `(no alignment found)`, when only `word` is shown and no structure tag is printed; the current format has the same ambiguity.
- Values containing the separator characters themselves, possible only in a corpus encoded without `-C`.

## Design

- **Constants** in `korp/cqp.py`, together with `LEFT_DELIM` and `RIGHT_DELIM` (`korp/cqp.py:15–16`): `ATTRIBUTE_SEPARATOR`, `TOKEN_SEPARATOR` and `STRUCTURE_DELIMITER`.
  - A comment on the choice and on the constraints on the values:
    - all distinct, and none contained in another;
    - no CR or LF;
    - no `'`, which would end the quoted string in the `set` command;
    - no backslash, which CQP’s lexer treats as an escape.
  - Constants, not settings: a different value is a one-line code change, and a setting would be added only for a speculative need.
  - The code must not assume that the values are single characters: split with `str.split`, and build regular expressions from the constants with `re.escape` at call time (`re` caches compiled patterns), so that a test can monkeypatch them.
- **Match delimiters:** change `LEFT_DELIM` from `---:::` to STX `\x02` and `RIGHT_DELIM` from `:::---` to ETX `\x03` (“start of text” and “end of text”).
  - Reproduced 2026-12-16: a corpus word `---:::` or `:::---` disappears from the row when only `word` is shown. The match start or end is also set at it, so a delimiter word after the real one moves the highlighted match.
  - A collision needs a token that is exactly the delimiter string: only `word` shown and no structure tag printed on that token. That is the same with the new separators. Control characters cannot collide in corpora encoded with `cwb-encode -C`, and practically not in corpora built with Sparv.
  - Tested with CQP 3.5.1.
  - The delimiters are used only within the backend (not by the plugins or the frontend), so changing them affects nothing else.
- **CQP command** in `query_corpus` (`concordance.py:1384–1392`):
  - Add `set AttributeSeparator '…'; set TokenSeparator '…'; set StructureDelimiter '…';`.
  - Put `TOKEN_SEPARATOR` into the KWIC delimiters instead of the spaces (`LEFT_DELIM + TOKEN_SEPARATOR`, `TOKEN_SEPARATOR + RIGHT_DELIM`), so that they stay tokens of their own.
- **`PrintStructures`** (`_parse_line_structs`, `concordance.py:1470–1506`):
  - The prefix ends at the first `": " + TOKEN_SEPARATOR` (character contexts, where it would not, are rejected).
  - Split it with a regular expression built from the names actually printed, in the order of `set PrintStructures`. That is `struct_attributes` restricted to the corpus’s structural attributes, so it needs an ordered list instead of the set `ls_attrs`.
  - A value-less `<name>` gives `None`, as now.
  - The `><` heuristic goes away.
  - Check in the tests that CQP skips requested attributes missing from the corpus (run with `ignore_missing_display_attributes=True`).
- **Tokens** (`_TokenParseState` and `_parse_tokens`, `concordance.py:1509–1614`):
  - Split the line on `TOKEN_SEPARATOR`.
  - For each token, separate the SD-wrapped tags from the attribute values with a regular expression. Opening and closing tags are told apart by `</`, and an opening tag is split into name and value at its first space.
  - The values are split on `ATTRIBUTE_SEPARATOR` with `strict=True`, as now.
  - The state for structure values split across words goes away, so `_TokenParseState` shrinks or disappears.
  - The result keeps the current `structs` shape exactly (`open` as a list of `{tag: {attr: value}}`, `close` deduplicated, in the current order), as the API returns it. Since `feature/secondary-contexts` (PR #79, amended 2026-12-17), `_parse_tokens` also gets `limit_s_attrs` and returns the boundaries of those structures separately, under their exact names (`_LimitBoundaries`); the new parser must keep that.
  - Keeping the `structs` shape exactly also keeps the structure names cut at the first underscore (`split("_", 1)` and `split("_")[0]`; see “Upstream issues found” in the current-state page). The new parser could fix this if it got the corpus’s structural attributes and which of them have values (`-V` in `show cd`); otherwise it is a separate follow-up, like the `<line 1>` limitation.
- **Character contexts: rejected.** **Decided:** SB (Martin Hammarstedt in #80, 2026-12-17) rejects them in all context parameters, and wants the rejection as a separate commit in PR #79 (2026-12-18).
  - `split_context` returns a 422 “Character-based contexts are not supported” for a part in characters, in single and combined values. This replaces PR #79’s “Character context cannot be combined”.
  - Committed locally on `feature/secondary-contexts` on 2026-12-18 as `a040a00` (“Reject contexts in characters”), with a Removed entry in the CHANGELOG; not pushed yet.
- **Missing context units: per-corpus fallback.** **Decided:** SB (Martin Hammarstedt in #80, 2026-12-18) suggested it, instead of a 422, which would fail the whole multi-corpus search, or leaving the rows out, which would confuse users. CQP gives 25 characters of context for a unit that the corpus lacks (see above), which the new parser cannot parse, so it would skip the rows with a warning.
  - In `query_and_parse`, after `query_corpus`, check the CQP context of each side (`concordance_params.context[corpus]`) against the corpus attributes that `query_corpus` already reads with `show cd`. Skip the check with `no_results`.
  - Available units: `word`/`words` and the structural and alignment attributes of the (base) corpus, as in CQP.
  - Only the part given to CQP needs checking: since PR #79, `query_parse_lines` ignores limits whose unit the corpus lacks, and a missing CQP unit means that the value has no part in words, as `split_context` would have chosen it.
  - Fallback for a side: the first limit of that side whose unit the corpus has becomes the CQP context and is removed from the limits, so `1 paragraph/1 sentence` becomes `1 sentence` without `paragraph`. With none left, `10 words`.
  - Rerun `query_corpus` with a per-corpus copy of the parameters (`dataclasses.replace` with new `context` and `context_limits` entries), as the parameters object is shared by the parallel per-corpus workers. With caching, the rerun reads the saved match positions; without it, the query runs twice, but only for a misconfigured corpus. `run_cqp` returns the whole output at once, so the first run leaves no CQP process behind.
  - Log a warning with the corpus and the missing unit, so that administrators notice the configuration error.
  - Update the texts from PR #79 that say CQP returns 25 characters of context: the `DefaultContextParam` description in `korp/api/params.py`, the `/concordance` description and the `context` section of the README. A Fixed entry in the CHANGELOG.
  - Rejected alternative: checking the units before the query against the cached attributes of `/corpus_info` (`info.get_corpus_info`), which would add a lookup to every request.
- **`query_parse_lines`** (`concordance.py:1617–1700`):
  - Pass the line instead of `line.split()`.
  - Recognize `(no alignment found)` by comparing the whole remainder.
  - Keep skipping a row that still fails, but log a warning, as a failure now means a bug or a corpus with control characters.
  - Skip the aligned lines of a skipped base row (separate commit).
- **Unchanged:** `_parse_line_header`. `/concordance/sample`, free-order queries and the dependency-relation sentences (`dependency_relations.py:2329`) go through the same code, so they are covered.
- **Minimum CWB version** (README:46, now 3.4.12): raise it to 3.4.25, the version that added `StructureDelimiter`; 3.5.0 is the first stable release that has all three options. **Decided:** SB (Martin Hammarstedt in #80, 2026-12-17) agrees to raise the minimum, and the old parser is not kept.
  - An older CQP presumably fails on the unknown option. Not tested, as no older CQP is installed here.
  - The alternative is to keep the current parser for an older CWB. That needs about 20–30 lines of new code: a CQP version check at startup, as the `set` commands are written before CQP runs, a condition on the `set` commands, and the choice of parser. The real cost is keeping the roughly 110 lines of the current heuristics and testing both paths. The old path can be tested with a current CQP, which prints the old format when the options are not set.
  - Recommendation (before SB’s answer): require 3.4.25 and ask SB in the PR whether they want the old parser kept.
- **Not in this branch:** the `<line 1>` limitation. The new parser would make it easy to fix, but it needs a decision on the output shape for a structure without attribute names. Separate follow-up.

## Tests

- **Aligned corpora in the test data:** `tests/corpusutils.CWBEncoder` has no support for them yet.
  - Add an alignment file next to the VRT files, in `cwb-align` output format (header line, then beads `start end start end type score`).
  - Encode it with `cwb-align-encode -D` and add `ALIGNED <target>` to the source corpus’s registry file. In the scratch test it was added by hand; check whether `cwb-align-encode` does it.
  - Check that the CWB data cache (`tests/data/corpora/cwb-cache`, `_cached_corpus_is_outdated`) also takes the alignment file into account.
- **Test corpora:** a pair, e.g. `testcorpus8` and its aligned corpus (`testcorpus7` is used by PR #79). Ordinary sentences, sentences with each problem character in positional and structural attribute values, one unaligned base sentence, and a `-->corpus:` value. Encoded with `-x`, so `&lt;` and `&gt;` give `<` and `>`.
- **Pinning tests on the current code**, for ordinary values:
  - attribute values;
  - opening and closing structures, nested and value-less;
  - `PrintStructures`, including attributes missing from the corpus;
  - match start, end and position;
  - aligned rows and `(no alignment found)`;
  - free-order deduplication.
- **New tests:** each row of the Problem table, plus the aligned case; cpos 0, where the left context is empty.
- **Character contexts** (in PR #79): a 422 for a single value and for a part of a combined value, in each context parameter.
- **Missing context units:** a single missing unit (`1 nosuch` gives `10 words`); a combined value (`1 nosuch/1 sentence` gives `1 sentence`); a missing unit on one side only; two corpora of which only one has the structure; the rerun with a cached query.
- **Unit tests** of the parsing helpers with fixed CQP output strings, so that the format details are visible without a corpus.
- **Match delimiters:** corpus words `---:::` and `:::---` with only `word` shown.
- **Other separator values:** one functional test with the constants monkeypatched to multi-character values, so that the code keeps working if someone changes them.
- **Skipped aligned lines:** a base corpus with a `<line 1>`-style structure, requested in `attributes`, that the aligned corpus lacks.
- **Possible later fix: stale cached alignments** (finding D13 of the `/review-changes` review, 2026-12-18; only documented for now, in `tests/README.md`).
  - **Problem:** in `tests/corpusutils.py`, `encode_corpora` encodes an alignment only when it encodes its source corpus (`testcorpus8`), and `_cached_corpus_is_outdated` checks only the files of that corpus (VRT or XML, `.info`, `.attrs.yaml` and `.align`). If only the target corpus (`testcorpus9.vrt`) changes, the target is re-encoded, but the cached alignment of the source, with the old positions of the target, is copied from the cache without any error.
  - **Workaround (in `tests/README.md`):** `touch` the alignment file or remove `tests/data/corpora/cwb-cache` after changing the target corpus.
  - **Fix:** also re-encode the source corpus, or at least its alignment, when the target corpus of its alignment is encoded again. `encode_corpora` would read the target’s id from the header line of the `.align` file (`SOURCECORPUS sentence TARGETCORPUS sentence`) and, after encoding all the corpora, encode the alignment of a source corpus copied from the cache if its target was encoded (so `encode_alignment` must work on a copied corpus, whose registry file already has the `ALIGNED` line). Alternatively, `_cached_corpus_is_outdated` could also compare with the target corpus’s source files, which needs the corpora to be checked in dependency order. A test in `tests/testing/test_corpusutils.py`: change the target’s VRT and check that the alignment is encoded again.

## Proposed commit series

Updated on 2026-12-18 after SB’s decisions. Commits 1–5 and 7–8 were implemented on 2026-12-17 (not committed yet; commit 1 was found to be needed during the implementation), and commit 6 is new:

1. Re-encode an outdated cached test corpus from scratch, as `cwb-makeall` keeps the stale index files of the old data (an existing bug in `tests/corpusutils.py`).
2. Support aligned corpora in the test corpus encoding (`tests/corpusutils.py`).
3. Add tests pinning the current KWIC parsing (test corpora and tests for ordinary values).
4. Skip the aligned lines of a skipped KWIC row.
5. Use STX and ETX as the KWIC match delimiters, with a test for corpus words equal to the old delimiters. This does not need the newer CWB, as `LeftKWICDelim` and `RightKWICDelim` are old options.
6. Fall back to an available context unit per corpus (see Design), before the new parser, so that no commit of the series leaves rows out.
7. Use CQP’s separator options to parse KWIC rows: constants, CQP command, parsers, tests for the special characters, the minimum CWB version in the README, and a CHANGELOG entry under “Unreleased”.

The rejection of character contexts is a commit in PR #79 instead (see Design), and the former commit for handling them was dropped. Commits 1–3 could be a `test/` PR of their own, if SB prefers smaller PRs.

**Status (2026-12-19):** committed and reviewed with `/review-changes` on 2026-12-18, then rebuilt on PR #79 `7c2b526` on 2026-12-18–19 (see “Order and dependencies”). The review added an eighth commit, a startup check of the CQP version, kept separate so that SB can reject it on its own. Opened as SB PR [#82](https://github.com/spraakbanken/korp-backend/pull/82) on 2026-12-19, with the aligned test corpus `testcorpus9` in Swedish. After PR #79 was merged (2026-12-21, as `70db919`, `30bfcf1`, `c94dd61`, `3727082`), PR #82 conflicted with it, as it contained PR #79’s commits; Jyrki Niemi rebased it onto SB’s `dev` (head `6a0c18a`), and SB rebase-merged it the same day as `76fc0a3`, `3155f9d`, `ada01e0`, `b6965cd`, `3c26b18`, `0662d42`, `3003581`, `35e2fb4`, without changes. The commits as opened, on `7c2b526`:

1. `4259248` tests: Re-encode outdated cached test corpora from scratch
2. `eec2abd` tests: Support aligned corpora in test corpus encoding
3. `9100067` tests: Test the content of `/concordance` KWIC rows
4. `6602742` Skip the aligned lines of a skipped KWIC row
5. `30a4be4` Use STX and ETX as KWIC match delimiters
6. `beeebea` Fall back to an available context unit per corpus
7. `165303d` Use CQP separator options to parse KWIC rows
8. `c3e04f2` Refuse to start with a CQP older than 3.4.25

Changes from the plan above, made in the review:

- Commit 6 logs the fallback at the INFO level, not as a warning as said in SB #80, as the context comes from the request. It re-queries only if rows were requested and there are hits from `start` on.
- Commit 7 logs the lines that cannot be parsed as a single warning per corpus, with their count and the first error, truncated. Its CHANGELOG entry also says that attribute values may not contain the separator characters or STX and ETX.

## Order and dependencies

- Independent of the plugin work, so it can go into KP’s interim deployment (`kp/deploy`) before the hooks exist.
- PR #79 (`feature/secondary-contexts`) changes `query_corpus`, `concordance.py` after `_parse_tokens`, and `tests/functional/test_concordance.py`. The branch is built on `feature/secondary-contexts` (worktree `backend-wt/kwic-separators`), as SB implied that PR #79 will be merged, after which a rebase onto `dev` should be trivial. It needs the rejection commit of PR #79: rebuild the branch on it after it has been reviewed.
- **To do after the review of this branch (2026-12-18): a fix for aligned lines of unrequested corpora in PR #79, then a rebuild of this branch.** Found in the `/review-changes` review of this branch (finding B1). **Done 2026-12-19.**
  - **Problem** (also on `dev` at 368cef1): for a corpus `a` aligned with `b`, both `corpora=a&attributes=word,b` and, with PR #79, `corpora=a&default_context=1 sentence/1 b` give a 500. `show +b` turns on the aligned corpus `b`, CQP prints a `-->b:` line after each row, and `query_parse_lines` raises an uncaught `KeyError` for `p_attrs["b"]`, as `attrs` has only the corpora of the request. With `corpora=a|b`, both work. PR #79 adds the second way, as `shown_attributes` adds the context limit units to `show`. Reproduced with `testcorpus8` and `testcorpus9` of this branch.
  - **Decision:** Martin Hammarstedt [on PR #79](https://github.com/spraakbanken/korp-backend/pull/79#issuecomment-7846672408) (2026-12-18): option 1 of [the question](https://github.com/spraakbanken/korp-backend/pull/79#issuecomment-7845316897), “Ignore the aligned lines of corpora that are not in the request in `query_parse_lines`”, as a separate commit in PR #79. `default_context=1 sentence/1 b` then gives the same result as `1 sentence`.
  - **In PR #79** (branch `feature/secondary-contexts`, worktree `backend-wt/secondary-contexts`): in `query_parse_lines`, skip an aligned line whose corpus is not in `attrs`, with a CHANGELOG “Fixed” entry and a unit test of `query_parse_lines` with such a line (PR #79 has no aligned test corpora, as their support comes in this branch, commit “tests: Support aligned corpora in test corpus encoding”). Push, and comment on the PR. **Done 2026-12-18** as `7c2b526` “Skip aligned lines of corpora not paired as `BASE|ALIGNED`”, reviewed with `/review-changes` the same day, pushed and [commented on the PR](https://github.com/spraakbanken/korp-backend/pull/79#issuecomment-7853012071). The skip condition is “not paired with the base corpus as `BASE|ALIGNED`”, not “not in the request”: with `corpora=a,b&attributes=word,b`, the lines of `b` in the rows of `a` are skipped too. The CHANGELOG entry covers only `attributes`, as combined context values are new in PR #79, and also lists `/dependency-relations/sentences` and `/dependency-relations/time/sentences`. The comment at the skip gives the reasons (`attrs` has no attributes for the corpus, and it may not be authorized).
  - **Then rebuild this branch** on the new head of PR #79. A conflict in `query_parse_lines` is expected, as this branch rewrites it: carry the skip into the new parser, with its comment, next to `if skip_aligned or line == "(no alignment found)"`. Add functional tests on `testcorpus8` for both requests above (`attributes=word,testcorpus9` and `default_context=1 sentence/1 testcorpus9`) and for `corpora=testcorpus8,testcorpus9&attributes=word,testcorpus9` (no aligned rows in the rows of `testcorpus8`), probably in the commit “tests: Test the content of `/concordance` KWIC rows” or as a new commit. After the rebuild, `_is_context_unit` (commit “Fall back to an available context unit per corpus”) still accepts alignment attributes as the context for CQP, which works.
    - Hardening (security review of the PR #79 fix, 2026-12-18): in at least one of these tests, make the aligned corpus `testcorpus9` protected and check that the response has status 200 and no `testcorpus9` content, as the skip is what keeps the content of an aligned corpus that the request does not pair with the queried corpus (and therefore may not have authorized) out of the response.
    - **Done 2026-12-18–19.** The skip is in the `if aligned:` branch of the new parser, before the `skip_aligned` check (commit “Use CQP separator options to parse KWIC rows”). The commit “tests: Test the content of `/concordance` KWIC rows” has the functional tests: `test_aligned_corpus_not_paired` for both requests, `test_aligned_corpus_queried_not_paired` for `corpora=testcorpus8,testcorpus9`, and `test_aligned_corpus_not_authorized`, with a fake authorizer that denies `testcorpus9`: the unpaired request gives a 200 without `testcorpus9` content, and `testcorpus8|testcorpus9` a 403. They fail without the skip. A targeted review of the rebuild found no bugs; it led to clearer docstrings and a test of an alignment attribute as the context for CQP (`test_alignment_context_unit`). An alignment attribute works only as the context for CQP: as a limit it is ignored, as the rows do not show the boundaries of the alignment beads, so `1 sentence/1 b` and `1 b/1 sentence` give different contexts (documented in `_is_context_unit`). The commit “tests: Support aligned corpora in test corpus encoding” also got a test of its own, which encodes an alignment and checks it with CQP.

## For SB (the PR description)

- It fixes rows with a `>` in a structural attribute value, which can occur in SB’s corpora.
- It lets Sparv keep spaces and slashes in positional attributes, if SB wants that. The Sparv change would be separate and SB’s decision, and it needs this backend fix (and the minimum CWB version) to be deployed first. A CWB older than 3.4.25 would then mis-parse rows again.
- It protects corpora not built with Sparv.
- The separators practically cannot collide with SB’s corpus data, because Sparv removes control characters from the source text by default.

## Effect on Kielipankki Korp

- **`charcoder` is still needed** for the existing KP corpora, which contain the encoded U+007F–U+0083 characters, and its port ([KP-12264](https://jira.eduuni.fi/browse/KP-12264), porting plan step 5) is unaffected.
- **Retiring `charcoder` later:** with this fix in SB, KP could encode new corpora without the special-character encoding and re-encode the old ones, then drop `charcoder`. Needed for that:
  - an option in KP’s corpus encoding tools to leave the characters unencoded;
  - re-encoding the corpora;
  - a check of whether the frontend config or frontend code depends on the encoded characters.
- **`|`** is encoded by `charcoder` for a different reason (it delimits the values of feature-set attributes), so it is not solved by this and needs a separate decision.

## Verification

- `uv run ruff check`, `uv run ruff format --check`, `uv run pyright`, and `uv run pytest --db-user=admin` from the worktree root.
- Manual: the scratch script that reproduced the problem (`/concordance` with `TestClient` on the scratch corpora) gives every row correctly.
- Optional: build CQP 3.4.24 from the CWB SVN to see the error that an older CQP gives.
