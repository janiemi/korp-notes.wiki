# Kielipankki Korp upgrade 2025/2026: notes and tasks


- Names and terminology used on this and related pages:
    - _Kielipankki_ = [The Language Bank of Finland](https://www.kielipankki.fi/language-bank/)
    - _Språkbanken_ = [Språkbanken Text](https://spraakbanken.gu.se/en)
    - _PR_ = GitHub pull request


## Current state as of September 2025

- As of autumn 2025, the [Kielipankki Korp](https://www.kielipankki.fi/korp) is based on Språkbanken’s Korp roughly as it was in February 2022, but with many modifications or additions of our own.

- Both the backend and the frontend at Språkbanken have changed significantly since then, although the changes are more of a technical nature. The current version has few new features visible to the user, but the UI has a few changes.

- The new version of Korp is required for [Mink](https://spraakbanken.gu.se/mink/), which is to be taken in use also in Kielipankki.

- The Kielipankki additions make it difficult and laborious to keep up to date with Språkbanken’s Korp, as they need to be ported to each new version that is taken into use.


## Goals

- The Kielipankki Korp should use the same codebase as Språkbanken’s Korp, with differences implemented in the configuration.
    - This should significantly reduce the work needed to keep the Kielipankki Korp up-to-date.
    - It should also make it simpler for us to contribute features to the common codebase.
    - In general, the default behaviour without a specific configuration should be that of Språkbanken. However, Språkbanken also wish to reduce the amount of Språkbanken-specific code in the main codebase.
    - This could also mean that the Kielipankki-korp-backend and Kielipankki-korp-frontend repositories would mainly be used as forks of Språkbanken’s repositories, with topic branches for pull requests but optimally without long-running branches diverging from Språkbanken’s code.
    - We need to collaborate more with Språkbanken when implementing features.

- A preliminary version of the new Kielipankki Korp should be publicly available by the end of the year 2025 and as the production Korp in spring 2026.
    - This version might still lack some features in the current production Korp.


## Tasks

- To achieve the goals, we should port or re-implement our modifications and additions feature by feature on top of Språkbanken’s Korp code and create pull requests for them to Språkbanken.
    - Often it would also make sense to create an issue first, for discussing a feature, and then a pull request addressing the issue. This is not mandatory, however.

- In general, it would make sense to do the backend tasks before the frontend ones.
    - The new frontend requires the new backend, whereas the new backend could probably be used with the old frontend (perhaps with minor changes).
    - The frontend is currently also being actively developed, unlike the backend, so it would probably be better to take a later state of the frontend as the basis of our development.

- Another approach would be to begin with minimal changes to the backend and frontend to make them work, so that we can have a public server for the new Korp relatively early, and then gradually add features to both.
    - This was approach was chosen on 2025-10-03.

- Tasks can be divided into a couple of groups, listed below.


### Backend

- Much of the work on the backend has already been done, but testing, documentation and creating pull requests still remains to do, as well as porting a couple of features.

- [Backend tasks listed in some detail.](https://github.com/janiemi/korp-notes/wiki/Kielipankki-Korp-backend-upgrade,-autumn-2025)


### Frontend

- The frontend code has changed (and will probably still change) significantly.
    - Much of the code has been [rewritten](https://github.com/spraakbanken/korp-frontend/issues/374).
    - Most of the code has been converted to TypeScript.
    - Some of the technologies used previously have been dropped, for example, generating HTML from Pug.
    - The code has been modernized in many respects.
    - The migration to Vue.js is still work in progress.

- All this means that most of our code modifications will probably need to be reimplemented on top of the new code.

- In particular, the plugin system will need to be completely rethought.

- [Frontend tasks listed in some detail.](https://github.com/janiemi/korp-notes/wiki/Kielipankki-Korp-frontend-upgrade,-autumn-2025)


### Corpus configurations

- The current frontend JavaScript corpus configurations need to be converted to backend YAML configurations. The configurations are needed by the new frontend.

- YAML configurations for Kielipankki corpora (as of 2025-05-20) are currently in the [`corpusconfigs/future` branch](https://github.com/CSCfi/Kielipankki-korp-backend/tree/corpusconfigs/future) of Kielipankki-korp-backend, but they will probably be moved to a repository of their own.

- A conversion script from JavaScript to YAML corpus configurations is currently [here](https://github.com/CSCfi/Kielipankki-korp-backend/blob/utils/convert-corpus-configs/convert-corpus-configs/corpus-configs-json2yaml).

- The current frontend configuration uses JavaScript functions to generate parts of corpus configurations.
    - This is obsolete with backend corpus configurations.
    - We need to use the corpus configurations extracted in a Web browser’s JavaScript console as the source for the conversion script, instead of the JavaScript configuration files.

- The YAML configurations would benefit from a number of additional features that we could implement, for example, to reduce repetition in the configurations of corpora containing many subcorpora.
    - Some ideas for these are listed [here](https://github.com/spraakbanken/korp-frontend/discussions/321#discussioncomment-5719470).
    - Such features would in many cases require modifications to both the backend and frontend.

- It may make sense to begin with the YAML corpus configuration features currently supported by Språkbanken and perhaps later implement extensions.
    - We could then provide scripts to convert from the basic configurations to extended ones.
    - However, it might be easier to convert from the JavaScript configurations directly to the extended YAML configurations, as they might be more similar to each other.


### Authentication and authorization

- The authentication and authorization code (plugins) for the Korp backend and frontend will need to be implemented by CSC, as they have the required knowledge and the environment where the auth code should work.


### Git(Hub) repositories

- Currently, the Kielipankki Korp has two primary repositories, [Kielipankki-korp-backend](https://github.com/CSCfi/Kielipankki-korp-backend/) and [Kielipankki-korp-frontend](https://github.com/CSCfi/Kielipankki-korp-frontend/).

- In addition, the [Kielipankki-korp-ansible](https://github.com/CSCfi/Kielipankki-korp-ansible/) repository contains some configuration.

- Kielipankki-korp-backend and Kielipankki-korp-frontend are at their core forks of Språkbanken’s [korp-backend](https://github.com/spraakbanken/korp-backend) and [korp-frontend](https://github.com/spraakbanken/korp-frontend), but they also contain a couple of separate branch namespaces, e.g., for plugins and configurations.

- To make the repository structure reflect more closely that of Språkbanken, branches in the separate namespaces should probably be extracted to repositories of their own.

- The repositories, in particular Kielipankki-korp-frontend, contain a large number of branches, some of which are obsolete and no longer relevant, which makes it more difficult to figure out what is still relevant.
    - Obsolete branches should be removed or converted to tags if the branch is to be preserved for history.
    - Care should be taken not to lose history.

- [A somewhat more detailed repository cleanup and reorganization plan.](https://github.com/janiemi/korp-notes/wiki/Kielipankki-Korp-GitHub-repository-reorganization-and-cleanup)

- Cleaning up and reorganizing the repositories are not prerequisites for other work on the Korp upgrade, but they might make it easier by reducing “noise” in the repository.


## Timetable

A very rough and tentative timetable for the Korp upgrade:

- 2025-10: Minimally modified version running with public Kielipankki corpora
- 2025-11: More features added gradually
- 2025-12: Support for authentication and restricted corpora
- 2026-02: In production


## Concerns

- At Språkbanken, the Korp backend has been stable since early 2023, with only a handful of bug-fix and documentation update commits after that. It should thus be relatively easy to create PRs for.

- In contrast, the Korp frontend is actively developed; in particular, it is being ported to [Vue.js](https://vuejs.org/). This means that it is a moving target for PRs.

- At Språkbanken, improving the configurability of the Korp frontend has been scheduled only after completing the migration to Vue.js. They might thus not always be happy about our PRs for code that we would need to make the Korp frontend more configurable to our needs.

- Språkbanken’s responses to our pull requests might sometimes be slow, which may slow down our development, in particular when the next feature to be implemented would depend on a feature for which a PR is left waiting.

- Urgent other tasks may take time from Korp tasks.


## Meeting notes

### 02-10-2025

- Sam: CSC would like to ditch old auth code completely, instead integrating rights management into out sb-auth implementation (as in Mink). What else can we ditch? korp-download.cgi for sure.

- Sam: We could go ahead rapidly with provisioning a VMWare instance that doesn't need to have a big enough disk for download/, that can stay in the old machine. In this new machine we should include only those of our changes that are ready to go. Even those that we think are important don't need to exist for it to go live for testing. But we'll already import all the corpora there.
  - Benefit: we will have a constant view of what corpora / features have problems
  - Drawback: there are also restricted corpora, what do we do with those? Probably start with an installation that does have them all, but with a broken auth mechanism so that nobody can get authentication to see them yet

- Action plan from CSC POV:
  - Rebase future branches of backend and frontend to SB, so we get an up-to-date branded version
  - Make new repositories for:
    - [Kielipankki-korp-corpus-configuration](https://github.com/CSCfi/Kielipankki-korp-corpus-configuration)
    - [Kielipankki-korp-frontend-configuration](https://github.com/CSCfi/Kielipankki-korp-frontend-configuration)
    - [Kielipankki-korp-backend-plugins](https://github.com/CSCfi/Kielipankki-korp-backend-plugins)
  - Rework existing Ansible for korp-future, which uses worktrees, to use these new repositories
  - Provision result first on Pouta, planning to move to VMWare, and work on sb_auth / aai.kielipankki.fi integration

- What plugins can we throw away?
  - Definitely:
    - authserver
    - shibauth
  - Hopefully:
    - protectedcorporadb (SB uses CWB data to mark whether a corpus is protected)

- What plugins do we absolutely need to have
  - charcoder (though in principle even that would not be needed if we altered corpus data to avoid collisions with special characters)

- Roadblocks related to frontend and backend code that Jyrki needs to resolve:
  - Backend:
    - Presence of plugin mechanism in backend: if we want charcoder, we need this
    - Corpus hiding mechanism for corpora with configuration but no content (or we can just skip the one problematic corpus)
  - Frontend:
    - Handling unavailable corpora
    - Some more, for Jyrki to go through and prioritize

### 22-10-2025

- We're going to use merge commits in the code and configuration repos for Korp

- We'll provision kielipankki.fi/future/korp with the new configuration and plugin repos, although the plugin mechanism won't work at first

- There already is corpus configuration for many corpora, some selection of them will be enabled

- Next dev steps: port the backend plugin mechanism to SB's Korp-backend so we can use our plugins, and somehow enable our essential frontend plugins (alternatives: get them into SB's code, or bring in a new Kielipankki-korp-frontend-plugins repo for them)

- Auth: KP-AAI provides entitlement data. We will develop a mechanism in "sb-auth" (or korp-auth) that maps these entitlements to corpus names, and this will replace `auth.py`. `protectedcorporadb` will be replaced by use of CWB info files (SB korp-backend has a mechanism for gettung the protected status of a corpus from them). Note: `korp-install-corpora.sh` currently installs the protected status into the database, that mechanism can be removed.

- Mid-term future: corpus provisioning to korp-future should be done from our Allas integration, which currently uses a public bucket; we should use a private one instead, and develop a mechanism for Korp to fetch them with a key, so we can have protected _and_ public corpora coming from there.

### 03-11-2025

- We moved to sync threads for now because new versions of Gunicorn have gevent threads that block up the backend, has to be revisited

- korp-auth in progress

- We discussed whether the Korp corpus entitlement information should be in korp-auth or only in the corpus configurations, and have the backend sort out authorization - that would mean writing new code for the backend

- Currently (in SB's Korp) the information about protected vs unprotected comes from the backend, which reads it from corpus configurations. But the information about entitlements lives in sb-auth. We have a choice over whether to have all our entitlement information in auth, or integrate that into the corpus configurations. But if the former, we need to either set up a way for our corpus installation script to configure auth on-line, or do it via Ansible. Question: how exactly do we now get the mapping from ACA entitlement to corpus names currently?

### 17-11-2025

- Jyrki's backend PRs have not been accepted by SB (yet), our future branch will still have them, so there is that divergence for now

- We configured the future branch of korp-backend to use a working gevent

- The standard Ansible overwrites it with newest gevent, this needs to be disabled for future builds to work

- The korp.svg image in the frontend is temporarily broken, images need to be in the frontend repo, that one was only in the frontend code repo

- We can proceed to install some public production corpora now to see how broken the configuration looks

- Once korp-auth is put into production on proxy, Sam will connect future/korp to it so we can log in, and Mink should be able to communicate as well

- We have no logging now, seems urgent to fix somehow

- Some key functionalities still missing, especially charcoder (which needs the whole backend plugin system)

### 01-12-2025

- Jyrki has been improving korp-export-corpora

- Corpora are new pretty easy to publish from Korp3 to korp-future

- Some corpora error out verbosely when clicking around in the UI, see [gist](https://gist.github.com/Traubert/4fd29522eb54756bae96458616f316fb)

- Outstanding glaring UI issues: still broken image, the erroring out corpora, charcoder missing - once those are there, this can be shown to people

- Next agenda item for Sam is getting non-public corpora on Korp-auth

- Jyrki will get plugin functionality to work so we get charcoder and logger

- We discussed the future management of backend configs. We currently have a manually produced repository of backend configs. In the future, these need to also be generated for new corpora. Some kind of skeleton can be make from korp-make, but they need manual work too (basically, the process is up to Jyrki and Erik to work out). Should corpus exporting result in the backend config being put into the archive? If so, should the provisioning Ansible take care than the installed version is the same as the versioned version? Or should the configs simply only live in Github?

- New progress checklist at https://github.com/janiemi/korp-notes/issues/1