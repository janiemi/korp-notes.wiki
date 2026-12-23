# Kielipankki Korp backend: plan for porting KP features onto SB's FastAPI backend

_Created by Claude (Opus 5.5) with Claude Code on 2026-10-27, from the code of `sb-dev`, `future`, `dev-v8.2`, `master` and the plugin repositories, with the decisions made by Jyrki Niemi on 2026-10-26–27. Later edits may be by others._

**This page covers the Korp backend only.** It complements [Kielipankki Korp backend: current state](Kielipankki-Korp-backend-current-state), which holds the inventory, the overall plan and the conventions; this page is the detailed plan for its step 4 (porting the features). Features that the current Kielipankki Korp does not have are planned in [Kielipankki Korp backend: new features](Kielipankki-Korp-backend-new-features). Line numbers refer to `sb-dev` at `212ba62` (2026-10-15) and go stale as `sb-dev` moves. Mark branches as done (with the date) in the inventory of the current-state page.

The work is tracked in Kielipankki's Jira (not visible to SB) under the epics [KP-12233](https://jira.eduuni.fi/browse/KP-12233) (repository cleanup), [KP-12234](https://jira.eduuni.fi/browse/KP-12234) (KP core features), [KP-12235](https://jira.eduuni.fi/browse/KP-12235) (plugin hook facility), [KP-12236](https://jira.eduuni.fi/browse/KP-12236) (plugins repo) and [KP-12237](https://jira.eduuni.fi/browse/KP-12237) (deployment); the sections below link to their issues.

## Context

KP's backend branches (`future`, `dev-v8.2`, `master`) are Flask-based; SB's `dev` (local `sb-dev`, tip `212ba62`) moved to FastAPI in Feb 2026, so merging is no longer possible (decision in [Kielipankki Korp backend: current state](Kielipankki-Korp-backend-current-state)). KP features are therefore re-implemented on `sb-dev`, one feature branch per feature (group), each proposed to SB as a PR. The largest item is the plugin facility: SB already lets plugins add endpoints (module-level `APIRouter`s), one `AUTHORIZER_CLASS`, query translators (`QUERY_TRANSLATOR_FACTORY`, since `c15a70a`) and app setup code (`setup(app)`, since `c5ee7e2`) (`korp/app.py:501–548` at `4ffc617`), but has no hooks, so KP's behaviour-modifying plugins (charcoder, contenthider, logger) cannot be ported. Tests come before code changes where the code to be modified lacks them.

Decisions (Jyrki Niemi, 2026-10-26–27):
- **Plugin hooks:** an object-oriented `Hooks` class (option A), modelled on `Authorizer`. Rejected: plugin-provided ASGI middleware only (fragile, double JSON parsing, hard with NDJSON streaming, contenthider easy to bypass) and a named-hook registry close to `korp.pluginlib` (untyped, global state, unlikely to be accepted by SB). SB accepted the design on 2026-12-17 (see branch 0).
- **Plugin discovery** (revised 2026-12-10): module-level names, as in SB's loader, which already reads `AUTHORIZER_CLASS`, `QUERY_TRANSLATOR_FACTORY` (`c15a70a`, merged 2026-11-18) and `setup(app)` (`c5ee7e2`, 2026-11-04) from each plugin module.
  - Hooks: `HOOKS_FACTORY`, called like `QUERY_TRANSLATOR_FACTORY` with a copy of the plugin's `PLUGINS_CONFIG` entry and returning a `Hooks` instance; usually the `Hooks` subclass itself.
  - `/info` listing: a module-level `PLUGIN_INFO` dict with `version` and `description` (KP's `korp.pluginlib` plugins already have one).
  - Routes: module-level `APIRouter`s or `Plugin` objects, as now; `korp/plugin.py` does not change.
  - Startup and shutdown: a router `lifespan=` (see Plugin lifecycle), or `setup(app)`.
  - `AUTHORIZER_CLASS` stays as it is (SB's own plugins use it).
  - None of `korp.pluginlib`'s loader features are ported (package search path, short names, route renaming, route override, load verbosity); `PLUGINS` lists full module names.
  - Superseded: the original decision (2026-10-26–27) had one `Plugin` object per module carrying `hooks=`, `lifespan=`, `version=` and `description=`. SB's newer extension points all use module-level names, so SB issue #66 is amended to match (draft of 2026-12-10).
- **Route renaming and overriding** (deferred, branch 9): a deployer-controlled path-rewrite table (`ROUTE_REWRITES`) applied by a small ASGI middleware before routing. It uses only the public ASGI interface, not FastAPI's routing internals, which changed in 0.142 (`include_router` now keeps a reference to the original router through `_IncludedRouter` instead of copying routes).
- **Plugin location:** plugins are installed distributions, possibly from several repos, in the backend's venv. `korpplugins` stays an implicit namespace package (it has no `__init__.py`), so several distributions can each provide `korpplugins.<name>`. No SB change is needed.
- **SQL observation:** SQLAlchemy engine events in the plugin, no core hook.
- **Plugin lifecycle:** the router `lifespan=` that FastAPI already merges into the app lifespan (`fastapi/routing.py:250,3625` in 0.165.0, the version SB pins since `8eff147`); no lifecycle code in SB. A hooks-only plugin can export an `APIRouter` without routes just for its lifespan.
- **Plugin-to-plugin events** (the logger's `log`): standard `logging` plus a filter that reads the hook context.
- **`/info` lists the loaded plugins:** setting `INFO_SHOW_PLUGINS: Literal["none", "names", "info"] = "names"`.
- **Undefined corpora**, high priority (the frontend is adapted later):
  - `/info` gets a parameter of its own, because it turns on the slower, thorough CQP check rather than reporting. The name follows SB's style of naming the effect on the response (`include_combined`, `expand_prequeries`): `exclude_undefined_corpora=true` (renamed from `check_corpora` on 2026-11-05), accepted by SB in PR #72.
  - `/corpora/info` keeps `report_undefined_corpora`. It first checks only the registry files and selects the corpora in CQP only if getting the information then fails, so it needs no setting for the check method (`CHECK_AVAILABLE_CORPORA_STRICTLY` was dropped).
- **Also to be ported:** configurable corpus sorting, and secondary contexts (used by the 9 ScotsCorr corpora, `3 line/1 sentence`).
- **Deferred**, to be ported later and outside this plan: the old `/corpus_config` extensions (attribute-list presets, extra presets, and `_template.yaml` templates for corpus subdirectories; source branches `f-corpusconfig-attrlist-presets`, `f-corpusconfig-corpus-subdir-templates`, `t-corpusconfig-subdir-templates-tests`). Subdirectories themselves are in `sb-dev` since `58bc566` (see the current-state inventory). They are step 10 of the order below ([KP-12249](https://jira.eduuni.fi/browse/KP-12249)).
- **Skipped:**
  - the Korp 2.8 `korp.cgi` leftovers (names, `params_z`, DB corpus info, restricted sentences), except TMPDIR, which is ported (branch 10);
  - custom response MIME types (sb-dev already passes a returned `fastapi.Response` through `api_handler`);
  - boolean params (pydantic handles them);
  - `DBCOLLATE_LEMGRAM` (obsolete).
- **Plugins repo:** after P2 (syslog to `future`), `future` is frozen as the Flask line and `dev` becomes the FastAPI line. Ports go on `feature/<plugin>` branches off `dev`.

## Conventions for all branches

- **Branches and worktrees:**
  - Backend branches are `feature/<topic>` (new features), `fix/<topic>` (bug fixes) or `test/<topic>` (tests only; SB reserves `feature/` for actual features, see current-state page) off `sb-dev` (= `upstream/dev`), or off `dev` once it has been reset to `upstream/dev` (current-state plan step 2).
  - Each gets its own worktree `backend-wt/<topic>` (check `git worktree list` first), with its own `.venv` from `uv sync --group dev`. Add the venv to the workspace `pyrightconfig.json` and run `/reload-plugins`.
- **Commits and PRs:**
  - Merge commits; shared branches (such as `dev` and `future`) are never rebased. SB keeps the individual commits of a PR, so the commit series is what SB reviews and keeps in its history. Up to #45 (2025-11), SB merged PRs with merge commits (e.g. #21, #41–45); since #67 (2026-10-29), SB uses "rebase and merge": the commits are replayed onto `dev` with new SHAs (author and author date kept, Martin Hammarstedt as committer) and no merge commit. So a merged branch is not an ancestor of `sb-dev`; check it with `git cherry sb-dev <branch>` (all `-` = merged), and branch follow-up work off `sb-dev`, not off the merged branch.
  - A branch is a series of atomic commits: each is self-contained and passes the checks, and tests that pin existing behaviour go in their own commit before the change. A tiny branch may be a single commit.
  - Unpushed commits may still be fixed: fixup commits are squashed in with `git rebase --autosquash`. Pushed commits of `feature/`, `fix/` and `test/` branches are normally followed by new commits instead of being rewritten, but Jyrki may explicitly ask for a rewrite, which is then pushed with `--force-with-lease`. Rewriting a branch with an open PR can confuse SB's review, so it is best done before the PR is opened.
  - Before a branch is pushed for a PR, it is reviewed with `/review-changes`, a Claude Code skill in the upgrade workspace (not versioned). It reviews the code, naming, security, documentation and commit messages in steps, each approved by Jyrki, and folds the fixes into the commits as fixups, so the series is final before it is published. Security reviews use the [threat model](Kielipankki-Korp-threat-model). (Added 2026-11-10.)
  - Ticket numbers (KP Jira) in commit and PR titles are optional. SB cannot see KP's Jira, so a title must make sense without the number. The wiki's rule is updated accordingly.
  - When Claude does the work, it first checks the branch's plan against the current code: upstream changes that affect it, open choices (each with a recommendation) and any better approach. For the larger branches this is a short implementation plan; for the others a few lines. Together with it, Claude proposes the commit series, and Jyrki approves both before any editing. Claude then implements and shows one commit at a time. Jyrki's approval of a commit is the explicit request to make it, and he may let Claude make the rest of the series without confirmations. Nothing is pushed without Jyrki's explicit request.
- **Code style, the same as SB's code:**
  - Full type hints. SB enforces annotations of every function and method through ruff's `ANN` rules and runs pyright in `standard` mode on `korp`, `tests` and `plugins` (`pyproject.toml` `[tool.ruff.lint]`, `[tool.pyright]`).
  - Modern syntax: `list[str] | None`, `collections.abc` types, `Literal`, `Annotated` parameter aliases in `korp/api/params.py`.
  - Pydantic request and response models in the routers, with `docs_response(...)` for OpenAPI.
  - Google-style docstrings (ruff `D`/`DOC`), max line 120.
  - A CHANGELOG entry under "Unreleased", and a README section where the change is user-visible.
- **The same checks in the plugins repo:**
  - Ported plugin code is annotated in the same way.
  - The plugins repo gets the same ruff and pyright configuration.
  - For the 3600-line `korpexport` of kwicdownload, per-file `ANN` ignores are acceptable at first, so that the port is not blocked on annotating everything; they are removed later.
- **Checks to run:** `uv run ruff check`, `uv run ruff format --check`, `uv run pyright` and `uv run pytest` in the worktree. Functional tests need MariaDB (`--db-*` options). For each commit, run the tests relevant to it; before the last commit of a branch, run the full suite.
- **SB issue first:** before the plugin facility PRs, open an issue or discussion on `spraakbanken/korp-backend` describing the design (step 0). Claude drafts the text; Jyrki posts it.

## Backend feature branches

Hard dependencies:
- 1 → 2
- 3 → 4 → 5, and 4 → 8
- the plugin ports that use hooks → 4, and kwicdownload → 5
- 6, 7 and 10 are independent of the plugin work
- 9 is independent, but is useful mainly once plugin routes exist

### Suggested order of work

Two principles:
1. Do first what blocks moving KP's deployment off `future` onto `sb-dev`: data access and correctness first, then operations, then conveniences.
2. Open small, independent PRs early, so that they are in SB's review while the large hooks PR is written. Post the SB issue (step 0) at once, because SB's response may change branch 4.

| # | Work | Why here |
|---|---|---|
| 1 | Step 0 (SB issue) and branch 1 `test/cwb-tests` | The issue needs SB's turnaround time. Branch 1 is small, quick to review and needed by 2. |
| 2 | Branch 2 `feature/report-undefined-corpora`, and branch 10 `feature/cqp-tmpdir` alongside it | Branch 2 is high priority, independent of plugins and small to medium. Branch 10 is tiny and independent. |
| 3 | Plugins repo: P2, then `feature/packaging`, `test/fastapi-plugin-tests` and `feature/lemgramcompleter` | lemgramcompleter needs only SB's existing router support, so it tests the packaging, the test setup and the endpoint path before the hooks exist. |
| 4 | Branches 3, 4, 8: `test/plugin-tests`, `feature/plugin-hooks`, `feature/info-plugins` | The largest item, and it blocks the behaviour-modifying plugins. SB accepted the design on 2026-12-17, so the work can start. |
| 5 | `contenthider` and `charcoder` ports, developed against the unmerged branch 4 (via `kp/deploy`) | contenthider protects hidden content and charcoder makes queries with special characters work, so both block deployment. charcoder is the simplest hooks plugin, a first check of the API. |
| 6 | Branch 6 `feature/secondary-contexts` | The 9 ScotsCorr corpora use it. Can run in parallel with 4–5 while reviews are pending. |
| 7 | `logger` port | Production needs logging; test deployments do not. |
| 8 | Branch 7 `feature/sort-corpora` | Independent and moderate in size; no client relies on it yet. |
| 9 | Branch 5 `feature/plugin-internal-calls`, then `kwicdownload` | Large (korpexport), and the frontend currently downloads on the client side. |
| 10 | `/corpus_config` extensions (deferred, [KP-12249](https://jira.eduuni.fi/browse/KP-12249)) | Useful once KP's corpus-config adopts templates or attribute-list presets (subdirectories already work in `sb-dev`). Independent of the rest, so it can move earlier if the corpus-config work needs it. |
| 11 | Branch 9 `feature/route-rewrites` (deferred) | Needed only for compatibility aliases (old KP endpoint names) or for replacing a core endpoint. The design is fixed now, so it can be pulled forward when needed. |
| 12 | `examples` rewrite | Documentation last. |

### 0. SB stance (no branch)

Jira: [KP-12252](https://jira.eduuni.fi/browse/KP-12252).

Draft an issue for SB covering:
- the need: KP plugins that filter requests and results and log requests and CQP;
- the `Plugin`/`Hooks` interface, the call sites and the size of the diff;
- the guarantee that nothing changes without hook plugins;
- the `/info` plugin listing.

Adjust the design if SB objects before branch 4 is written.

Posted as [spraakbanken/korp-backend#66](https://github.com/spraakbanken/korp-backend/issues/66) on 2026-10-28. Amended on 2026-12-10, before any SB comment, for SB's later plugin changes: `HOOKS_FACTORY` and `PLUGIN_INFO` instead of `Plugin` arguments, the CQP hooks in `_run_cqp_process`, why `setup(app)` middleware is not enough, and the interaction with query translation (new questions 4 and 5).

**SB's answers** (Martin Hammarstedt, 2026-12-17):
- Question 1 (acceptance): the proposal looks good, and a PR implementing it is welcome.
- Questions 2 and 3 (PRs): first a tests-only PR for the affected code (branch 3), then a PR implementing the hooks (branch 4). The `/info` listing is welcome, but in a separate PR (branch 8).
- Question 4 (async): synchronous hooks are fine for the first version. The documentation must say which callbacks run on the event loop and which in worker threads; callbacks on the event loop must be quick and must not block. If a plugin later needs to await something during request handling, async support can be added to that hook.
- Question 5 (translated queries): can be left out for now (option (a) in branch 4).

On the public concordance entry point (branch 5), he wrote that it is a good idea, and that putting content hiding there would let the regular endpoint and the KWIC download plugin share the same filtering logic, since a download endpoint that returns a `Response` directly bypasses the result filtering in `api_handler`.

### 1. `test/cwb-tests`: regression tests for `CWB.run_cqp` (small PR)

- Port the 4 non-`errors` tests of `future:tests/unit/test_cwb.py` (`eb2952d`) to sb-dev's `CWB(...)` class (`korp/cwb.py`). Build it from `tests/configutils.get_test_settings()` and the `corpora` fixture, and fix the misplaced `scope="session"`.
- Add `get_info_value(key, lines)` to `tests/testutils.py` (`f523636`).
- Add a `korp_config`-like fixture only if a test needs it; `tests/configutils.get_korp_config()` already exists.
- Add unit tests with a mocked `Popen`:
  - the `set PrettyPrint off;` prefix;
  - list joining;
  - `_IGNORED_ERRORS`;
  - `CQPError`;
  - abort.

### 2. `feature/report-undefined-corpora` (high priority; source: `future` `60887e7`, `521a864`, `4d83a1c`)

Jira: [KP-12243](https://jira.eduuni.fi/browse/KP-12243); follow-ups [KP-12244](https://jira.eduuni.fi/browse/KP-12244) (`fix/protection-info-undefined-corpora`), [KP-12245](https://jira.eduuni.fi/browse/KP-12245) (lost errors in `run_cqp`; `fix/cqp-undefined-corpus-errors`, PR #73) and [KP-12366](https://jira.eduuni.fi/browse/KP-12366) (other errors that `run_cqp` still drops after an ignored first error).

Implemented 2026-11-02; reviewed with `/review-changes` and rebased onto `upstream/dev` `382219f` on 2026-11-12 (commits `10fb39e`, `bfb8bff`, `37afe55`, `4af9de7`). **Merged** by SB on 2026-11-13 as PR #72 (rebase merge: `7c1a93b`, `ca8ba2e`, `7d5f994`, `aa0a1a3`), without changes. This is the final design; it departs from the original plan where noted.

**Tests first** (`10fb39e`): pin the current behaviour of `/info` and `/corpora/info` with undefined corpora, including the 422 for unknown parameters. The fixture `registry_with_corpus_without_data` is a temporary copy of the test registry with a corpus whose `HOME` does not exist (outside the registry directory, as Korp reads every entry in it as a registry file).

**`korp/cwb.py`:**
- No error-reporting mode in `run_cqp` (the plan had `run_cqp(errors=...)`; the review replaced it). A preparatory commit (`bfb8bff`) splits the private `_run_cqp_process`, which returns CQP's decoded output and error output, out of `run_cqp`, and adds `_iter_error_messages`, which splits the error output into messages.
- `CWB.find_undefined_corpora(corpora, select_in_cqp=True) -> list[str]`, synchronous, so that it can be tested without the app.
  - With `select_in_cqp`, it selects all the corpora in one CQP run in child mode and parses ``Corpus ``X'' is undefined`` from the error output, also when CWB prints its own error first (e.g. for an unreadable data file). Registry errors are ignored. An end-of-line marker after the selections detects CQP terminating early, which raises `CQPError`.
  - Otherwise it lists the registry directory once (`os.scandir`).
  - Ids that CQP cannot select (not matching `[a-z_][a-z0-9_-]*`, or the CQP keywords `mu`, `tab` and `null`) are always undefined and never passed to CQP.

**`korp/config.py`:** no new setting; `CHECK_AVAILABLE_CORPORA_STRICTLY` (KP) was dropped in favour of the fallback in `/corpora/info`.

**`korp/api/routers/info.py`:**
- `/info` gets the query model `InfoQuery` with `exclude_undefined_corpora: bool = False`. When true, it runs the CQP check on the `show corpora;` list in a worker thread and leaves out the undefined corpora from `corpora` and `protected_corpora`; protected corpora without a registry file are kept. The whole result is cached under `info_exclude_undefined_corpora`.
- `CorpusInfoRequest` gets `report_undefined_corpora: bool = False`, and `CorpusInfoResponse` gets `undefined_corpora: list[str] | None`. `/corpora/info` first checks only the registry files. If getting the information then fails with any `CQPError` (the message alone is not reliable), it runs the CQP check on all the requested corpora and retries without the undefined ones, or re-raises the error if there are no more.
- The private helper `_split_undefined_corpora(ctx, corpora, select_in_cqp)` runs `find_undefined_corpora` with `anyio.to_thread.run_sync` and memcaches only the result of the CQP check (key `undefined_corpora_<hash>` under the `multi` prefix).
- Cached results are invalidated only when a registry or `.info` file changes: after installing, repairing or removing a corpus's data, touch its registry file and refresh the cache (documented in the README).

**Documentation:** README section "Undefined corpora", CHANGELOG, the OpenAPI descriptions (including `InfoResponse`) and `tests/README.md`.

**Known limitations**, stated in the PR, and SB's answers (2026-11-13):
- While a corpus stays unreadable, every `report_undefined_corpora` request repeats the failing `get_corpus_info` and the CQP check. SB: fine for now, to be revisited if it becomes a problem.
- `find_undefined_corpora` takes no abort signal. SB: fine to leave for later.
- Question for SB: should `/info` ignore `cache=false` with `exclude_undefined_corpora`? SB added the general setting `ALLOW_CACHE_BYPASS` instead (`7a3df86`, default `false`), so `cache=false` takes effect only where a deployer enables it.
- Related upstream issues: see "Upstream issues found" in the current-state page. SB welcomes PRs for both.

### 3. `test/plugin-tests`: regression tests for code the plugin work touches (tests only, mergeable on its own)

Jira: [KP-12253](https://jira.eduuni.fi/browse/KP-12253). SB asked for this as a PR of its own, before the hooks PR (2026-12-17).

**Plugin loading** in `korp/app.py` (L501–548 at `4ffc617`), with fake modules via `monkeypatch.setitem(sys.modules, …)`. SB has no tests for the loader, `setup()` or translator registration (checked 2026-12-10).
- routers are included after the core routes;
- a module's `setup(app)` is called once, with the app, after its routers are included;
- `QUERY_TRANSLATOR_FACTORY` is called with a copy of the plugin's `PLUGINS_CONFIG` entry; `register_provider` rejects invalid providers (`TypeError`) and invalid or duplicate languages (`ValueError`); `/query/translate` exists only when a translator is registered;
- `AUTHORIZER_CLASS` is validated (`TypeError`), and two authorizers give a `RuntimeError`;
- an `ImportError` propagates;
- `Plugin.config()` reads `PLUGINS_CONFIG[import_name]`.

**`api_handler` contract matrix**, in the style of `tests/unit/test_handler_errors.py:_make_test_app`:
- route kinds: dict, async generator, sync generator, returned iterator and `Response`, each with `stream` false and true;
- the merged JSON;
- the NDJSON event order: `progress`, `result`, then `complete` with `ok` and `elapsed`;
- errors before and during streaming;
- a client disconnect while streaming (the `watch_disconnect` task of `4ffc617`) aborts the producer and ends the stream. The task runs only with ASGI `spec_version` 2.4+, and Starlette's `TestClient` sends no `asgi` scope key, so the test calls the app directly with its own scope and `receive`;
- a passed-through `Response` keeps its media type and headers;
- GET query model vs POST body;
- a non-JSON POST gives 422.

**Router `lifespan=`:** its merge order relative to the app lifespan (startup after `app.state.cwb` exists, shutdown before `db.close`).

**Contextvar propagation** through `anyio.to_thread.run_sync`, `asyncio.to_thread` and the streaming producer task.

**`/info` response contract**, to pin it before branch 8.

### 4. `feature/plugin-hooks`: the hook facility (main PR)

Jira: [KP-12254](https://jira.eduuni.fi/browse/KP-12254).

**New `korp/hooks.py`** (~250 lines with docstrings). It contains `class Hooks`, whose methods are no-ops by default and must all be synchronous and thread-safe:
- `applies_to(hctx) -> bool`, evaluated once per request;
- `on_request(hctx)`;
- `filter_request(hctx, model) -> model | None`;
- `filter_result(hctx, fragment) -> dict | None`, called per fragment, streaming or not;
- `on_error(hctx, exc, problem)`;
- `on_response(hctx, *, status_code, content_length, ok)`;
- `filter_cqp_input(hctx, command: bytes) -> bytes | None`;
- `filter_cqp_output(hctx, command, (stdout, stderr), elapsed) -> pair | None`.

A `None` return leaves the value unchanged.

**Where the callbacks run**, to be documented in the `Hooks` docstrings and the README, as SB asked (2026-12-17). Callbacks on the event loop must be quick and must not block (no file, network or subprocess I/O). Checked on `sb-dev` `368cef1`:
- The request-level callbacks (`applies_to`, `on_request`, `filter_request`, `on_error`, `on_response`) run on the event loop.
- `filter_result` runs where the fragments are consumed: on the event loop for `dict` results and async generators (all core routes are async), and in a worker thread for sync generators (possible in plugin routes).
- The CQP hooks usually run in worker threads (`anyio.to_thread.run_sync` in `/concordance`, `/frequencies` and others, possibly several in parallel). However, `/info` (`show corpora;`) and `info.get_corpus_info` (used by `/corpora/info`, `/frequencies` and the dependency-relation routes) call `run_cqp` directly in async code, so there the CQP hooks run on the event loop. The documentation should therefore say that the CQP hooks may run in either. Moving those two `run_cqp` calls to a worker thread would be a separate upstream fix (see “Upstream issues found” in the current-state page).

Supporting parts of `korp/hooks.py`:
- `@dataclass HookContext` with `request`, `ctx`, `route` (the route template), `method`, `started`, `request_model` and the active `hooks` tuple. `state(owner) -> SimpleNamespace` holds per-request plugin state and replaces the `id(request)`-keyed dicts; `elapsed()` gives the elapsed time.
- A contextvar with `current() -> HookContext | None`, which also reaches CQP worker threads.
- Dispatch helpers `begin()`, `activate()`, `wrap_fragments()` and `finish()`. The dispatcher calls only the methods a class overrides.

**Error policy:**
- Exceptions in event hooks are logged and swallowed.
- Exceptions in filters propagate, as a 500 problem response or an NDJSON error event, so a failing contenthider fails closed.
- Filters may raise `APIValidationError` to give a 422.
- Filtered fragments still go through `_validate_result_fragment`.

**`korp/plugin.py`:** no change (decision of 2026-12-10, see Plugin discovery).

**`korp/app.py`** (+~15 lines), in the plugin loop (L501–548 at `4ffc617`), next to `QUERY_TRANSLATOR_FACTORY`:
- Call a module's `HOOKS_FACTORY` with a deep copy of its `PLUGINS_CONFIG` entry, as `query_translation.register_provider` does, and reject a non-callable factory or a result that is not a `Hooks` instance (`TypeError`).
- Collect the instances, in `PLUGINS` order, as the tuple `app.state.hooks`, at app creation (like the translators, not in the lifespan like the authorizer), so apps do not share hooks.
- Collect the module names and their `PLUGIN_INFO` (if any) for branch 8, e.g. as `app.state.plugin_info`.

**`korp/handler.py`** (+~40 lines). Every call is a no-op when `app.state.hooks` is empty or missing. Line numbers at `4ffc617` (unchanged from `212ba62` up to L846).

| Where | Call | What it does |
|---|---|---|
| After the rate-limit check (~L698) | `begin()` | Sets the contextvar, calls `on_request`, and runs `filter_request` on the `RequestModel` kwarg via `model_copy(update=…)`. For GET requests, filters must not change the common controls. |
| L778 | `fragments = hooks.wrap_fragments(hctx, result)` | Filters each fragment. |
| The three error sites (L740, L819, L941) | `on_error` | |
| The four exits (L758, L776, L846, and the `finally` of `body_iter_stream`, L966) | `finish()` | Counts the streamed bytes. The `finally` also covers the client-disconnect exit (`item is disconnected`, L934, since `4ffc617`), for which `on_response` gets `ok=False`. |
| Start of `body_iter_stream` | `activate(hctx)` | Sets the contextvar in the streaming task. |

**`korp/cwb.py` `_run_cqp_process`** (+~8 lines). Since `ca8ba2e` (PR #72), `Popen` and `communicate` are in `CWB._run_cqp_process`, which both `run_cqp` and `find_undefined_corpora` call, so the hooks also see the CQP checks of `/info?exclude_undefined_corpora=true` and `/corpora/info`.
- `filter_cqp_input` runs on `command_bytes` (with the `set PrettyPrint off;` prefix) before `Popen`.
- `filter_cqp_output` runs on the raw bytes after `communicate`, before decoding, with the elapsed time. It is not called when the process was aborted.
- Without a hook context, no hooks run.
- `run_cwb_scan` stays unhooked.

**Query translation** (question 5 of SB issue #66; decided 2026-12-17: option (a)). Since `c15a70a`, `query` with `query_language` is translated into CQP inside the routes (`query_translation.resolve_search_request`, in `/concordance`, `/concordance/sample`, `/frequencies` and `/frequencies/time`), after `begin()` has run `filter_request`. A request filter thus sees the untranslated query and `cqp_query=None`.
- Options: (a) accept that request filters do not see translated CQP; (b) a hook on the final CQP of each query stage, in `resolve_search_request` or `cqp.make_cqp`.
- `filter_cqp_input` is no substitute for charcoder, because the command has other quoted strings (`set PrintStructures '...'`).
- Decision: (a), as recommended and agreed by SB (2026-12-17), since KP uses no translators; add (b) later if KP adopts a translator or someone else needs it.
- Async hooks (question 4): the hooks stay synchronous, as SB agreed (2026-12-17); async support can be added later to a hook that needs it.

**Sample and docs:**
- `plugins/example_hooks.py` as a sample (`HOOKS_FACTORY` and `PLUGIN_INFO`), with a unit test like `tests/unit/test_example_auth_plugin.py`.
- The README plugin section (`HOOKS_FACTORY`, `PLUGIN_INFO`, and a router `lifespan=` for startup and shutdown code) and CHANGELOG.

**Tests (`tests/unit/test_hooks.py`):**
- Discovery and order; the factory gets the plugin's config; an invalid factory or result gives a `TypeError`; apps do not share hooks.
- Responses are identical without hook plugins.
- `on_request` and `on_response` run exactly once on every path of the branch-3 matrix.
- When `applies_to` is false, nothing runs, CQP hooks included.
- `filter_request` works for GET and POST.
- `filter_result` runs per fragment on all paths, and chains.
- An `elapsed` key is still rejected.
- The exception policy (via caplog).
- `current()` is set inside the route, in worker threads and in the stream producer, and is `None` outside requests.
- CQP filters with a fake `Popen`, including parallel per-corpus threads and `find_undefined_corpora`.

### 5. `feature/plugin-internal-calls`: let plugin endpoints reuse core results

Jira: [KP-12255](https://jira.eduuni.fi/browse/KP-12255).

- Add a public entry point for the concordance: rename `concordance._concordance` or add a public alias. Do the same for other `_x` functions only when a plugin needs them. `info.get_corpus_info` is already usable as it is.
- Factor `handler.collect_result(fragments) -> dict` out of `api_handler`'s non-streaming branch, and let `api_handler` reuse it (net-neutral in size).
- Add `hooks.call_internal(ctx, route, func, request, abort_signal)`. It creates a child `HookContext` for the target route, without `on_request` or `on_response`.
  - `applies_to`, `filter_request`, `filter_result` and the CQP hooks apply to the internal call.
  - So contenthider also masks downloads, unlike KP's old `internal=True` bypass.
- Tests: merging, skipped progress events, and the target route's filters being applied.
- Needed by kwicdownload only. SB asked for separate PRs (2026-12-17), so it stays a PR of its own after branch 4.

**SB's remark (2026-12-17):** Martin Hammarstedt welcomed the public entry point and suggested putting content hiding there, so that the regular endpoint and the KWIC download plugin share the same filtering logic; a download endpoint returning a `Response` bypasses `api_handler`'s result filtering. To settle when this branch is planned:
- whether the entry point itself applies the hooks (`filter_request`, `filter_result`), instead of a separate `call_internal` wrapper as above;
- if it does, how `/concordance` avoids filtering its fragments twice, once in the entry point and once in `api_handler`'s `wrap_fragments`.

### 6. `feature/secondary-contexts` (source: `master` `c0819f4`, `8806c20`, `27524bc`)

Jira: [KP-12246](https://jira.eduuni.fi/browse/KP-12246).

**Design (decided with Jyrki Niemi, 2026-12-15; refined in the review, 2026-12-16):**
- Separator `/`, as in Korp 2.8 and KP `master`: `,` `:` `|` are already delimiters in context values, `+` decodes to a space, `&` `#` `=` need encoding, and a keyword or separate parameters would need frontend changes.
- Any number of context parts `<count> <unit>`, e.g. `30 words/2 sentence/1 paragraph`; the result is the context within all of them. Of parts with the same unit, only the smallest is kept.
- The backend gives CQP the part measured in words, or the first part if there is none; the other parts trim the rows after CQP. Without a part in words, the smallest part should come first, and it must be a structure of the corpus, as otherwise CQP gives its default of 25 characters.
- Structural limits follow CQP’s rules: the left side is counted from the first match token and the right side from the last one, and a token outside all regions of the structure gives 20 words on that side (`cqp/concordance.c`). So the result does not depend on which part CQP gets.
- A count of 0 in any part gives `0 words`, i.e. no context. Character units (`char`, `chars`, `character`, `characters`) are rejected in all context parameters, alone or combined, with a 422 “Character-based contexts are not supported” (agreed with Martin Hammarstedt in SB #80, 2026-12-17). The units are used as given, so a structure name may contain an underscore (changed 2026-12-17 after Martin Hammarstedt’s remark in PR #79; it was mapped from `x_y` to `x`), and a structural attribute with values, such as `sentence_id`, works as a limit, as it has the regions of its structure. A limit whose unit is not a structure of the corpus has no effect, without an error. Aligned rows are not trimmed.
- The limit units are added to the CQP `show` list. `_parse_tokens` returns the boundaries of the limit structures separately from the tokens, under their exact names (`_LimitBoundaries`), as the tokens’ `structs` give the end of `x_y` as `x`; the limit structures appear in the tokens only if requested, and positional attributes used as units are removed from the tokens unless requested.

Implemented 2026-12-15 on `sb-dev` `4ffc617` (worktree `backend-wt/secondary-contexts`), reviewed with `/review-changes` on 2026-12-15–16 and rebased onto `upstream/dev` `368cef1` on 2026-12-16; SB PR [#79](https://github.com/spraakbanken/korp-backend/pull/79) opened 2026-12-16. On 2026-12-17, exact structure names (`39b9697`) were added after Martin Hammarstedt’s remark in the PR, reviewed with `/review-changes` and folded into the feature commit, which became `101d71e`. On 2026-12-18, the rejection of character-based contexts was added as a separate commit, as agreed in SB #80, and reviewed with `/review-changes`. **Merged** by SB on 2026-12-21 (rebase merge: `70db919`, `30bfcf1`, `c94dd61`, `3727082`), without changes. Martin Hammarstedt then revised the context documentation in the README, the CHANGELOG and the OpenAPI descriptions (`f8e1e3e`, which calls the parts “limits”) and made a null `default_context` a 422 (`fe54928`). The commits as reviewed:

- **Commit 1, tests** (`ed5870a`): test corpus `testcorpus7` (two paragraphs, five sentences, `line` structures crossing sentences); pins `default_context`, `context`, `left_context` and `right_context` of `/concordance` and `default_context` of `/concordance/sample`.
- **Commit 2, feature** (`101d71e`, was `76676b1`):
  - in `korp/api/routers/concordance.py`: `ContextLimit`, `split_context`, `_apply_context_limits` and its helpers, `ConcordanceParameters.context_limits`, `context_limit_units` and `shown_attributes`, and in `_parse_tokens` the parameter `limit_s_attrs` and the returned limit boundaries (`_LimitBoundaries`);
  - the value pattern in `korp/api/params.py`; README, CHANGELOG and OpenAPI descriptions;
  - unit tests in `tests/unit/test_concordance_context.py` and functional tests on `testcorpus7`;
  - no change in `dependency_relations.py`, which uses `concordance.parse_parameters`. The old code’s bug (in Korp 8, `structs["open"]` is a list of `{tag: {...}}` dicts, so a struct-based right context never matched) does not carry over.
- **Commit 3, character-based contexts** (`c24c991`, was `a040a00`): `split_context` rejects character units in single and combined values, replacing the 422 for combined values only; CHANGELOG (“Removed”), the OpenAPI description of `default_context` and the tests updated.
- **Commit 4, aligned lines of unpaired corpora** (`7c2b526`, 2026-12-18, option 1 chosen by Martin Hammarstedt on the PR; reviewed with `/review-changes` the same day): `query_parse_lines` skips the `-->b:` lines of an aligned corpus `b` not paired with the base corpus as `BASE|ALIGNED`, which CQP prints when `b` is in `attributes` (a 500 also on `dev`) or the unit of a context part (a 500 since commit 2); CHANGELOG (“Fixed”, the `attributes` case only), docstrings and a unit test. Details in [KWIC separators](Kielipankki-Korp-backend-KWIC-separators).
- **For the PR:** why `/`; missing structures are ignored as limits (a 422 offered as an alternative); CQP’s 20-word fallback rather than stopping at the nearest boundary of the structure; no limit on the number of parts.
- **Known limitations (in the PR):** “outside a structure” is decided from the boundaries in the row, and a row without any counts as inside; a single `0 <structure>` keeps CQP’s behaviour (no context, except 20 words on the left in the last region of the corpus and on the right in the first one); a structure with values but no attribute names, when requested in `attributes` (see “Upstream issues found” in the current-state page; as a limit it works since 2026-12-17); a structural attribute with values as a limit, such as `1 sentence_id`, makes CQP show its values, so a `>` in a value can corrupt the word of a token or drop the row, as when the attribute is requested (fixed by `fix/kwic-separators`, PR #82, merged 2026-12-21); a requested structure whose name contains an underscore gets a structure name cut at the first underscore (see “Upstream issues found”); a character-based `context` value that `left_context` or `right_context` override for the same corpus is ignored and so not rejected (it never reaches CQP).
- **Rejected in the review:** a cap on the number of parts; a default `MAX_KWIC_ROWS`. On 2026-12-17: showing and parsing the structure `x` for a unit `x_y` with values, to avoid showing its values; `query_corpus` builds the `show` command before `show cd` tells which attributes have values (`-V`), and `fix/kwic-separators` makes it unnecessary.
- **Tested by hand** on `scots_royal`: `2 line/1 sentence` stops at the letter boundaries, whereas `2 line` crosses into the neighbouring letters. Not yet compared with KP’s production Korp (see the testing section).

### 7. `feature/sort-corpora` (source: `dev-v8.2` `28c8cd0`)

Jira: [KP-12247](https://jira.eduuni.fi/browse/KP-12247).

**Decision (Jyrki Niemi, 2026-12-10): `/concordance` only.** `sort_corpora` and the setting `CONCORDANCE_SORT_CORPORA_DEFAULT` apply only to `/concordance` (GET and POST), the only route whose *content* depends on the order of `corpora`: `offset` and `limit` select hits from the corpora concatenated in that order. On the other routes the order changes at most the key order of per-corpus objects or the order of progress events (`/concordance/sample` shuffles the corpora; frequency rows are sorted by count and value). Other routes keep sorting `corpora`, and `sort_corpora` gives 422 there. Keeping `corpora` sorted on `/dependency-relations` also keeps its `max_results` cutoff deterministic in the split-table path, which has no tie-break. The setting name follows SB's area-prefix pattern (`CACHE_*`, `RATE_LIMIT_*`) and `RATE_LIMIT_DEFAULT`.

The first implementation (2026-12-09: all routes with `corpora`, through a base class `CorporaRequestModel`, and reordering the per-corpus objects of `/frequencies`, `/frequencies/time`, `/corpora/info` and `/token-distribution`) is archived as the local tag `old-branch/feature/sort-corpora-20261210`; its review led to this revision. Plan: `~/.claude/plans/plan-feature-sort-corpora-concordance-only.md`.

Implemented 2026-12-10 on `sb-dev` `4ffc617` and reviewed with `/review-changes` on 2026-12-10 (worktree `backend-wt/sort-corpora`, three commits); SB PR [#77](https://github.com/spraakbanken/korp-backend/pull/77) opened 2026-12-11. **Merged** by SB on 2026-12-15 (rebase merge: `53d1e9c`, `abf2278`, `adeeabf`), without changes. The commits as reviewed:

- **Commit 1, tests** (`f85529b`): pin the sorted order of `/concordance` (`corpus_order`, KWIC rows, a page across a corpus boundary, `hits_by_corpus` with serial queries, deduplication).
- **Commit 2, `hits_by_corpus`** (`367d60b`): rebuilt in `perform_query` in the order of `corpora`; before, it followed the completion order of the parallel queries or the order in `pagination_state`. Also orders the corpora inside the returned `pagination_state`; documented in the field description and the CHANGELOG (“Changed”). Test: a page read from a reversed `pagination_state`.
- **Commit 3, parameter and setting** (`566c803`):
  - `Settings.CONCORDANCE_SORT_CORPORA_DEFAULT: bool = True`, also in `.env.template`; README paragraph and CHANGELOG entry;
  - in `korp/api/routers/concordance.py`: `UnsortedCorporaParam` (deduplicates in request order) and `SortCorporaParam` (`bool | SkipJsonSchema[None]`, default `None` = the setting); `ConcordanceRequest` redeclares `corpora` with the former and sorts it in a model validator. `params.py`, `SearchQueryRequest` and the other routers are unchanged;
  - the concordance checksum and cache keys stay order-independent (`sorted(corpora)`).
- **For the PR:** why only `/concordance`; the first three-state request boolean in SB (alternative: `default_factory` reading the setting, which leaves OpenAPI without a default); an invalid value gives two error entries (`bool_parsing` and `none_required`; still so with FastAPI 0.165.0); `hits_by_corpus` now always follows `corpus_order`; `Authorizer.check_authorization` gets the corpora in request order with `sort_corpora=false` (same set).
- **Deferred:** cache-independent key order of per-corpus objects in `/frequencies`, `/frequencies/time`, `/corpora/info` and `/token-distribution` (a possible `fix/` PR); `sort_corpora` for `/dependency-relations/sentences` and `/time/sentences`, if KP's frontend needs it; the docstring of `Authorizer.check_authorization` (corpora deduplicated and normalized, in unspecified order).
- **SB's response to PR #77:** merged as is, so the setting `CONCORDANCE_SORT_CORPORA_DEFAULT` stays and OpenAPI shows no default for `sort_corpora`. Martin Hammarstedt suggested that the frontend could sort `corpora` by display name by default, as the order of corpus ids is not very transparent, though the order would then depend on the interface language; to consider in frontend-vue.
- **KP deployment (later):** `CONCORDANCE_SORT_CORPORA_DEFAULT=false` in KP's `.env` (Ansible); frontend-vue should send `corpora` in the chooser's order.

### 8. `feature/info-plugins`: list loaded plugins in `/info` (after 4; small)

Jira: [KP-12256](https://jira.eduuni.fi/browse/KP-12256). SB welcomed the listing as a PR separate from the hooks (2026-12-17).

- `Settings.INFO_SHOW_PLUGINS: Literal["none", "names", "info"] = "names"`. With `names`, the items are the module names in `PLUGINS`. With `info`, each item is `{name, version, description}`: the module name, and `version` and `description` from the module's `PLUGIN_INFO` dict (`None` if missing). KP's old `korp.pluginlib` plugins have `PLUGIN_INFO` with `name`, `version` and `date`; the ports keep `version` and add `description`.
- `InfoResponse` (`korp/api/routers/info.py:38`, `extra="forbid"`) gets `plugins: list[str] | list[PluginInfo] | None`, documented in OpenAPI.
- The list comes from what branch 4 collects in the plugin loop (e.g. `app.state.plugin_info`). If branch 8 is merged before branch 4, it adds that collection itself.
- Tests for the three values, and a response-contract test.
- SB may want the default to be `none`; accept that in review if they do, and set `names` in KP's configuration.

### 9. `feature/route-rewrites`: renaming and overriding routes (deferred)

Jira: [KP-12257](https://jira.eduuni.fi/browse/KP-12257).

**Setting:** `ROUTE_REWRITES: dict[str, str] = {}`, for example `{"/lemgram_complete": "/lemgram-complete", "/concordance": "/kp/concordance"}`.

**Middleware:** a ~25-line pure ASGI middleware, added in `korp/app.py` only when the setting is non-empty. It rewrites `scope["path"]` (and `raw_path`) for exact matches before routing, taking `ROOT_PATH` into account. Korp routes have no path parameters, so exact matches are enough.

**Alternative** (since SB's `c5ee7e2`, 2026-11-04): a plugin can add the middleware itself in its `setup(app)`, as `plugins/matomo.py` does, so the rewriting would need no SB change. Its `setup()` could also wrap `app.openapi` for the OpenAPI step below, but wrapping SB's `customize_openapi_response` from a plugin is more fragile than a step in core.

The one mechanism covers both cases:
- **Renaming or aliasing:** an old or site-specific name points to a plugin route; the target name keeps working.
- **Overriding:** a core path points to a plugin route, which then serves it. The core route becomes unreachable through HTTP, while internal calls and hooks are unaffected.

**OpenAPI shows the aliases.** SB already post-processes the schema: `app.openapi` is replaced by `customize_openapi_response` (`korp/app.py:366–472`). One more step there (~20 lines) applies the table to the generated `paths`:
- **Alias** (the source is not a core path): copy the target's path item to the alias path.
  - Give each copied operation a unique `operationId` (e.g. `<target id>__alias_<n>`), which OpenAPI requires.
  - Add to its description "Alias of `<target>`".
  - If the value marks the alias as deprecated, set `deprecated: true` (useful for old KP names kept for compatibility).
- **Override** (the source is a core path): replace the core path item with the plugin target's operations, keeping the core path's `operationId` so that generated clients do not change. Hide the target path from the schema if it is not meant to be called directly.

To support the deprecation flag, the setting's values may be either a target path or `{"target": "/x", "deprecated": true, "hide_target": false}`. The setting's type is then `dict[str, str | RouteRewrite]`, with `RouteRewrite` a small pydantic model.

The `/docs` page then lists the aliases with the target's parameters and responses, and FastAPI's interactive "Try it out" calls the alias path, which the middleware rewrites.

**Startup validation:**
- every target must be an existing route (error otherwise);
- a rewrite chain or cycle is an error;
- each rewrite is logged.

The same branch adds a check for clashes, in which a plugin route has the same path and method as a core route. Today the core route silently wins; the check makes such a clash a startup error that names the plugin.

**Risks, documented in the README:**
- Overriding a core endpoint can break the API contract that the frontend relies on.
- It can bypass authorization or caching, if the replacement does not call `check_authorization` or the cache helpers.
- An overridden core path is documented with the plugin's operations; its API contract is then the plugin's responsibility.

These are why the table is deployer-controlled configuration and not something a plugin can do on its own, and why hooks (`filter_request`, `filter_result`) are the preferred way to modify a core endpoint's behaviour.

**Tests:**
- rewritten GET and POST requests;
- `ROOT_PATH`;
- an unknown target and a cycle at startup;
- an override serving the plugin route;
- the OpenAPI schema: an alias path is present with a unique `operationId` and the `deprecated` flag; an overridden path has the plugin's operations; a hidden target is absent;
- the clash check.

### 10. `feature/cqp-tmpdir`: temporary directory for CQP's `sort` (small; source: `korp.cgi` `61ed6f8`)

Jira: [KP-12248](https://jira.eduuni.fi/browse/KP-12248).

- `CWB.run_cqp` already passes a copy of `os.environ` to CQP (`korp/cwb.py`, `env = os.environ.copy()`), so `TMPDIR` in the service's environment works today. However, KP's settings live in `.env`, which pydantic-settings reads without exporting it to `os.environ`.
- Add `Settings.CQP_TMPDIR: Path | None = None`, passed to the `CWB` constructor in the lifespan. When set, `run_cqp` sets `env["TMPDIR"]`.
- Tests: a fake `Popen` that captures the environment, with and without the setting. README and `.env.template`.

### Unplanned branches

Branches that came up while working on the plan, outside its numbered branches. Details are in the inventory of the current-state page.

- `test/cwb-error-decoding`: tests for SB's `run_cqp` error fixes (`973223b`); PR #70, merged by SB on 2026-11-04 as `2959505`. Jira: [KP-12277](https://jira.eduuni.fi/browse/KP-12277).
- `fix/cqp-registry-errors`: ignore CQP registry errors in `CWB.run_cqp`, so that one broken registry file no longer makes every CQP request fail; PR #71, merged by SB on 2026-11-04 as `2b27a4d`. Jira: [KP-12278](https://jira.eduuni.fi/browse/KP-12278).
- `test/response-contracts-settings`: make `tests/unit/test_response_contracts.py` independent of test order (two tests failed when the file was run alone without `CWB_REGISTRY` in `.env`); found in the review of `feature/sort-corpora`. Reviewed with `/review-changes` on 2026-12-15; PR [#78](https://github.com/spraakbanken/korp-backend/pull/78), merged by SB on 2026-12-15 as `1cb8c4a`.

### Not in this plan

The JWT differences listed on the analysis wiki page (required `exp`, `Protected: yes`, relative `pubkey_file`). They belong in KP's configuration or a small separate PR, if wanted ([KP-12250](https://jira.eduuni.fi/browse/KP-12250)).

## Plugins repo (`backend-plugins`)

### Branch line

Do step P2 ([KP-12258](https://jira.eduuni.fi/browse/KP-12258)) of the current-state page on `future` first. After that, `future` stays the frozen Flask line and `dev` becomes the FastAPI line (recorded in the branch policy on the current-state page).

### Task: packaging the plugins (`feature/packaging`, the first plugins-repo branch off `dev`)

Jira: [KP-12261](https://jira.eduuni.fi/browse/KP-12261).

A branch of its own, before the test setup and the ports. In detail:

- **One distribution per repo.** `pyproject.toml` defines a distribution named e.g. `kielipankki-korp-plugins`, which provides modules in the implicit namespace package `korpplugins`. Keep `korpplugins/` without an `__init__.py`. Separate distributions per plugin are possible later if versions need to diverge; they are not needed now.
- **Build backend.** It must handle a namespace package with several subpackages and package data, such as korpexport's formatter modules, which are loaded via `pkgutil`. Check whether `uv_build` supports this; otherwise use `hatchling` (`packages = ["korpplugins"]`). Verify that a built wheel contains every plugin and its data.
- **Third-party dependencies** become one optional extra per plugin, following the pattern of SB's `jwt` extra for `auth_jwt`. For example:
  - `kwicdownload = ["openpyxl"]`, replacing the unmaintained, XLS-only `xlwt` with XLSX output (the code change itself belongs to the kwicdownload port);
  - `all = [...]`, the union of the extras.
  
  Only the FastAPI-ported plugins are listed; the obsolete `shibauth` and `protectedcorporadb` are left out of the package, or removed from `dev`.
- **The backend is not a runtime dependency.** `korp-backend` is not on PyPI, so declaring it would make `pip install` fail. The plugins are installed into the backend's venv anyway. For the plugins repo's own development and tests, a `dev` dependency group gets the backend through `[tool.uv.sources]`, as a path to a backend worktree or a git URL with a ref, plus pytest, ruff and pyright.
- **Tool configuration:** the ruff and pyright configuration copied from SB's `pyproject.toml` (see Conventions).
- **Missing dependencies:** a plugin whose extra is missing raises, at import, an `ImportError` whose message names the extra, e.g. `pip install "kielipankki-korp-plugins[kwicdownload]"`. SB's loader re-raises import errors, so the backend refuses to start with a misconfigured `PLUGINS`.
- **Versions:** each plugin's version is given in its module-level `PLUGIN_INFO` (shown by `/info`), and the distribution has a version of its own.
- **README:**
  - installation for development: `uv pip install -e "/path/to/backend-plugins[extras]"` into the backend worktree's `.venv`, and the `uv sync --inexact` gotcha (below);
  - installation for deployment: `pip install "kielipankki-korp-plugins[extras] @ git+https://github.com/CSCfi/Kielipankki-korp-backend-plugins@<ref>"`;
  - how to enable plugins with `PLUGINS` and `PLUGINS_CONFIG`.
- **Ansible** (separate task [KP-12272](https://jira.eduuni.fi/browse/KP-12272), together with the deployment switch): install the distribution into the backend venv instead of cloning the repo onto `sys.path`.
- **Verification:**
  - In a fresh venv with the backend installed, `pip install .[all]`, then `python -c "import korpplugins.charcoder"` (after its port), and `create_app` with a plugin.
  - Build a wheel and list its contents.
  - Install a second test distribution that also provides a `korpplugins.<x>` module, and check that both are importable.

### Installing the plugins distribution

The distribution is installed into the backend's venv, choosing the plugins' extras (here `kwicdownload` and `logger`). With uv, use `uv pip install` with the same arguments; activate the backend's venv first, or pass `--python <backend>/.venv`.

- **From a working directory**, for development:
  ```
  pip install -e "/path/to/backend-plugins[kwicdownload,logger]"
  ```
  `-e` makes the install editable, so code changes take effect without reinstalling. Changes to `pyproject.toml`, such as new extras or dependencies, need a reinstall. See the `uv sync --inexact` gotcha in the next section.
- **From git**, for deployment, pinned to a tag or commit:
  ```
  pip install "kielipankki-korp-plugins[kwicdownload,logger] @ git+https://github.com/CSCfi/Kielipankki-korp-backend-plugins@v1.0.0"
  ```
  A branch name also works, but a pinned ref makes deployments reproducible. Ansible would use this form, with the ref as a variable, as it does now for the repo version.
- **From a built wheel**, e.g. one attached to a GitHub release or copied to the server:
  ```
  pip install "kielipankki_korp_plugins-1.0.0-py3-none-any.whl[kwicdownload,logger]"
  ```

In each case pip also installs the third-party packages named in the chosen extras, from PyPI. Publishing the distribution itself on PyPI or a private index would add a fourth form (`pip install "kielipankki-korp-plugins[...]"`) but is not needed.

After installing, enable the plugins with `PLUGINS` (full module names, e.g. `["korpplugins.logger", "korpplugins.kwicdownload"]`) and configure them in `PLUGINS_CONFIG`, a JSON object keyed by module name, in the environment or `.env` (in `.env`, enclose multi-line JSON in single quotes). SB removed the YAML plugin configuration file (`PLUGINS_CONFIG_FILE`) in `bf35188` (2026-11-09).

### How the app finds plugins from other repos or working directories

The app finds plugins by Python import, so a plugin only has to be importable in the backend's venv. SB's loader calls `importlib.import_module` on each `PLUGINS` entry.

- **Normal case:** each plugin repo is an installable distribution, installed into the backend's venv.
  - For a working directory: `uv pip install -e /path/to/backend-plugins` (an editable install, so edits take effect without reinstalling).
  - For deployment: `pip install "kielipankki-korp-plugins[...] @ git+https://…@<ref>"`.
  - Several repos can be installed side by side. Because `korpplugins` is an implicit namespace package (no `korpplugins/__init__.py`; keep it that way), each can provide its own `korpplugins.<name>` modules. A third party may also use its own top-level package; `PLUGINS` takes full module names.
- **Gotcha:** `uv sync` in the backend worktree removes packages that are not in SB's lock file, editable plugin installs included. Use `uv sync --inexact`, or reinstall the plugins after syncing; document this in the plugins repo's README. Likewise, `uv sync` without `--extra` or `--all-extras` removes the backend's own extras (e.g. `pyjwt` of `jwt`, which SB's `tests/unit/test_auth_protected_corpora.py` needs), so use `uv sync --group dev --all-extras` in a backend worktree.
- **Without installing**, for quick experiments: put the directory on `PYTHONPATH` in the process environment. This works already. A `.env` setting would not work for this, because pydantic-settings does not export `.env` values to `os.environ`, and imports happen in-process.
- **If a config-only search path is wanted later:** an optional `PLUGINS_PATH: list[Path]` setting, which the loader prepends to `sys.path` (KP's old `SEARCH_PATH`, ~5 lines). It is not planned now, since installing is cleaner and also installs the plugin's dependencies.

### Testing plugins (`test/fastapi-plugin-tests`, after `feature/packaging`)

Jira: [KP-12262](https://jira.eduuni.fi/browse/KP-12262).

**Unit tests**, with no CWB or DB:
- Call the `Hooks` methods directly with a fake `HookContext` and sample models and fragments, e.g. charcoder's encoding round trip and contenthider's masking of sb-dev KWIC rows.
- Call endpoint functions with a fake `Ctx`, as SB's `tests/unit/test_example_auth_plugin.py` does.

**Functional tests:**
- Use `korp.app.create_app({"TESTING": True, "PLUGINS": ["korpplugins.x"], "PLUGINS_CONFIG": {...}, ...})` with FastAPI's `TestClient`, exercising the plugin through real requests: hooks on `/concordance` (GET, POST, `stream=true`), plugin endpoints, and lifespan startup and shutdown.
- Note that `TESTING=True` disables plugins unless `PLUGINS` is given explicitly.

**Fixtures:**
- SB's `tests/conftest.py` imports its helpers as `tests.*`, from the backend root.
- The plugins repo's root `conftest.py` puts a backend checkout on `sys.path` (from the environment variable `KORP_BACKEND_DIR` or a `--korp-backend-dir` option) and loads SB's fixtures with `pytest_plugins = ["tests.conftest"]`. That gives `corpora`, `database`, `client_factory` and `get_json`, plus `CWBEncoder` for encoding test corpora.
- Plugin tests live in `korpplugins/<name>/tests/`, so that they don't clash with the backend's `tests` package.
- Plugins needing special data (hidden structures for contenthider, special characters for charcoder) get small corpora of their own, encoded with `CWBEncoder`.
- If this coupling to SB's test internals turns out to be brittle, the fallback is to copy a minimal `client_factory` fixture into the plugins repo.

**Checks:** `uv run pytest`, `ruff` and `pyright` in the plugins repo, run against the backend branch the plugins target (`sb-dev`, or `kp/deploy` while the hook PRs are open).

### Plugin ports

Each plugin gets its own `feature/<plugin>` branch off `dev`, with tests and an updated README. Config is under `PLUGINS_CONFIG["korpplugins.<name>"]`: route code reads it via `plugin.config(key, default)`, and hooks get it as the argument of `HOOKS_FACTORY`. Each plugin module has `HOOKS_FACTORY` (if it has hooks) and `PLUGIN_INFO`. In order:

1. **`lemgramcompleter`** ([KP-12263](https://jira.eduuni.fi/browse/KP-12263)): a `Plugin` with a route only.
   - Async SQL with bind parameters, which fixes the SQL injection via `wf`.
   - Caching with `caching.cache_prefix` and `ctx.cache`.
   - The endpoint name follows SB's style (e.g. `/lemgram-complete`).
   - frontend-vue uses Karp, so the endpoint is only useful once the frontend gets an adapter.
2. **`charcoder`** ([KP-12264](https://jira.eduuni.fi/browse/KP-12264)):
   - `filter_request` applies to all fields whose name contains `cqp`. Translated queries (`query` with `query_language`) are not encoded, as branch 4 has no hook on the final CQP (agreed with SB on 2026-12-17; see Query translation in branch 4).
   - `filter_result` decodes a copy recursively, keys included; cached fragments are never mutated.
   - In the longer run, `charcoder` may become unnecessary: with CQP's separator options, the core parses KWIC rows with a space, `/`, `<` or `>` in values correctly, so new corpora would not need the special-character encoding (except possibly `|`). The port is still needed for the existing corpora. See [Kielipankki Korp backend: unambiguous KWIC output with CQP's separator options](Kielipankki-Korp-backend-KWIC-separators).
3. **`contenthider`** ([KP-12265](https://jira.eduuni.fi/browse/KP-12265)):
   - `applies_to` the concordance routes and the dependency-relation sentence routes.
   - `filter_request` adds the hidden structures to `struct_attributes`.
   - `filter_result` is rewritten for sb-dev's KWIC shape (the `matches` list, `aligned`, token `structs`). It also masks the values in `structs.open`, which the old plugin leaked. It runs on the event loop (see Where the callbacks run in branch 4), so it should stay a quick in-memory pass over the rows.
   - Downloads: see SB's remark in branch 5 on sharing the filtering with kwicdownload.
4. **`logger`** ([KP-12266](https://jira.eduuni.fi/browse/KP-12266)):
   - Hook methods: `on_request`, `on_response`, `on_error`, `filter_result` (for hits) and the CQP hooks. CQP time comes from `elapsed` and is summed under a lock, because CQP runs per corpus in parallel.
   - SQL is logged via `before/after_cursor_execute` listeners registered in the plugin's `lifespan`.
   - The `loginfo` parameter becomes a header (e.g. `X-Korp-Loginfo`), because SB rejects unknown parameters.
   - File and syslog handlers are set up in the `lifespan`. Because `on_request`, `on_response` and `on_error` run on the event loop, where blocking calls are to be avoided (SB, 2026-12-17), the handlers should sit behind a `logging.handlers.QueueHandler` with a `QueueListener` thread started and stopped in the `lifespan` (recommendation).
   - A `logging.Filter` adds request data from `hooks.current()`, so other plugins (and SB's own messages) can log through it.
5. **`kwicdownload`** ([KP-12267](https://jira.eduuni.fi/browse/KP-12267)):
   - An `@api_handler(cache_headers=False)` route returning `Response(content, media_type=…, headers={"Content-Disposition": …})`.
   - Results come via `call_internal`.
   - `korpexport` is adapted to sb-dev's parameter names and KWIC shape, which is the largest part.
   - XLSX output uses `openpyxl`, and logging uses standard logging.
6. **`examples`** ([KP-12268](https://jira.eduuni.fi/browse/KP-12268)): rewritten for the new API (endpoint, hooks, lifespan, custom response, internal call).

## Interim deployment and documentation

- `kp/deploy` ([KP-12269](https://jira.eduuni.fi/browse/KP-12269); the name may change if colleagues prefer another) is a throwaway branch of `sb-dev` merged with the open feature branches, which KP deploys until SB has merged the PRs (current-state plan step 5). Switching Ansible from `future` is a separate task ([KP-12273](https://jira.eduuni.fi/browse/KP-12273)).
  - It is rebuilt from scratch only when needed, which means a force-push, an exception to the no-rebase rule that the wiki already allows for this branch. Otherwise new commits on `sb-dev` and on the feature branches are merged into it.
- After each branch, update the inventory status in `notes-wiki/Kielipankki-Korp-backend-current-state.md`.
- The decisions above were recorded on the current-state page on 2026-10-27 (inventory classifications, plugins repo `future` frozen after P2, branch prefixes (`feature/`, later also `fix/` and `test/`), optional ticket numbers, `kp/deploy`), and the branch-prefix rule in the top-level `CLAUDE.md` of the workspace was updated.

## Verification

- **Per branch:** ruff, pyright and pytest as above. New tests must fail without the change where they test new behaviour, and all existing tests must pass unchanged.
- **Branch 4:** run the full test suite with no hook plugin and with `plugins.example_hooks` loaded. Compare a sample of responses (JSON and `stream=true`) byte for byte, ignoring `elapsed`.
- **Branch 2:** `/info?exclude_undefined_corpora=true` and `/corpora/info?report_undefined_corpora=true` against a registry with one corpus without a registry file, one without data, and one whose registry file CQP cannot parse.
- **Branch 8:** `/info` with each `INFO_SHOW_PLUGINS` value and two plugins loaded.
- **Branch 9:** start the backend with `ROUTE_REWRITES` containing an alias and an override, then check with curl that both are served by the target routes, and that the server refuses to start with a bad target.
- **Branch 10:** with `CQP_TMPDIR` set to an empty directory, a large sorted concordance query leaves `sort`'s temporary files there (watch with `inotifywait` or `ls` while it runs).
- **Branch 6:** one of the 9 ScotsCorr corpora with `3 line/1 sentence` gives the same KWIC as KP's production Korp (`master`, which has the feature).
- **End to end, after the plugin ports:**
  1. Start the backend (`uv run uvicorn korp.main:app`) with KP test corpora and `PLUGINS=["korpplugins.logger","korpplugins.contenthider","korpplugins.charcoder"]`.
  2. Query `/concordance` with curl: GET and POST, with and without `stream=true`.
  3. Check the masking, the character decoding and the log file contents, including CQP times and the SQL from `/lexeme-counts`.
