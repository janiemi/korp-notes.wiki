# Kielipankki Korp backend: current state

_Created by Claude (Sonnet 5.5) with Claude Code on 2026-10-21, from the git history and code, at Jyrki Niemi's request. Later edits may be by others._

**This page covers the Korp backend only** (the Kielipankki-korp-backend repository and its plugins), not the frontend. It holds the decisions, the plan and the working conventions, and is kept up to date: tick off plan steps with the date when they are done. It contains no branch statistics, because those go stale quickly; derive them with `git` (see [Checking the state](#checking-the-state)). Facts as of 2026-10-21 are in [Kielipankki Korp backend: branch and code analysis, 2026-10-21](Kielipankki-Korp-backend-analysis-2026-10-21).

The work is tracked in Kielipankki's Jira (not visible to SB) under the epics [KP-12233](https://jira.eduuni.fi/browse/KP-12233) (repository cleanup), [KP-12234](https://jira.eduuni.fi/browse/KP-12234) (KP core features), [KP-12235](https://jira.eduuni.fi/browse/KP-12235) (plugin hook facility), [KP-12236](https://jira.eduuni.fi/browse/KP-12236) (plugins repo) and [KP-12237](https://jira.eduuni.fi/browse/KP-12237) (deployment). The inventory, the plan steps and the porting plan link to the individual issues.

Where this page disagrees with the other pages in this wiki, this page wins; those pages are historical (see [Older pages](#older-pages)).

## Goal and strategy

- Use **only the Språkbanken (SB) repositories** for Korp in the long run. Kielipankki (KP) features are implemented through configuration and plugins where possible, and otherwise as pull requests to SB.
- We **no longer merge SB changes into `future`**. SB's code has changed too much for that (SB moved from Flask to FastAPI; `future` is still Flask-based). Instead, KP features (from `future` or from individual feature branches) are **ported on top of current SB `dev`** as separate branches, each one proposed to SB as a PR.
- `future` will be phased out once KP's deployment no longer needs it.
- Backend first; the new frontend needs the new backend.

## Branches and their roles

Remote `origin` is `CSCfi/Kielipankki-korp-backend`, a fork of `spraakbanken/korp-backend` (remote `upstream`).

| Branch | Role |
|---|---|
| `upstream/dev` (local `sb-dev`) | SB's current development branch. Read-only reference and the base for all new work. |
| `dev` (after the planned reset) | Mirror of `upstream/dev`: fast-forward only, no KP commits. |
| `future` | KP upgrade branch (Flask). **Frozen**: no more upstream merges. Still deployed (Ansible pins `future`). A source for porting. |
| `master` | KP **production** line, forked from SB in 2020 and maintained separately; does not share the 8.x code. Never merged into `future`. |
| `dev-v8.2` | Frozen staging branch from 2024 (SB 8.2.0 plus Jyrki's work), the source of the `t-*` PRs. Superseded by `future`. |
| `dev` (old, until reset), `dev-v8.0` | Obsolete. To be archived as tags. |

Other long-lived KP branches: `plugins/*` (being replaced by the `Kielipankki-korp-backend-plugins` repository, see [Plugins](#plugins-from-plugins-branches-to-backend-plugins)), `corpusconfigs/future`, `authserver/master`, `utils/master`, `utils/convert-corpus-configs`.

**`plugins/master` must be preserved for now:** the production Ansible setup deploys it as a worktree of this repository (`plugins/master` is the default of `korp_backend_plugin_version`). The future build already uses the plugins repo's `future` branch instead. `plugins/dev` is not used by Ansible.

## Checking the state

Run in `backend/` (remote `upstream` is SB, `origin` is CSCfi):

- How far `future` is from SB: `git rev-list --left-right --count sb-dev...future`
- KP-only commits in `future`: `git log --no-merges --format='%h %ad %an %s' --date=short sb-dev..future`
- Which commits of a branch have a patch-equivalent elsewhere (`-` = equivalent exists, `+` = not): `git cherry sb-dev <branch>`
- Common ancestor of two branches: `git merge-base <a> <b>`
- Open PRs targeting a branch: `gh pr list --repo CSCfi/Kielipankki-korp-backend --base <branch>`

## Inventory: KP changes not in SB `dev`

Mostly the changes in `future`; a few come from older branches that `future` does not have. Classified as **config**, **plugin** (`backend-plugins`) or **SB PR**, and then ported. The detailed plan, with one `feature/<topic>` branch per feature and the order of work, is in [Kielipankki Korp backend: plan for porting KP features onto SB's FastAPI backend](Kielipankki-Korp-backend-porting-plan) (2026-10-27); "branch N" below refers to it. Update the status as features are ported.

| Feature | Author | Classification | Status |
|---|---|---|---|
| Plugin library (`korp.pluginlib`: endpoint, callback and subclass plugins, config facility, hook points in `main_handler`, `run_cqp`, `db.sql_execute`) | Jyrki Niemi | **reimplemented** for FastAPI as SB PRs (decided 2026-10-26–27): a `Hooks` class (like SB's `Authorizer`) called in `api_handler` and `CWB.run_cqp`, one `Plugin` object per plugin module (`hooks=`, `lifespan=`, `version=`, `description=`), SQL via SQLAlchemy events, lifecycle via the router `lifespan=`. Loader features of `korp.pluginlib` (search path, short names, route renaming and override) are not ported; renaming and overriding come later as a path-rewrite table (`ROUTE_REWRITES`, branch 9) | branches 3, 4 (hooks), 5 (internal calls), 8 (`/info` plugin listing), 9 (deferred); not started; blocks the plugin ports below; Jira epic [KP-12235](https://jira.eduuni.fi/browse/KP-12235) |
| Custom response MIME type and headers (`make_custom_response`) | Jyrki Niemi | **not needed**: `sb-dev`'s `api_handler` passes a returned `fastapi.Response` through | – |
| Report undefined corpora (`/info?strict=true`, `/corpus_info`, `run_cqp` error reporting) | Jyrki Niemi | **SB PR**, high priority (frontend adapted later): `/info?exclude_undefined_corpora=true` and `/corpora/info?report_undefined_corpora=true` (registry check first, CQP check only if getting the information fails; no `CHECK_AVAILABLE_CORPORA_STRICTLY` setting). No error mode in `run_cqp`: `CWB.find_undefined_corpora` parses CQP's error output itself | branch 2; done 2026-11-13 (`feature/report-undefined-corpora`, PR #72, rebase-merged by SB as `7c1a93b`, `ca8ba2e`, `7d5f994`, `aa0a1a3`). SB accepted the parameter names and the known limitations (repeated work while a corpus stays unreadable, no abort signal), and answered the `cache=false` question with the setting `ALLOW_CACHE_BYPASS` (`7a3df86`, default `false`: `cache=false` is ignored unless enabled). Follow-ups welcomed by SB: a fix for the lost errors in `run_cqp` (PR #73, merged 2026-11-17 as `45b5144`) and `fix/protection-info-undefined-corpora` (PR #74, merged 2026-11-18 as `424170a`); see [Upstream issues found](#upstream-issues-found-to-report-to-sb); Jira [KP-12243](https://jira.eduuni.fi/browse/KP-12243) |
| ACA/RES, `License` field, `userClasses`, info-file cache invalidation (KP-10997) | Sam Hardwick | probably **config** (`license_claim` set to `userClasses`; SB has its own implementation) | to verify; see the analysis page; Jira [KP-12251](https://jira.eduuni.fi/browse/KP-12251) |
| JWT auth (expiry, memcached failure, PyJWT dependency: KP-11290, KP-11570, KP-11765) | Sam Hardwick | mostly covered by `sb-dev`; five differences to check | to verify; see the analysis page; Jira [KP-12250](https://jira.eduuni.fi/browse/KP-12250) |
| Tests (`unit/test_cwb`, fixture `korp_config`, `get_info_value`) | Jyrki Niemi | **SB PR** (tests only) | branch 1; done 2026-11-02 (`test/cwb-tests`, merged by SB as `6831bb9`) |
| Tests for SB's `run_cqp` error fixes (`973223b`): the newline ending a CQP error message is stripped, and error output invalid in `CQP_ENCODING` raises `CQPError` (or is ignored for an ignored error) instead of `UnicodeDecodeError`, e.g. for a syntax error at a non-ASCII character (`[word='x'] ä;`). Checked to hold for CWB 3.4.12 and 3.5.1 | Jyrki Niemi | **SB PR** (tests only); new work, not in `future` or the porting plan; a follow-up to branch 1 | done 2026-11-04 (`test/cwb-error-decoding`, PR #70, merged by SB as `2959505`); Jira [KP-12277](https://jira.eduuni.fi/browse/KP-12277) |
| Registry errors in `CWB.run_cqp`: CQP prints `REGISTRY ERROR (...)` on every run if a registry file cannot be parsed, so one broken registry file made every CQP request fail with 400 `cqp_error`. `run_cqp` now drops these lines; selecting the broken corpus still fails as undefined. Adds the fixture `registry_with_broken_file` | Jyrki Niemi | **SB PR** (fix); new work, not in `future` or the porting plan. Branch 2's `CWB.find_undefined_corpora` also drops registry errors | done 2026-11-04 (`fix/cqp-registry-errors`, PR #71, merged by SB as `2b27a4d`); Jira [KP-12278](https://jira.eduuni.fi/browse/KP-12278) |
| Old `/corpus_config` features (attribute-list presets, extra presets, subdirectory templates; from old `dev`) | Jyrki Niemi | **Subdirectories: in `sb-dev`** since `58bc566` (Martin Hammarstedt, 2026-10-29), in a more general form: `corpora/` is searched recursively, filenames must be unique across the tree, and subdirectories do not affect the configuration. **Still missing:** attribute-list presets, extra presets, and templates (`_template.yaml`). A template port must account for the recursive search, which would read `_template.yaml` as a corpus and fail on duplicates, so templates need a different filename or an exclusion. **Deferred** (decided 2026-10-26): to be ported later, as KP's `corpus-config` is flat for now | subdirectories done upstream; the rest not planned in detail; Jira [KP-12249](https://jira.eduuni.fi/browse/KP-12249) |
| Configurable sorting of the `corpus` parameter: config `SORT_CORPORA_DEFAULT` and parameter `sort_corpora=true\|false`, to keep the requested corpus order (commit `28c8cd0`, 2023-01-13, branch `t-config-sort-corpora`; in `dev-v8.2` but not in `future`) | Jyrki Niemi | **SB PR** (decided 2026-10-26); `sb-dev` always sorts and deduplicates the parameter in `korp/api/params.py` | branch 7; not started; Jira [KP-12247](https://jira.eduuni.fi/browse/KP-12247) |
| Secondary contexts: context parameters of the form `primary/secondary`, e.g. "20 words/1 sentence" (`ctxt`/`ctxt2`; commits `c0819f4`, `8806c20`, `27524bc`, 2024-09, from Korp 2.8's `korp.cgi`; in `master` and branch `f-secondary-contexts` only, not in `dev-v8.2`, `future` or `sb-dev`) | Jyrki Niemi | **to be ported** (SB PR); needs a FastAPI implementation of the context handling, not a copy of the Flask code. Used by 18 KP corpora (`3 line/1 sentence`) | branch 6; not started; Jira [KP-12246](https://jira.eduuni.fi/browse/KP-12246) |
| Temporary directory for CQP's `sort` (`TMPDIR`; Korp 2.8 `korp.cgi` `61ed6f8`, 2016) | Jyrki Niemi | **SB PR**: setting `CQP_TMPDIR`, because `.env` settings are not exported to the environment of CQP | branch 10; not started; Jira [KP-12248](https://jira.eduuni.fi/browse/KP-12248) |
| Other Korp 2.8 `korp.cgi` features not in Korp 8 (`names`, `params_z`, corpus info from a database, `RESTRICTED_SENTENCES_CORPORA_FILE`) | Jyrki Niemi | **obsolete** (decided 2026-10-26) | – |
| Boolean parameters (`t-boolean-params`), `DBCOLLATE_LEMGRAM` | Jyrki Niemi | **obsolete**: pydantic parses booleans; `sb-dev`'s SQL has no collation clause | – |

### Plugins from `master` (in `backend-plugins`, Flask-era)

None has been ported to `sb-dev`'s FastAPI plugin API. Decided 2026-10-22:

| Plugin | Decision | Status |
|---|---|---|
| `charcoder`, `contenthider`, `lemgramcompleter`, `logger`, `kwicdownload` (the last only in the `plugins/dev` line, 2024) | **to be ported**, once the plugin system has been reimplemented; `lemgramcompleter` needs only endpoint support, which `sb-dev` already has, so it goes first. The plugins repo is first made an installable distribution (`feature/packaging`) with one extra per plugin for its third-party dependencies; see the porting plan | blocked on the plugin library (except `lemgramcompleter`); Jira [KP-12264](https://jira.eduuni.fi/browse/KP-12264) (`charcoder`), [KP-12265](https://jira.eduuni.fi/browse/KP-12265) (`contenthider`), [KP-12263](https://jira.eduuni.fi/browse/KP-12263) (`lemgramcompleter`), [KP-12266](https://jira.eduuni.fi/browse/KP-12266) (`logger`), [KP-12267](https://jira.eduuni.fi/browse/KP-12267) (`kwicdownload`) |
| `shibauth`, `protectedcorporadb` | **obsolete**, not to be ported | – |
| `plugins/examples` (sample plugins; `example1`–`example3` in the `plugins/dev` line) | will probably be **rewritten** for the new plugin system, not ported | blocked on the plugin library; Jira [KP-12268](https://jira.eduuni.fi/browse/KP-12268) |

The branch `plugins/root` is not a plugin: it is the root commit of the `plugins/*` branches from an earlier approach and needs no porting.

Failing safe on a protected-corpora database error (`get_protected_corpora()` returning all corpora on failure, `9fad1e7`; `protectedcorporadb`: "On db error, all protected") will probably no longer be needed, since `protectedcorporadb` is obsolete; not certain, so check how `sb-dev`'s auth plugins behave when protection information cannot be read. Step P3 below concerns only the old `future` line.

Not yet inventoried: any `master`-only features not covered by the commit analysis (see the analysis page). For the `plugins/*` branches and the `backend-plugins` repository see [Plugins](#plugins-from-plugins-branches-to-backend-plugins); the per-plugin branches were compared on 2026-10-23 (see the analysis page).

## Upstream issues found (to report to SB)

Problems in SB's code found while porting KP features that the porting branches do not fix. Add the issue link when one is reported, and the commit when SB fixes it.

| Issue | Found | Effect | Status |
|---|---|---|---|
| `CWB.run_cqp` keeps only the first CQP error, and drops it if it matches `_IGNORED_ERRORS` (`korp/cwb.py`) | review of `feature/report-undefined-corpora`, 2026-11-10 | In a CQP run with several commands, an ignored error could hide a later "corpus is undefined" error; CQP's `info` would then print the previous corpus's data for the undefined corpus. Potential only: checked 2026-11-17 that SB's code cannot trigger it. Ignored errors come from queries, `show +attr` and CQP's `group` (`cl->range && cl->size > 0` is an assertion in `cqp/groups.c`, not an `info` error, so the earlier example here was wrong), and where Korp selects several corpora in one CQP run (`get_corpus_info`, `protection_cwb`), it runs none of them; concordance and frequencies select their corpus before any query. Broken corpora (missing `.info`, lexicon or `.rng`, empty `word.corpus`) printed no ignored error with CQP 3.5.1. Plugins or future code could trigger it. | reported in PR #72 (2026-11-13); SB welcomes a fix PR, or will look at it later. Preventive fix in `fix/cqp-undefined-corpus-errors` off `sb-dev` (reviewed 2026-11-16, PR #73 opened 2026-11-17): if the first error is ignored, still raises the error for an undefined system corpus (uppercase id). Merged by Martin Hammarstedt 2026-11-17 as `45b5144` (squashed). The `/concordance` case left open by PR #73, an undefined `Last` after a pre-query that failed with an ignored error making the main query run on the whole corpus (CQP 3.5.1: 7 hits instead of 0), was fixed by SB for missing search attributes in `21ebb60` (2026-11-27): `run_cqp(raise_missing_query_attribute=True)` raises `MissingQueryAttributeError`, and the corpus contributes zero hits. Left for a follow-up: other errors after an ignored first error are still dropped; raising all non-ignored later errors would newly fail e.g. sorting by an attribute missing in one corpus (`Can't find zzz attribute for sorting`), so it needs an audit of the error output of each sequence of CQP commands that Korp runs; Jira [KP-12245](https://jira.eduuni.fi/browse/KP-12245), follow-up for the dropped later errors [KP-12366](https://jira.eduuni.fi/browse/KP-12366) |
| Missing protection data counts as unprotected (`korp/auth.py`, `plugins/protection_cwb.py`) | security review of `fix/cqp-undefined-corpus-errors`, 2026-11-16 | Hardening, not a known exploit. `Authorizer._get_protection_info` gives corpora missing from the fetch result `protected=False`, and `protection_cwb.fetch_protection_info` sets `is_protected = False` for a corpus without an `info` block, e.g. if CQP stops early with nothing on stderr (`CWB._run_cqp_process` does not check CQP's exit status). Failing closed for defined corpora would satisfy invariant 2 of the threat model better. Related, from the security review of `fix/protection-info-undefined-corpora` (2026-11-17): `fetch_protection_info` does not check that CQP printed an end-of-line marker for each corpus, and it reads an unreadable `.info` file as unprotected, as CQP reports it like a missing one. A missing `Protected:` key counting as unprotected is by design (protection is opt-in since `4368091`/`9f624d9`, 2026-03), not a problem. | not reported; not changed by `fix/protection-info-undefined-corpora`, which leaves `korp/auth.py` and `fetch_protection_info` as on `sb-dev`; deferred to a separate PR |
| With `plugins.auth` or `plugins.auth_jwt`, a corpus that has a registry file but whose data CQP cannot read makes `/info` fail (`fetch_protection_info` in `plugins/protection_cwb.py`) | review of `feature/report-undefined-corpora`, 2026-11-11 | `get_protected_corpora` runs `X; info;` in CQP for every corpus in `show corpora`, so a corpus whose data cannot be read raises `CQPError` and `/info` returns 400, with or without `exclude_undefined_corpora`. The `get_protected_corpora(auth_ctx)` interface cannot take a filtered corpus list. | reported in PR #72; SB welcomes the follow-up PR. PR #74 opened 2026-11-17, merged by Martin Hammarstedt 2026-11-18 as `424170a`. Fixed in `fix/protection-info-undefined-corpora` off `sb-dev` (reviewed with `/review-changes` 2026-11-17, rebased onto `45b5144`, one commit `3df358f`). The new `protection_cwb.get_protected_corpora`, used by both plugins, catches `CQPError`, finds the undefined corpora with `CWB.find_undefined_corpora` and reads the protection info of the other corpora only. Undefined corpora are listed as protected in `/info` (not stored in the protection cache), so a cached `/info` result cannot show a protected corpus as public after its data is repaired. `check_authorization` still fails with `CQPError` for them, as before, so it fails closed; `korp/auth.py` is unchanged. Threat model invariant 2 updated accordingly. Check whether CSC's authorizer uses `protection_cwb`; Jira [KP-12244](https://jira.eduuni.fi/browse/KP-12244) |
| `21ebb60` renamed the `CWB.run_cqp` parameter `attr_ignore` to `ignore_missing_display_attributes` but updated only `TestRunCqpMocked` (`tests/unit/test_cwb.py`) | by Claude while implementing `feature/sort-corpora`, 2026-12-09 | 5 tests with the real CQP in `TestRunCqp` (from PRs #69 and #73) failed with `TypeError`: `test_run_cqp_attr_ignore` and the 4 cases of `test_run_cqp_undefined_corpus_after_ignored_error`. Tests only, no effect on Korp itself. | Fixed by SB in `a4d5e70` (2026-12-09), which also renamed the test and parametrize names in `TestRunCqp`; our fix (PR #76) was closed unmerged as a duplicate. Left over in SB's tests: `attr_ignore` in `TestRunCqpMocked` (`test_attr_ignore` and its docstring, a parametrize argument) and in the fake `run_cqp` methods of `test_auth_protected_corpora.py` and `test_example_auth_plugin.py` (harmless: the plugins pass only the command); and `21ebb60`'s new `raise_missing_query_attribute`/`MissingQueryAttributeError` have no tests. Possible follow-up `test/` branch. |

## Plan

Steps are in order. Mark each as done with the date.

- [ ] **1. Archive.** Create annotated tags on the remote, then delete the branches. Each tag message says what the branch contained and why it is not mergeable. Jira: [KP-12238](https://jira.eduuni.fi/browse/KP-12238).
  - `old-branch/dev-20221109` on `7618f04` (old `dev`). `dev-v8.0` points to the same commit, so it needs no tag of its own (or `old-branch/dev-v8.0-20221109` as a second name).
  - `old-branch/f-pluginlib-20221006` on `c46d34e` (the old `korppluginlib`).
  - `old-branch/t-pluginlib-20231115` on `d29c09d` (`korp.pluginlib`; already in `future` and `dev-v8.2`; the main source for porting the plugin library).
  - `old-branch/f-corpusconfig-attrlist-presets-20220928` on `d0a414f` and `old-branch/f-corpusconfig-corpus-subdir-templates-20220927` on `a328171`.
  - `old-branch/t-corpusconfig-subdir-templates-tests-20220927` on `01b51df` (not merged into `dev`; has commits not in `future`).
  - `old-branch/dev-v8.2-20240516` on `48cb22b`. Its only 2 patches not in `future` are on their own branches, tagged below.
  - `old-branch/t-boolean-params-20230113` on `2aeedd1` (true JSON booleans for endpoint parameters; obsolete, as `sb-dev`'s FastAPI endpoints use typed parameters and `parse_bool` is gone).
  - `old-branch/t-config-sort-corpora-20230113` on `28c8cd0` (`sort_corpora`; see the inventory, the feature is not in `sb-dev`).
  - `pr-pluginlib` (in another clone) is to be checked separately; tag it the same way if it is worth keeping.
- [ ] **2. Reset `dev`** to `upstream/dev` with `--force-with-lease`, once, after tagging. Before that, check again for open PRs targeting `dev` and for references to `dev` in `ansible/`. Decide GitHub's default branch (`dev` as mirror, or `future` for now). Jira: [KP-12239](https://jira.eduuni.fi/browse/KP-12239).
- [ ] **3. Retire the redundant mirrors** `origin/sb-dev` and `origin/sb-master`, if no longer wanted. Jira: [KP-12240](https://jira.eduuni.fi/browse/KP-12240).
- [ ] **4. Port features** from the inventory as `feature/<topic>`, `fix/<topic>` or `test/<topic>` branches off `dev` (or `sb-dev` until `dev` has been reset), one per feature, each proposed to SB as a PR. Check SB's stance (an issue or discussion) before spending effort on a large PR. Details and order: [porting plan](Kielipankki-Korp-backend-porting-plan). Jira: epics [KP-12234](https://jira.eduuni.fi/browse/KP-12234), [KP-12235](https://jira.eduuni.fi/browse/KP-12235), [KP-12236](https://jira.eduuni.fi/browse/KP-12236).
- [ ] **5. Interim deployment.** Until SB accepts the PRs, KP's deployment may need a throwaway integration branch built from `dev` plus the open PR branches, named `kp/deploy` (decided 2026-10-27; may be renamed if colleagues prefer). New commits are merged into it; it is rebuilt from scratch (force-pushed) only when needed, and is not another long-lived `future`. Jira: [KP-12269](https://jira.eduuni.fi/browse/KP-12269); switching the deployment [KP-12273](https://jira.eduuni.fi/browse/KP-12273).
- [ ] **6. Phase out `future`:** once nothing deploys it, convert it to the tag `old-branch/future-<yyyymmdd>`, with the date of its last commit. Jira: [KP-12274](https://jira.eduuni.fi/browse/KP-12274).

## Plugins: from `plugins/*` branches to `backend-plugins`

Decision: the `plugins/*` branches of `Kielipankki-korp-backend` are phased out in favour of the corresponding branches of `Kielipankki-korp-backend-plugins` (clone `backend-plugins/`): `plugins/master` becomes `master` and `plugins/dev` becomes `dev`, with `future` the same commit as `dev` and the one deployed to the future server. Facts and commit lists are in the [analysis page](Kielipankki-Korp-backend-analysis-2026-10-21#plugin-branches-kielipankki-korp-backend-plugins-vs-plugins-added-2026-10-22).

**Branch policy in the plugins repo (proposed 2026-10-23).** The `plugin-*` branches are to be removed eventually, once the plugins have been ported to the FastAPI plugin system. They are treated as ordinary feature branches, not as a permanent one-branch-per-plugin layout (the earlier idea was that each plugin lives in its own branch, merged to the integration branch `dev` and then `master`):
- `dev` is the integration branch and `master` the production line; plugin code lives in `korpplugins/<plugin>/`, so merging plugins rarely conflicts.
- A feature branch is deleted once it is merged. Its history stays in `dev`, and a merged branch left around only hides which branches still hold unmerged work (that is how `plugin-lemgramcompleter` and `plugin-protectedcorporadb-pr5-mistake` went unnoticed). `git branch -r --merged origin/dev` lists the branches that can be deleted without loss.
- Branches that are not merged and hold something worth keeping get an annotated tag `old-branch/<name>-<yyyymmdd>` (see Branch naming below) before deletion.
- New plugin work (including the FastAPI ports) goes on `feature/<plugin>` branches off `dev`, following the naming scheme below, and not on new `plugin-*` branches.
- **`dev` becomes the FastAPI line; `future` is frozen** (decided 2026-10-26). After P2 (syslog to `future` and `dev`), `future` stays at that commit as the Flask-era line deployed with the backend's `future`, and only `dev` receives the FastAPI ports. The rule that `dev` and `future` are the same commit then no longer holds.

- [x] **P1. Sync `master` with `plugins/master`** (2026-10-22, pushed). `plugins/master` was merged into the plugins repo's `master` (a merge commit, no rebase), and `import logging.handlers` was added to the logger plugin as a separate commit. This brings the KP-8688 syslog option to `master`; `master` now contains everything of `plugins/master`.
- [ ] **P2. Port the syslog option to `future`** (and `dev`; keep them the same commit): `LOG_USING_NATIVE_PYTHON`, `LOG_USING_SYSLOG` and the `SysLogHandler` in `korpplugins/logger`, with `pluginconf["X"]` and the explicit `logging.handlers` import, and the options documented in `korpplugins/logger/README.md`. Test the four option combinations. Jira: [KP-12258](https://jira.eduuni.fi/browse/KP-12258).
- [ ] **P3. Decide about `protectedcorporadb` on `future`:** the old line's reconnect and `ConnectionError`-with-cache design (KP-7838) vs the new line's "all corpora protected on error". Check how the 8.2 backend handles it before porting anything. Given the decision that `protectedcorporadb` is obsolete, this probably only matters if the Flask-era `future` deployment needs it. The only reconnect implementation on the `korp.pluginlib` base is on the branch `plugin-protectedcorporadb-pr5-mistake` (up to `ce4cfcb`; the later commits revert it), so keep that branch (or a tag of it) until P3 is settled. Jira: [KP-12259](https://jira.eduuni.fi/browse/KP-12259).
- [ ] **P4. Enable the logger plugin and syslog in the future build** (Ansible: `PLUGINS` and `PLUGINS_CONFIG` of the future backend config). It currently loads only `plugins.auth_jwt`. Jira: [KP-12270](https://jira.eduuni.fi/browse/KP-12270).
- [ ] **P5. Switch production Ansible** from the `plugins/master` worktree to a plain clone of the plugins repo's `master` (a clone task like the one in `korp-backend-setup-future.yaml`, replacing the plugin worktree in `korp-backend-setup-legacy.yaml`). Only after that can `plugins/master` be retired. Jira: [KP-12271](https://jira.eduuni.fi/browse/KP-12271).
- [ ] **P6. Archive `plugins/*`:** tag `plugins/master` and `plugins/dev` as `old-branch/...-<yyyymmdd>` (the author date of the last commit; the last commit of `plugins/master` is from 2025-01-21), then delete them. The per-plugin `plugins/*` branches were compared with the plugins repo's `plugin-*` branches on 2026-10-23 (analysis page): for `charcoder`, `contenthider`, `examples`, `kwicdownload`, `logger`, `protectedcorporadb` and `shibauth`, `plugin-X` is identical to or contains `plugins/X` and is merged into `dev`, so these `plugins/X` branches can be archived. `plugins/lemgramcompleter` has an identical tree with `plugin-lemgramcompleter`, which is **not** in `dev` (see P7). `plugins/protectedcorporadb-master` is superseded by the plugins repo's `master` (its 4 extra commits have patch-equivalents there). `plugins/root` needs no porting. The `plugin-*` branches of the plugins repo follow the branch policy above: the 7 merged ones (`charcoder`, `contenthider`, `examples`, `kwicdownload`, `logger`, `protectedcorporadb`, `shibauth`) can be deleted at any time without loss; `plugin-lemgramcompleter` stays until P7 is decided; `plugin-protectedcorporadb-master` is merged into `master` and can be deleted; tag `plugin-protectedcorporadb-pr5-mistake` before deleting it (see P3). Jira: [KP-12242](https://jira.eduuni.fi/browse/KP-12242) (`plugins/*`), [KP-12241](https://jira.eduuni.fi/browse/KP-12241) (`plugin-*`).
- [ ] **P7. `lemgramcompleter` on `dev` and `future`:** `dev` and `future` still have the old-API (`korppluginlib`) plugin; the `korp.pluginlib` conversion and the `db.sql_execute` change are only on `plugin-lemgramcompleter` and `plugins/lemgramcompleter` (3 commits not in `dev`). Decide whether to merge `plugin-lemgramcompleter` into `dev` and `future` (keeping them the same commit) or to leave it for the port to the FastAPI plugin system (decision 2026-10-22: `lemgramcompleter` is to be ported once the plugin system has been reimplemented). Either way, keep the branch until then. Jira: [KP-12260](https://jira.eduuni.fi/browse/KP-12260).

## Branch naming

The older prefixes (`t-`, `f-`, `feat-`, `fix-`, `KP-NNNN-`) are not used for new branches. SB's repository uses `feature/…` and `maintenance/…`. Adopted on 2026-10-27; revised on 2026-10-30, when SB asked to reserve `feature/` for actual features and to use `fix/` for fixes and `test/` for branches that contain only test changes (the branch-prefix rule in the top-level `CLAUDE.md` was updated).

- `feature/<topic>`: a new feature, based on `dev`, intended for SB; one branch per feature.
- `fix/<topic>`: a bug fix, otherwise like `feature/<topic>`.
- `test/<topic>`: a branch that contains only changes to tests, otherwise like `feature/<topic>`.

  All three follow the same flow:
  1. Optional internal review: a PR within `CSCfi/Kielipankki-korp-backend` with base `dev` and head `<prefix>/<topic>`.
  2. After review, a PR from the same branch to `spraakbanken/korp-backend`. Review fixes are added as commits to the same branch, so the branch is not rewritten.
  3. When running `gh pr create` in this fork, give `--repo` and `--base` explicitly. Otherwise it defaults to SB's repository.
- `kp/<topic>`: KP-only work not meant for SB, including the interim integration branch `kp/deploy` (plan step 5).
- `old-branch/<name>-<yyyymmdd>`: annotated tags for dead ends, named after the old branch plus the author date of its last commit (for example `old-branch/dev-20221109`), so that reused names such as `dev` stay unambiguous. Tags are never moved or retagged.
- Ticket numbers do not go in branch names. In commit and PR titles they are optional (decided 2026-10-27): SB cannot see KP's Jira, so a title must make sense without the number.

## Conventions that still hold

- Shared branches are not rebased; merge commits are used (decision 2025-10-22). The one exception is the planned reset of `dev`.
- Plugin library: `korp.pluginlib` (was `korppluginlib`).
- Gunicorn on `future` uses sync threads because newer gevent blocked the backend; Ansible must not upgrade the pinned gevent.

## Older pages

Written before the SB code changed in 2024-2026; treat them as history, and note the known wrong or outdated points:

- `Kielipankki-Korp-GitHub-repository-branches`, `Kielipankki-Korp-GitHub-repository-reorganization-and-cleanup`: describe `dev` as the development branch and `future` as a rebased branch; neither is true any more.
- `Kielipankki-Korp-upgrade-2025`, `Kielipankki-Korp-backend-upgrade,-autumn-2025`, `Kielipankki-Korp-frontend-upgrade,-autumn-2025`: plans from before the decision to stop merging SB into `future`.
- `Notes-on-the-Korp-developers’-meeting-in-Zoom-on-2022-10-14`: historical.
