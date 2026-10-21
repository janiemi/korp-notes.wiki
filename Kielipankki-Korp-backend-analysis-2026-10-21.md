# Kielipankki Korp backend: branch and code analysis, 2026-10-21

_Created by Claude (Sonnet 5.5) with Claude Code on 2026-10-21, from the git history and code, at Jyrki Niemi's request._

**A dated snapshot of the Korp backend only; it is not updated.** The numbers and findings below were true on 2026-10-21 and go stale as `sb-dev` moves. For decisions, the plan and the working conventions see [Kielipankki Korp backend: current state](Kielipankki-Korp-backend-current-state). To refresh a fact, re-derive it with `git` in `backend/` (examples are given in the current-state page). The frontend is not covered here.

Sources: `git` (log, merge-base, rev-list, cherry) in the clones under `korp-upgrade-claude/`, the SB GitHub repository, and reading the code. Nothing was run or tested.

## Branches

Remote `origin` is `CSCfi/Kielipankki-korp-backend`, a fork of `spraakbanken/korp-backend` (remote `upstream`). GitHub's default branch is `dev`.

| Branch | Tip date | What it is |
|---|---|---|
| `upstream/dev` (local `sb-dev`) | 2026-10-15 | SB's current development branch (8.2 line, FastAPI). |
| `future` | 2026-08-20 | KP upgrade branch: SB `dev` as of 2026-02-06 (still **Flask**, before SB's move to FastAPI), merged with SB `dev` again on 2026-08-06, plus KP changes. 189 commits behind `sb-dev`, 73 commits (56 non-merge) not in it. Still deployed (Ansible pins `future`). |
| `master` | 2025-12-19 | KP **production** line. Forked from SB in 2020 (563 commits since); never merged into `future`. |
| `dev-v8.2` | 2024-05-16 | Frozen staging branch: SB 8.2.0 plus Jyrki's work, the source of the `t-*` PRs. 53 of its commits have patch-equivalents in `future`, 2 do not; 50 have equivalents in `sb-dev`, 44 do not. |
| `dev` (old) | 2022-11-09 | Obsolete. SB 8.0-era code plus 2022 KP work. |
| `dev-v8.0` | – | Obsolete; merged into old `dev`. |

```
2020 SB base ──┬── master (KP production, own line)
               │
2022 ──────────┼── old dev (obsolete)
               │
2024-05 SB 8.2.0 ─┬── dev-v8.2 (frozen staging)
                  ├── sb-dev (SB upstream, current)
                  └── future (sb-dev@2026-02 + KP changes)
```

Merge bases: `dev-v8.2` and `sb-dev`/`future` share SB's 8.2.0 commit `907fc07` (2024-05-16); `future` and `sb-dev` share `228fc91` (2026-02-06); `master` shares only the 2020 commit `aad6381` with all of them.

### Old `dev` (tip `7618f04`)

Of its 30 non-merge commits missing from `master`:
- 15 are SB's (Martin Hammarstedt); they are ancestors of both `sb-dev` and `future`.
- 15 are Jyrki Niemi's KP-only commits, in neither: 8 for `/corpus_config` (attribute-list presets, extra presets, subdirectory templates) and 7 for the early `korppluginlib` and callbacks.

SB's `/corpus_config` has since been rewritten as a FastAPI router (`korp/api/routers/corpus_config.py`) that already handles attribute presets. I only grepped it; the overlap with the 8 commits is unknown.

Branches merged into old `dev`: `dev-v8.0`, `f-corpusconfig-attrlist-presets` (6 commits not in `future`), `f-corpusconfig-corpus-subdir-templates` (2), `f-pluginlib` (116, the old `korppluginlib` generation; `t-pluginlib` is fully in `future`). `t-corpusconfig-subdir-templates-tests` is not merged into `dev` and has 7 commits not in `future` (9 are).

### Checks before resetting `dev`

- No open PRs target `dev`.
- No Ansible inventory or role references `dev` (`korp_backend_version` defaults to `master`; the only inventory, `future`, pins `future`).
- Remote branches not merged into old `dev` include several live or topic branches (`t-boolean-params`, `t-config-sort-corpora`, `t-custom-response`, `t-report-undefined-corpora`, `f-secondary-contexts`, `master-v2.8`, ...); not examined individually. `origin/sb-dev` (2025-12-05) is an ancestor of `upstream/dev`; `origin/sb-master` is at 2024-05-16.

## KP changes in `future` not in `sb-dev`

56 non-merge commits, grouped by feature (counts approximate):

| Feature | Commits | Author |
|---|---|---|
| Plugin library (`korp.pluginlib`, hook points in `main_handler`, `run_cqp`, `db.sql_execute`) | ~40 | Jyrki Niemi |
| Custom response MIME type and headers (`make_custom_response`) | 1 (+3 related) | Jyrki Niemi |
| Report undefined corpora (`/info?strict=true`, `/corpus_info`, `run_cqp` errors) | 3 | Jyrki Niemi |
| ACA and RES in `.info` files, `License` field, `userClasses`, info-file cache invalidation (KP-10997) | ~15 | Sam Hardwick |
| JWT auth (expiry handling, memcached failure, PyJWT dependency: KP-11290, KP-11570, KP-11765) | ~5 | Sam Hardwick |
| Tests (`unit/test_cwb`, fixture `korp_config`, `get_info_value`) | 3 | Jyrki Niemi |

## License and ACA/RES handling

Sam Hardwick's SB PR [#55](https://github.com/spraakbanken/korp-backend/pull/55) ("Kielipankki aca auth contributions") was closed without merging. SB implemented its own version in `sb-dev`:
- `b70517f` (2026-10-05, Martin Hammarstedt): an optional `license_claim` setting in `plugins/auth_jwt.py`. A protected corpus is accessible if its `License` value is in the named top-level JWT claim; explicit corpus scopes always work.
- `8263133` (2026-10-08): user corpus enumeration in authorization plugins.
- `korp/caching.py` already includes `.info` file modification times in the corpus timestamps.

There is no `ACA`/`RES`/`userClass` code in `sb-dev`; the generic license claim is SB's approach.

### `plugins/auth_jwt.py`: `future` vs `sb-dev`

`future` is Flask-based (`korp/views`, `utils.Authorizer`, synchronous); `sb-dev` is FastAPI/async (`auth.Authorizer`, `plugins/protection_cwb.py`). The files are different rewrites, not a patch diff.

- Covered by `sb-dev` through configuration: license grants from the JWT (set `license_claim` to `userClasses`; the `.info` `License` field is read as before) and explicit corpus scopes. `future` dropped its `mode` option in a56ee4b.
- Covered by `sb-dev` code: expiry (PyJWT verifies `exp` when present; the plugin returns "The provided JWT has expired"); memcached failures (the `Memcached` wrapper catches errors and disables caching); malformed tokens (a clear error instead of an unhandled `jwt` exception); `.info` mtimes in the cache timestamps.
- Differences to check:
  1. Tokens **without `exp`** are accepted by `sb-dev`; `future` fails on them. Requiring `exp` needs `options={"require": ["exp"]}`.
  2. `Protected` values: `future` accepts `true` and `yes`, `sb-dev` only `true`.
  3. `pubkey_file`: `future` resolves it relative to `app.instance_path`, `sb-dev` reads the path as given.
  4. Corpus ids in the "unauthorized" lists are lowercase in `sb-dev` (uppercase in `future`).
  5. `sb-dev` needs the `jwt` extra (`pyjwt[crypto]`); `future` pins `PyJWT==2.11.0`.
- Conclusion: for ACA/RES, the `.info` `License` field and the `userClasses` claim, no code needs porting, only configuration and corpus metadata.

Not analysed: `master`-only features (secondary contexts, protected corpora database, Shibboleth auth and similar) and the `plugins/*` branches.
