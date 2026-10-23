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

## Plugin branches: `Kielipankki-korp-backend-plugins` vs `plugins/*` (added 2026-10-22)

_Added by Claude (Sonnet 5.5) with Claude Code on 2026-10-22, at Jyrki Niemi's request, from `git` in `backend/` and `backend-plugins/` and from reading `ansible/`. Same caveat as above: a snapshot._

`CSCfi/Kielipankki-korp-backend-plugins` (clone `backend-plugins/`) is meant to replace the `plugins/*` branches of `Kielipankki-korp-backend`. Two code generations exist:
- **Old line** (`korppluginlib`, plugins `test1`-`test3`, ...): `plugins/master` in the backend repo, and `master` in the plugins repo.
- **New line** (`korp.pluginlib`, 8.2-compatible; `kwicdownload`, `example*` ...): `plugins/dev` in the backend repo, and `dev` and `future` in the plugins repo.

### Relationships

| Plugins repo | Backend repo | Relationship |
|---|---|---|
| `dev` (`d658572`) | `plugins/dev` (`d658572`) | The same commit; the plugins repo's history was imported from `plugins/dev`. |
| `future` (`d658572`) | `plugins/dev` | The same commit as `dev`: `future` is a second name for it. |
| `master` (`247bb97`, before the merge below) | `plugins/master` (`96fa486`) | Diverged from the merge base `d79c3c5` (2023-11-21): 9 commits on one side, 14 on the other. |

`master` and `plugins/master` differ as follows:
- 5 commits exist on both sides with different hashes (rebased copies, patch-equivalent): "Removed extra comma (see KP-7111)", the two KP-7838 cleanups, `_disconnect()` with `force_reconnect`, and "Try to reconnect if database connection is in a bad state" (`protectedcorporadb`).
- Only in `plugins/master`: 6 KP-8688 commits by Sam Hardwick (2025-01-16 to 2025-01-21) adding syslog logging to `korpplugins/logger` (`LOG_USING_NATIVE_PYTHON`, `LOG_USING_SYSLOG`, a `SysLogHandler` on `/dev/log` with facility `LOG_LOCAL0`). The tag commits cancel each other out.
- Only in the plugins repo's `master`: "Update README.md" (2024-09-10), which drops the outdated text on developing plugins in `plugins/*` branches.
- Their trees differed only by those changes. A dry-run merge was conflict-free.

### Patches in `plugins/*` that `dev` and `future` lack

- **Syslog logging in `logger`** (KP-8688; already in the plugins repo's `master` since the merge below): `dev` and `future` have no syslog code, and no `config.py.template`; the config options are documented in `korpplugins/logger/README.md`. The old code uses `pluginconf.X`, the new `pluginconf["X"]`. The old code also used `logging.handlers` without importing it.
- **`protectedcorporadb` reconnect handling** (KP-7838 and later): the old line retries once with a forced reconnect and then raises `ConnectionError`, which the caller handles with its cache (the backend branch `protectedcorporadb-failure-handling` is probably the caller side; not checked). The new line (`58c2ce4`) has no reconnect, and treats all corpora as protected on a database error. These are two different designs, not a missing patch.
- The per-plugin branches (`plugins/logger`, ...) against the plugins repo's `plugin-*` branches are compared [below](#per-plugin-branches-pluginsx-vs-plugin-x-added-2026-10-23). Not compared: the plugins repo's `master-orig` (9 commits each way relative to `master`).

### What Ansible deploys (`ansible/` on `main`, `518841f`)

The switch is `future_build` (default `False`, set `True` only in `inventories/future/host_vars/korp.yml`). Repos are `CSCfi/...`.

| Component | Production (`future_build: False`; role defaults) | Future |
|---|---|---|
| Backend | `Kielipankki-korp-backend`, `master` | the same repo, `future` |
| Plugins | the same repo, worktree of branch `plugins/master` | `Kielipankki-korp-backend-plugins`, `future` (own clone) |
| Auth server | the same repo, worktree of `authserver/master` | not used |
| Corpus configs | not used | `Kielipankki-korp-corpus-config`, `future` |
| Frontend | `Kielipankki-korp-frontend`, `master`, plus worktrees `config/master`, `plugins/master`, `news/master` | the same repo, `future`, plus `Kielipankki-korp-frontend-config`, `future` |
| Utilities | `Kielipankki-utilities`, default branch | the same |

Production therefore still depends on `plugins/master` (through `korp_backend_plugin_version` defaulting to `plugins/{{ korp_backend_version }}`, used by `korp-backend-setup-legacy.yaml`), and nothing in Ansible uses `plugins/dev`. The future build installs no `logger` plugin config (its backend config lists only `plugins.auth_jwt`), so the syslog option has no effect there yet. The frontend-vue repository is not referenced by Ansible.

### Merge of `plugins/master` into `master`, 2026-10-22 (pushed)

The relationships above describe the state **before** this merge. Afterwards, the plugins repo's `master` is at `e515a2e` (pushed to `origin/master`), made of the merge commit `5040a93` and "korpplugins.logger: Import logging.handlers explicitly"; the old tip was `247bb97`. `plugins/master` itself is unchanged, so its 6 syslog commits are now in `master`'s history, while `master` still has the README commit that `plugins/master` lacks. Compared with `origin/master`, only the two `logger` files differ (`__init__.py`, `config.py.template`). A functional check with a stub `flask` and `config` and a temporary syslog socket gave the expected handlers for all four combinations of the two options. The follow-up steps are in the plan on the current-state page.

### Per-plugin branches: `plugins/X` vs `plugin-X` (added 2026-10-23)

_Added by Claude (Sonnet 5.5) with Claude Code on 2026-10-23, at Jyrki Niemi's request, from `git` (rev-list, cherry, merge-base, tree diffs) in `backend-plugins/`, with the backend's `plugins/*` branches fetched into temporary refs. Snapshot, as above. In this section `dev` is the plugins repo's `dev` (`d658572`)._

Each plugin has a topic branch in the backend repo, `plugins/X`, and one in the plugins repo, `plugin-X`. The plugins repo has no `plugin-master`, `plugin-dev` or `plugin-root`; the backend's `plugins/root` is only the root commit of the `plugins/*` branches.

| Plugin | `plugins/X` (backend) | `plugin-X` (plugins repo) | Relationship | In `dev`? |
|---|---|---|---|---|
| `kwicdownload` | `a17088a` | `a17088a` | Identical. | yes |
| `protectedcorporadb` | `58c2ce4` | `58c2ce4` | Identical. | yes |
| `charcoder` | `eeeea06` | `15bd159` | `plugin-` is 2 commits ahead of `plugins/` (conversion to `korp.pluginlib`; "Do not transcode bytes, int, float"). | yes |
| `contenthider` | `26ccae1` | `b40afca` | 1 ahead (conversion to `korp.pluginlib`). | yes |
| `examples` | `756f55f` | `79e5b65` | 5 ahead (conversion; `test*` renamed to `example*`; `/info1`, `/count1`). | yes |
| `logger` | `af9dc26` | `06fa398` | 3 ahead (conversion; Python 3.7+ adapter fix; `filter_result` dict check). | yes |
| `shibauth` | `cdf02e7` | `9127267` | 1 ahead ("Implement /authenticate, ShibAuth"). | yes |
| `lemgramcompleter` | `d2a73c8` | `e87c15e` | Different hashes (3 rebased commits each side), **identical trees**: both have the `korp.pluginlib` conversion and `db.sql_execute`. | **no** |
| `protectedcorporadb-master` | `702d9cf` | `abde91c` | See below. | no (old-API line) |
| `protectedcorporadb-pr5-mistake` | – | `6d28ad7` | Only in the plugins repo; see below. | no |

- Where `plugin-X` is ahead, `plugins/X` is an ancestor of it: `plugins/X` is the old `korppluginlib` version, `plugin-X` adds the `korp.pluginlib` conversion, and nothing exists only in `plugins/X`.
- Of the 10 `plugin-*` branches, 7 are ancestors of `dev` (every commit merged): `charcoder`, `contenthider`, `examples`, `kwicdownload`, `logger`, `protectedcorporadb`, `shibauth`.
- **`lemgramcompleter` is not in `dev`:** 3 commits ("Removed extra comma (KP-7111)", "Convert to use korp.pluginlib", "Use db.sql_execute") are missing there and none is patch-equivalent. `dev` still has the 2021 old-API plugin (`import korppluginlib`, `KorpEndpointPlugin`, no `db.sql_execute`). The converted version exists only on `plugin-lemgramcompleter` and `plugins/lemgramcompleter`. The plugins repo's `master` has the old-API version, not the converted one.

### The `protectedcorporadb` branches

| Branch | Tip | What it is |
|---|---|---|
| `plugin-protectedcorporadb` (= backend `plugins/protectedcorporadb`) | `58c2ce4`, 2023-11-15 | The `korp.pluginlib` version: "Convert to use korp.pluginlib", then "On db error, all protected". In `dev`. |
| `plugin-protectedcorporadb-master` | `abde91c`, 2023-11-21 | The old-API line, ending at the merge of PR #3 (KP-7838, "fix open API"; commits "copy of code from korp2", "remove debug logging", "remove out of context comment"). Fully contained in the plugins repo's `master`, which is 105 commits ahead and 0 behind. |
| backend `plugins/protectedcorporadb-master` | `702d9cf`, 2024-01-23 | The same line with 4 more commits: two KP-7838 cleanups (Martin Matthiesen, 2023-11-22), `_disconnect()` with `force_reconnect`, "Try to reconnect if database connection is in a bad state" (Sam Hardwick). All 4 are patch-equivalent to commits in the plugins repo's `master` (and `plugins/master`). |
| `plugin-protectedcorporadb-pr5-mistake` | `6d28ad7`, 2024-01-23 | 6 commits on top of `plugin-protectedcorporadb` (Sam Hardwick). See below. No counterpart in the backend repo. |

Relationships:
- `plugin-protectedcorporadb` and `plugin-protectedcorporadb-master` diverged at `430a867` ("korpplugins: Add protectedcorporadb"), 3 commits one way (the pluginlib conversion line) and 4 the other (the KP-7838 line).
- `plugin-protectedcorporadb-pr5-mistake` is `plugin-protectedcorporadb` plus 6 commits: `2e3be2e` (remove an unused parameter), `83ff19d` (retry the connection in a bad state, then raise), `ce4cfcb` (raise connection errors as `ConnectionError`), all 2024-01-22, followed by three reverts of them (`868ba2d`, `3891c3f`, `6d28ad7`, 2024-01-23). The final tree is **identical to `plugin-protectedcorporadb`**. The name and the base suggest PR #5 was made against the new-API line by mistake; the same behaviour was implemented the next day on the old-API line (the four commits above).
- The commits before the reverts (up to `ce4cfcb`, about +39/-24 lines in `protectedcorporadb/__init__.py`) are the only reconnect and `ConnectionError` handling on the `korp.pluginlib` base. `dev` lacks it. It is a possible starting point if that design is ever needed on the Flask-era `future` line (plan step P3); `protectedcorporadb` is otherwise decided to be obsolete (current-state page).

Not analysed: `master`-only features (secondary contexts, protected corpora database, Shibboleth auth and similar).
