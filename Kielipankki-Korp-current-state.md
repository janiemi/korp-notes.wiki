# Kielipankki Korp: current state

**Status as of 2026-10-21.** This page is the up-to-date overview. Where it disagrees with the other pages in this wiki, this page wins; those pages are historical (see [Older pages](#older-pages)). Facts below come from `git` in the clones under `korp-upgrade-claude/`, not from memory. Items marked **(planned)** are decisions that have not been carried out yet.

## Goal and strategy

- Use **only the Språkbanken (SB) repositories** for Korp in the long run. Kielipankki (KP) features are implemented through configuration and plugins where possible, and otherwise as pull requests to SB.
- We **no longer merge SB changes into `future`**. SB's code has changed too much for that. Instead, KP features (from `future` or from individual feature branches) are **ported on top of current SB `dev`** as separate branches, each one proposed to SB as a PR.
- `future` will be phased out once KP's deployment no longer needs it.
- Backend first; the new frontend (`frontend-vue`) needs the new backend.

## Backend branches (Kielipankki-korp-backend)

Remote `origin` is `CSCfi/Kielipankki-korp-backend`, a fork of `spraakbanken/korp-backend` (remote `upstream`). GitHub's default branch is currently `dev`.

| Branch | Tip date | What it is |
|---|---|---|
| `upstream/dev` (local `sb-dev`) | 2026-10-15 | SB's current development branch (8.2 line, FastAPI). Read-only reference and base for new work. |
| `future` | 2026-08-20 | KP upgrade branch: SB `dev` as of 2026-02-06 (still **Flask**, before SB's move to FastAPI), merged with SB `dev` again on 2026-08-06, plus KP changes. **Frozen**: no more upstream merges. Still deployed (Ansible pins `future`). 189 commits behind `sb-dev`. |
| `master` | 2025-12-19 | Current KP **production** line. Forked from SB in 2020 and maintained separately; has never been merged into `future` and does not share the 8.x code. |
| `dev-v8.2` | 2024-05-16 | Frozen staging branch: SB 8.2.0 plus Jyrki's work, the source of the `t-*` PRs. Superseded by `future` (53 of its commits have patch-equivalents there, 2 do not). |
| `dev` (old) | 2022-11-09 | **Obsolete.** SB 8.0-era code plus 2022 KP work. See below. |
| `dev-v8.0` | – | Obsolete; merged into old `dev`. |

```
2020 SB base ──┬── master (KP production, own line)
               │
2022 ──────────┼── old dev (obsolete)
               │
2024-05 SB 8.2.0 ─┬── dev-v8.2 (frozen staging)
                  ├── sb-dev (SB upstream, current)
                  └── future (sb-dev@2026-02 + KP changes, frozen)
```

Other long-lived KP branches: `plugins/*` (old plugins, in `backend-plugins` for the 8.2-compatible ones), `corpusconfigs/future`, `authserver/master`, `utils/master`, `utils/convert-corpus-configs`.

### The old `dev` branch

Its tip is `7618f04` (2022-11-09). Of its 30 non-merge commits missing from `master`:
- 15 are SB's (Martin Hammarstedt); they are ancestors of both `sb-dev` and `future`, so they are not lost.
- 15 are Jyrki Niemi's KP-only commits, in neither: 8 for `/corpus_config` (attribute-list presets, extra presets, subdirectory templates) and 7 for the early `korppluginlib` and callbacks.

SB's `/corpus_config` has since been rewritten as a FastAPI router (`korp/api/routers/corpus_config.py`) and already handles attribute presets. Read it before porting the 8 commits; part of that work may no longer be needed.

## Inventory: KP changes in `future` not in SB `dev`

56 non-merge commits (as of 2026-10-21). To be classified as **config**, **plugin** (`backend-plugins`) or **SB PR**; the last column is empty because that decision has not been made.

| Feature | Commits (approx.) | Author | Classification |
|---|---|---|---|
| Plugin library (`korp.pluginlib`: endpoint, callback and subclass plugins, config facility, hook points in `main_handler`, `run_cqp`, `db.sql_execute`) | ~40 | Jyrki Niemi | |
| Custom response MIME type and headers (`make_custom_response`) | 1 (+3 related) | Jyrki Niemi | |
| Report undefined corpora (`/info?strict=true`, `/corpus_info`, `run_cqp` error reporting) | 3 | Jyrki Niemi | |
| ACA and RES in `.info` files, `License` field, `userClasses`, info-file cache invalidation (KP-10997) | ~15 | Sam Hardwick | **Partly superseded**, see below |
| JWT auth (`auth_jwt`, expiry handling, memcached failure, PyJWT dependency: KP-11290, KP-11570, KP-11765) | ~5 | Sam Hardwick | **Partly superseded**, see below |
| Tests (`unit/test_cwb`, `conftest` fixture `korp_config`, `get_info_value`) | 3 | Jyrki Niemi | |

**License and ACA/RES handling.** Sam Hardwick's SB PR [#55](https://github.com/spraakbanken/korp-backend/pull/55) ("Kielipankki aca auth contributions", ACA/RES via the JWT `userClass` field and `.info` files, plus cache invalidation on `.info` changes) was closed without merging. SB then implemented its own version in `sb-dev`:
- `b70517f` (2026-10-05, Martin Hammarstedt): an optional `license_claim` setting in `plugins/auth_jwt.py`. A protected corpus is accessible if the corpus's `License` value (CWB info key, case-insensitive key name) is in the named top-level JWT claim; explicit corpus scopes always work.
- `8263133` (2026-10-08): user corpus enumeration in authorization plugins.
- `korp/caching.py` already includes `.info` file modification times in the corpus timestamps, so info-file cache invalidation looks covered. I did not check whether it matches our behaviour.

I found no `ACA`/`RES` or `userClass` handling in `sb-dev`; the generic license claim is its approach. So the ACA/RES part of KP-10997 probably becomes a **configuration** matter (`license_claim` plus `License` values in the `.info` files), not a code port. **Comparison of `plugins/auth_jwt.py` (2026-10-21).** `future` is still Flask-based (`korp/views`, `utils.Authorizer`, synchronous), while `sb-dev` is FastAPI/async (`auth.Authorizer`, `protection_cwb`). The files are therefore different rewrites, not a patch diff. Functionally:
- Covered by `sb-dev` through configuration: license grants from the JWT (set `license_claim` to `userClasses`; the `.info` `License` field is read as before) and explicit corpus scopes. The `mode` option was already removed in `future` (a56ee4b).
- Covered by `sb-dev` code: expiry (PyJWT verifies `exp` when present and the plugin returns "The provided JWT has expired"); memcached failures (the `Memcached` wrapper catches errors and disables caching); malformed tokens (a clear error instead of an unhandled `jwt` exception); `.info` mtimes in the cache timestamps.
- Differences to check:
  1. Tokens **without `exp`** are accepted by `sb-dev`; `future` fails on them. Requiring `exp` would need `options={"require": ["exp"]}`.
  2. `Protected` values: `future` accepts `true` and `yes`, `sb-dev` only `true`. Check that no `.info` file uses `yes`.
  3. `pubkey_file`: `future` resolves it relative to `app.instance_path`, `sb-dev` reads the path as given (relative to the working directory). Use an absolute path in the KP config.
  4. Corpus ids in the "unauthorized" lists are lowercase in `sb-dev` (uppercase in `future`); check clients such as Mink that read them.
  5. The `jwt` extra of `sb-dev` (`pyjwt[crypto]`) must be installed; `future` pins `PyJWT==2.11.0`.
- ACA/RES, the `.info` `License` field and the `userClasses` claim: no code is left to port, only configuration and corpus metadata.

Not yet inventoried: `master`-only features that still matter (secondary contexts, protected corpora database, Shibboleth auth and similar, the `plugins/*` branches). The old `/corpus_config` features are described in the previous section.

## Plan (planned)

1. **Archive.** Create annotated tags on the remote, and then delete the branches:
   - `old/dev-2022-11` on `7618f04`.
   - `old/f-corpusconfig-attrlist-presets`, `old/f-corpusconfig-corpus-subdir-templates`, `old/f-pluginlib`, `old/dev-v8.0`.
   - `old/t-corpusconfig-subdir-templates-tests`, which is not merged into `dev` and has 7 commits not in `future`.
   - `old/dev-v8.2`, once the 2 patches not in `future` have been checked.
   - Each tag message says what the branch contained and why it is not mergeable.
2. **Reset `dev`** to `upstream/dev` with `--force-with-lease`, once, after tagging. Afterwards `dev` is a mirror of SB's `dev`: fast-forward only, no KP commits. Checks done on 2026-10-21 found no open PRs targeting `dev` and no Ansible references to it.
3. **Retire the redundant mirrors** `origin/sb-dev` (an ancestor of `upstream/dev`) and `origin/sb-master`, if no longer wanted.
4. **Port features** from the inventory as branches off `dev`, one per feature, each proposed to SB as a PR. Check the stance of SB (an issue or discussion) before spending effort on a large PR.
5. **Interim deployment.** Until SB accepts the PRs, KP's deployment may need a throwaway integration branch built from `dev` plus the open PR branches. It is rebuilt as needed and is not another long-lived `future`.
6. **Phase out `future`:** once nothing deploys it, convert it to the tag `old/future-2026`.

## Branch naming (proposed)

The older prefixes (`t-`, `f-`, `feat-`, `fix-`, `KP-NNNN-`) are inconsistent and are not used for new branches. SB's repository has the branches `feature/query-translation` and `maintenance/8.x`, so `feature/` follows SB's convention.

- `feature/<topic>`: based on `dev`, intended for SB; one branch per feature. Fixes use the same prefix. Typical flow:
  1. Optional internal review: a PR within `CSCfi/Kielipankki-korp-backend` with base `dev` and head `feature/<topic>`.
  2. After review, a PR from the same branch to `spraakbanken/korp-backend`. Review fixes are added as commits to the same branch, so the branch is not rewritten.
  3. When running `gh pr create` in this fork, give `--repo` and `--base` explicitly. Otherwise it defaults to SB's repository.
- `kp/<topic>`: KP-only work not meant for SB (including the interim integration branch).
- `old/<name>`: tags for dead ends. Tags are never moved or retagged.
- Ticket numbers go in commit and PR titles, not in branch names.

Adopt this by updating the branch-prefix rule in `CLAUDE.md`.

## Conventions that still hold

- Shared branches are not rebased; merge commits are used (decision 2025-10-22). The one exception is the planned reset of `dev` above.
- Plugin library: `korp.pluginlib` (was `korppluginlib`).
- Gunicorn on `future` uses sync threads because newer gevent blocked the backend; Ansible must not upgrade the pinned gevent.
- No commits or pushes without an explicit request.

## Older pages

Written before the SB code changed in 2024-2026; treat them as history, and note the known wrong or outdated points:

- `Kielipankki-Korp-GitHub-repository-branches`, `Kielipankki-Korp-GitHub-repository-reorganization-and-cleanup`: describe `dev` as the development branch and `future` as a rebased branch; neither is true any more.
- `Kielipankki-Korp-upgrade-2025`, `Kielipankki-Korp-backend-upgrade,-autumn-2025`, `Kielipankki-Korp-frontend-upgrade,-autumn-2025`: plans from before the decision to stop merging SB into `future`.
- `Notes-on-the-Korp-developers’-meeting-in-Zoom-on-2022-10-14`: historical.
