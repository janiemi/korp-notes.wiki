# Kielipankki Korp threat model

Standing context for security reviews of Korp backend, plugin and frontend changes (used by the `/review-changes`
skill in the upgrade workspace). Keep it to about a page. Update it when the deployment, authentication or
authorization changes. Items marked _TBD_ are to be confirmed, mostly with CSC, who implement authentication and
authorization.

The assets, trust levels and invariants apply to all backend code lines: the FastAPI-based `sb-dev` line and the
Flask-based `dev-v8.2`, `future` and `master` (8.0.1, monolithic `korp.py`). The code references are to Språkbanken's
FastAPI backend (`sb-dev`, checked at `2b27a4d`, 2026-11-03); re-locate them by name if they have moved, and map them
to the corresponding code when reviewing a Flask branch.

## Exposure

- Public web service at Kielipankki (Language Bank of Finland). Most queries come from anonymous users through the Korp
  frontend, but the backend API is also called directly by scripts.
- Backend: FastAPI (ASGI) on Gunicorn, behind a reverse proxy (_TBD: which, and which headers it sets or strips_); CWB
  (`cqp`, `cwb-scan-corpus` run as subprocesses), MariaDB, Memcached. The Flask lines run as WSGI applications: `future`
  on Gunicorn with sync threads, and production `master` (_TBD: server and worker type_).
- Authentication and authorization: auth plugins implementing `korp.auth.Authorizer`, to be implemented by CSC
  (_TBD: OpenID Connect with JWTs; status_). Entitlements to restricted corpora come from Language Bank Rights (LBR)
  (_TBD: mechanism_).

## Assets, most important first

1. Content of protected (licence-restricted) corpora. It must not reach unauthorized users in any form: concordances
   and context, frequencies and statistics, dependency relations (word picture), lexeme counts, time data, attribute
   values, downloads, cached responses, or error messages that quote corpus content.
2. Availability: CWB, database and Memcached resources (expensive or unbounded queries, large results).
3. Secrets: database credentials, token signing or verification keys, plugin credentials.
4. User identity and entitlement information (personal data).

Corpus metadata of all corpora is public, listed by routes `/info` and `/corpora/info`: corpus ids, sizes, attribute
lists, the items in the `.info` file of a corpus.

## Trust levels

- Untrusted: every request parameter and body field (corpus lists, CQP, `within`, `show`, `sort`, group-by and so on),
  request headers, and authentication tokens until verified. Frontend URL parameters and anything rendered from
  corpus content are untrusted on the frontend.
- Trusted (admin-controlled): backend settings, plugin configuration, corpus configurations, CWB registry. Exception:
  changes to `protected` or other access-related settings are security-relevant even in trusted files.

## Invariants (a violation is high severity)

1. Every route that returns data derived from corpus content calls `korp.auth.check_authorization` for all requested
   corpora (including each part of a parallel corpus `a|b`) before producing output. Plugins that replace, wrap or add
   routes, or modify request arguments (for example the corpus list) after validation, must keep this property.
2. Fail closed: if protection or entitlement information cannot be read, protected corpora are treated as
   inaccessible, not as unprotected. (KP `9fad1e7` did this for the old protected-corpora database.) On `sb-dev`,
   `Authorizer._get_protection_info` lets errors from `_fetch_protection_info` (such as `CQPError`) propagate, so a
   failed fetch fails closed; however, corpora missing from the fetch result are treated as unprotected
   (`korp/auth.py`), and so are corpora without an `info` block in `plugins/protection_cwb.py`. That module also
   reads an unreadable `.info` file as unprotected, because CQP reports it like a missing one. Since
   `fix/protection-info-undefined-corpora`, the bundled plugins list corpora that CQP cannot select as protected in
   `/info`'s `protected_corpora`; `check_authorization` still fails closed for them (`CQPError`). _TBD: how CSC's
   plugin behaves on errors. Since `feature/sort-corpora`, `check_authorization` may receive the corpora of
   `/concordance` in request order (with `sort_corpora=false`); check that CSC's plugin does not assume sorted
   input._
3. Caches never serve a response computed for an authorized user to someone else: server-side cache keys and HTTP
   cache headers (`Cache-Control`, `Vary`, `cache_vary_headers()`) must account for authorization.
4. Request input never reaches SQL except through bound parameters, never reaches a subprocess command line or a shell,
   and reaches CQP only through the existing validation or escaping helpers. Identifiers taken from input (corpus ids,
   attribute names, table names) are validated against known values.
5. Request input never selects a file path outside the configured directories.
6. Errors do not expose secrets, tracebacks or protected content unless the deployment explicitly enables traceback
   exposure for debugging.
7. Frontend: corpus content and URL parameters are never rendered as HTML (`v-html`) without sanitization.

## Known risky areas

- CQP query construction (`korp/cqp.py`) and CWB invocation (`korp/cwb.py`).
- Database access (`korp/db.py` and the routers using it: dependency relations, lexeme counts, time data).
- Authorization (`korp/auth.py`) and the auth plugins; plugin hooks that see or change requests and responses.
- Caching (`korp/caching.py`, Memcached), including deserialization of cached data.
- Settings with security effects: CORS (`CORS_ALLOW_*`), `ROOT_PATH`, rate limiting, traceback exposure.
- Ansible: secrets, file permissions, exposed ports, service users.

## Accepted risks and out of scope

- _TBD_: whether resource exhaustion by legitimate but expensive CQP queries is handled only by timeouts and rate
  limiting.
- _TBD_: the `/concordance` `pagination_state` checksum has no server secret, so a client can forge the saved hit
  counts. This distorts only that client's own pagination, and authorization is still checked for the requested
  corpora. An HMAC with a server secret would make it tamper-proof. (Security review of `feature/sort-corpora`,
  2026-12-10.)
- Frontend configuration and corpus configurations are public.
