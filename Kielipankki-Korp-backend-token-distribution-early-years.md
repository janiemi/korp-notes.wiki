# Kielipankki Korp backend: dates before the year 100 in `/token-distribution`

_Created by Claude (Opus 5.5) with Claude Code on 2026-12-17, from the code of `sb-dev` (`368cef1`), `future` (`9a0ecec`) and `master` (`52727d3`), with tests that ran the calculation functions directly, at Jyrki Niemi's request. Later edits may be by others._

**This page covers the Korp backend only.** It is the plan for item 4 of [Kielipankki Korp backend: new features](Kielipankki-Korp-backend-new-features), the branch `fix/token-distribution-early-years`. The conventions of the [porting plan](Kielipankki-Korp-backend-porting-plan) for branches, commits, code style and checks apply. Line numbers refer to `sb-dev` at `368cef1` (2026-12-15) and go stale as `sb-dev` moves.

Jira: [KP-12458](https://jira.eduuni.fi/browse/KP-12458) (closed 2026-12-23). SB issue: [#81](https://github.com/spraakbanken/korp-backend/issues/81) (opened 2026-12-18, from this plan; closed 2026-12-21).

Scope (decided 2026-12-17): **SB `dev` only**, as a `fix/` branch for an SB PR. Korp 8.0 (`master`, KP production) and 8.2 (`future`, `dev-v8.2`) have the same bugs but are left as they are.

**Status (2026-12-23): fixed by SB; the branch `fix/token-distribution-early-years` is not needed.** Martin Hammarstedt implemented the proposed fix himself in SB `dev` on 2026-12-21 and closed issue #81. The rest of this page is kept as the record of the investigation and the plan. SB’s commits:

- `296ceb8` “Fix early-year and undated periods in time statistics”: steps 1–3 below in one commit, with the tests in a new file `tests/unit/test_time_periods.py` (not `test_token_distribution.py`). `_adjust_date()` was folded into `shift_period_boundary()`, which now takes the integer, and `normalize_token_intervals()` makes a row undated if either of its dates is missing.
- `e877d8b` “Support unpadded years in CWB dates and corpus metadata”, beyond the plan: `/frequencies/time` pads all-digit CWB date values with 1–3-digit years to eight digits (`_frequency_time_rows()`) and corpus `first_date` and `last_date` to four-digit years (`_parse_corpus_date()`). As all dates now arrive padded, `shorten_date()` was replaced by `int(date[:digit_len])`, unlike step 1, which kept it.

Checked on 2026-12-23 against SB `dev` `a657279`: every case in the table under Problem gives correct dates or is undated (with the scripts used for the table), and the 20 tests of `tests/unit/test_time_periods.py` pass.

## Problem

`/token-distribution` (`korp/api/routers/token_distribution.py`; `/timespan` in Korp 8.0 and 8.2) keeps period boundaries as compact integers at the requested granularity: at month granularity, `0001-03` becomes `103`. This drops the leading zeros of the year. To turn an integer back into a date, `_adjust_date()` (line 248) and `_compact_datetime()` (line 269) add one `"0"` if the length is odd. That only restores three-digit years (the code comment says “Handle years with three digits”). `utils.strptime()` then reads the wrong digits as the year, month and day.

`/frequencies/time` (`korp/api/routers/frequencies.py`) uses the same helpers (`shift_period_boundary()`, `serialize_period_bounds()`, `normalize_token_intervals()`, `build_token_periods()`), so it has the same bugs.

Results of `build_token_distribution()` on `sb-dev` `368cef1`, 2026-12-17:

| Data (one row unless stated) | Granularity | Result |
|---|---|---|
| `0001-01-01` | year | `0001-01-01`–`0001-12-31`: correct, as the integer is just the year |
| `0001-01-01` | month, day | `start: "0101-01-01"` |
| `0001-01-01`–`0001-12-31` | month | `0101-01-01`–`0112-01-31` |
| `0050-03-01`–`0050-03-31` | month | `start: "5003-01-01"` |
| `0050-03-15` | day | `ValueError: month must be in 1..12` (HTTP 500) |
| `0001-01-01 00:00:00` | hour | `ValueError: day is out of range for month` |
| `0999-03-15`, `1999-03-15` | day | correct |
| a year-1 row **and an undated row** (`0000-00-00`) | **year** (the default) | `ValueError: year 0 is out of range` |
| `0000-01-01`–`0000-12-31` | year / month | undated / `0001-01-01`–`0012-01-31` |
| `0000-00-00`–`2000-12-31` (half-dated) | year, `some_overlaps` | `ValueError: year 0 is out of range`; `all_overlaps` gives undated 10 or 0 tokens depending on which end is missing; `strict` drops the row |

Notes:
- **Year 1 with undated data, at year granularity:** probably the bug remembered from Korp 8.0, as it also happens there with the default granularity. In `build_token_periods()` (line 882), the segment between the undated node `("t", 0)` and the first dated node `("f", 1)` gets the end boundary “year 1 minus one year”, which is year 0. For later years the segment exists too, but it adds only 0 tokens to the undated count.
- **Year 0:** SB reads the dates with `CAST(... AS CHAR)`, so year-0 dates reach the calculation. `_digits_only()` (line 229) treats only all-zero dates as undated. In Korp 8.0 and 8.2, the database driver (`MySQLdb`) returns `None` for any year-0 `DATE`, so such rows count as undated.
- **`strftime`:** glibc does not zero-pad `%Y` (`datetime(1, 2, 1).strftime("%Y%m")` gives `"102"`), but `int()` makes the result the same either way.

Korp 8.0 and 8.2 (identical results on all the cases above) return keys instead of ISO dates: for `0001-01-01` at month granularity `{"101": 10, "10102": 0}`, at day granularity for `0050-03-15` a `ValueError`. These keys are ambiguous by design: `"101"` could be year 1, January or year 101.

Two other bugs in Korp 8.0 and 8.2 `/timespan`, unrelated to early years and already fixed in SB `dev` (bound SQL parameters, `+=`):
- **Strategy 1 (the default) with `from` and `to`:** the values go into the SQL without quotes. `datefrom >= 2020-01-01` is computed as `>= 2018` (checked in MariaDB). The validation pattern `\d{8}\d{6}?` requires exactly 14 digits, so `YYYYMMDD` is rejected.
- **Strategy 2:** `fromto = " AND dateto >= ..."` uses `=` instead of `+=`, which drops the `to` condition.

## Fix

Decision (2026-12-17): **any date whose year is 0000 is undated, at every granularity**, as at year granularity now and in Korp 8.0.

All code changes are in `korp/api/routers/token_distribution.py`; `/frequencies/time` needs no changes of its own.

### 0. Branch and worktree

- `git -C backend-wt/sb-dev fetch upstream`, and check that `upstream/dev` has not changed the code above since `368cef1`.
- Create the worktree `backend-wt/token-distribution-early-years` on a new branch `fix/token-distribution-early-years` from `upstream/dev`. Copy `.env` from `backend-wt/sb-dev`, run `uv sync --group dev --all-extras`, and add the git-excluded `pyrightconfig.json`.

### 1. Fixed-width compact boundaries (years 1–99)

- `_adjust_date(date_str, granularity, subtract)`: replace `"0" + date_str if len(date_str) % 2` with `date_str.zfill(g_config.digit_len)`.
- `_compact_datetime(value)`: add a `granularity` parameter and pad with `zfill(_GRANULARITY[granularity].digit_len)`. Pass the granularity from both callers, `_format_period_start()` and `_format_period_end()`.
- Keep `int(d.strftime(g_config.date_fmt))` (see the note on `strftime` above).
- Leave `shorten_date()` in `normalize_token_intervals()` (line 841) unchanged. It parses raw values that still have their month and day, where the odd-length rule correctly handles unpadded three-digit years, for example CWB `text_datefrom` values in `/frequencies/time`.

### 2. Year-0 and half-dated rows are undated

- `_digits_only()`: return `""` also when the year is zero, by replacing `not result.strip("0")` with `not result[:4].strip("0")`, which also covers the all-zero case. Update the docstring.
- `normalize_token_intervals()`: if exactly one of `datefrom` and `dateto` is empty, make both empty, so that the whole row is undated. This keeps the invariant of `TokenPeriodData` that both boundaries are set or neither is. It also removes the half-dated crash in `some_overlaps` and the inconsistent results of the other strategies.

### 3. No segment between undated and dated nodes

- `build_token_periods()`: when `start` is 0 (undated) and `end_marker[1]` is dated, `continue` before calling `_adjust_date(..., subtract=True)`.
- Results for ordinary data stay the same: the segment only ever added 0 tokens to the undated count, and the segment `("f", 0)`–`("t", 0)` still sets `has_undated`. Step 2 guarantees that both undated nodes exist.

### Commits (suggested)

1. ``Fix `/token-distribution` boundaries for years before 1000`` (step 1 and its tests)
2. ``Treat year-0 and half-dated rows as undated in `/token-distribution` `` (step 2 and its tests)
3. ``Fix `/token-distribution` crash for year 1 with undated data`` (step 3 and its tests)

## Tests

A new file `tests/unit/test_token_distribution.py`. It tests pure functions only and needs no database, in the style of `tests/unit/test_params.py` (test classes, `@staticmethod`, docstrings).

- Parametrize `build_token_distribution()` and `serialize_token_distribution()` with one-row inputs and the expected `start` and `end`:
  - years 1, 50, 999 and 1999;
  - every granularity, with rows as the database returns them (`YYYY-MM-DD`, `YYYY-MM-DD hh:mm:ss`);
  - strategies `some_overlaps` and `strict`.
- `shift_period_boundary()` across year ends near year 1: `0001-12` → `0002-01` and back.
- Year-0 rows (`0000-01-01`–`0000-12-31`) are undated at every granularity.
- Half-dated rows (`0000-00-00`–`2000-12-31` and the reverse) are undated with all three strategies.
- A year-1 row and an undated row, at year and month granularity, give one dated and one undated period. The same with year 2000 gives the same result as before the fix (a regression guard for step 3).

## Verification

- In the new worktree: `uv run pytest tests/unit/test_token_distribution.py`, then the whole suite with `uv run pytest --db-user=admin` from the worktree root (including `tests/functional/test_token_distribution.py`).
- Every case in the table under Problem gives correct dates or is undated.
- `ruff check`, `ruff format --check` and `pyright` on the changed files.
- Before pushing, suggest that Jyrki run `/review-changes backend-wt/token-distribution-early-years`.
