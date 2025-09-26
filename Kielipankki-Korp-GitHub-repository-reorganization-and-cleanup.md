# Kielipankki Korp GitHub repository reorganization and cleanup (autumn 2025)


## Current state as of September 2025

- The Kielipankki Korp has two primary repositories:
    - [Kielipankki-korp-backend](https://github.com/CSCfi/Kielipankki-korp-backend/): 124 branches as of 2025-09-26
    - [Kielipankki-korp-frontend](https://github.com/CSCfi/Kielipankki-korp-frontend/): 36 branches

- In addition, the [Kielipankki-korp-ansible](https://github.com/CSCfi/Kielipankki-korp-ansible/) repository contains some configuration and a copy of the old CGI-based Korp backend (still used for KWIC downloading).

- Kielipankki-korp-backend and Kielipankki-korp-frontend are at their core forks of Språkbanken’s [korp-backend](https://github.com/spraakbanken/korp-backend) and [korp-frontend](https://github.com/spraakbanken/korp-frontend), but they also contain a couple of separate branch namespaces, e.g., for plugins and configurations.

- The repositories, in particular Kielipankki-korp-frontend, contain a large number of branches, many of which are obsolete and no longer relevant, which makes it more difficult to figure out what is still relevant.


## Goals

- Make the repository structure reflect more closely that of Språkbanken, branches in the separate namespaces should probably be extracted to repositories of their own.

- Remove obsolete branches or convert to tags such branches that are to be preserved for history.
    - Care should be taken not to lose history.


## Proposal

### Branches to be moved to new repositories

- Kielipankki-korp-backend
    - `authserver/master`: Move to a new repo Kielipankki-korp-authserver, branch `master` (or `main`?).
    - `corpusconfigs/future`: Move to a new repo Kielipankki-korp-corpus-config (?), maybe as branch `dev`.
    - `plugins/*`: Move to a new repo Kielipankki-korp-backend-plugins, renamed to omit the `plugins/` prefix. Merge the branches to branch `master` (or `main`?) for the current Kielipankki Korp and to branch `dev` for the future one, compatible with Språkbanken’s Korp with the plugin facility enhanced by us. At this stage, we could perhaps have also separate `dev-` branches for individual plugins.
    - `utils/*`: Move either to a new repo Kielipankki-korp-utils (or Kielipankki-korp-utilities or Kielipankki-korp-backend-utilities?), renamed to omit the `utils/` prefix, or to the existing [Kielipankki-utilities repo](https://github.com/CSCfi/Kielipankki-utilities). Which would be better? A new repo could be simpler in some ways and it could allow preserving commit hashes, but using Kielipankki-utilities would save one repo.

- Kielipankki-korp-frontend
    - `config/*`: Move to a new repo Kielipankki-korp-frontend-config, renamed to omit the `config/` prefix.
    - `news/*`: Move to a new repo Kielipankki-korp-news, renamed to omit the `news/` prefix.
    - `plugins/*`: Move to a new repo Kielipankki-korp-frontend-plugins, renamed to omit the `plugins/` prefix, and merge the branches to `master` (or `main`). (It’s currently unclear how the plugins will be implemented in the future Korp frontend, but very likely some of the current plugins won’t be needed and the rest will be need to rewritten. It could also be possible to have the plugins in the frontend configuration repo, but if a plugin is not strictly specific to Kielipankki, I think it might be easier for others to reuse it if it were in a separate repo.)

- Branches could be moved to new repositories in two steps:
    1. Create a new repo with the branches to be moved. Either
        1. clone the existing repo and remove other branches, or
        2. clone the existing repo and use [`git filter-repo`](https://github.com/newren/git-filter-repo) to keep only the files in the moved branches, which causes commit hashes to change.
    In both cases, commit history would be preserved for the included files.
    2. Remove the branches to be moved from the source repo.

- Moving the content of a branch to an existing repo may be somewhat more complicated as file paths may need to be changed. This may require using `git filter-repo`.


### Branches to be removed

- Obsolete branches should be removed, or converted to tags whenever a branch corresponds to a state that should be preserved in the history.

- Feature (topic) branches corresponding to features to be passed to Språkbanken as PRs should be preserved.


### Comments

The following comments were made in the (private) [Jira ticket](https://jira.eduuni.fi/browse/KP-10323) on the task:

- @mmatthiesencsc: The news could be a part of the Kielipankki-korp-ansible repo instead of having a repo of their own.

    - @janiemi: Would Kielipankki-korp-ansible be a good place for the Korp news, as the news are not Ansible-related? However, it would save us from having a probably rather small and very special-purpose repo. Where in Kielipankki-korp-ansible would you suggest having the news files? Could they be in a top-level directory, e.g. `news`, `newsdesk` or `korp-news`? I think they shouldn’t be buried deep in the Ansible directory hierarchy.

      Språkbanken have a separate newsdesk repo, which currently contains news on Karp and Mink as well as on Korp. As we are to install Mink in Kielipankki, Mink news could be stored alongside the Korp news. Having a separate repo would follow more closely Språkbanken’s repo structure, but I don’t think it’s necessary in this case.

- @mmatthiesencsc: For the utils I would maybe use the existing Kielipankki-utilities repo. But it depends on how large the collection is.

    - @janiemi: The [`utils/master` branch](https://github.com/CSCfi/Kielipankki-korp-backend/tree/utils/master) of Kielipankki-korp-backend currently contains only the [`authing/auth` script](https://github.com/CSCfi/Kielipankki-korp-backend/blob/utils/master/authing/auth) for managing authorization database data and [some scripts for processing Korp backend logs](https://github.com/CSCfi/Kielipankki-korp-backend/tree/utils/master/logutils). In addition, the branch [`convert-corpus-configs`](https://github.com/CSCfi/Kielipankki-korp-backend/tree/utils/convert-corpus-configs) contains [a script to convert JSON corpus configurations to YAML](https://github.com/CSCfi/Kielipankki-korp-backend/blob/utils/convert-corpus-configs/convert-corpus-configs/corpus-configs-json2yaml). These utilities are thus specifically _Korp_ utilities, or even Kielipankki-Korp utilities, not CWB utilities.

      It might indeed make sense to have these Korp utilities in the Kielipankki-utilities repo. A separate repo might make the utilities more visible to potential external users on other Korp sites, but these utilities are rather Kielipankki-specific.

- @Traubert: In the future, we will have to have an auth server that knows about corpora for Mink and Mink-Korp to talk to. Should we also migrate Korp-authserver to that, and have all corpus rights info on that server?

    - @janiemi: I don’t know if we need a separate auth server for Korp in the long run.


## Consequences

- Moving branches to new repos will also require changes to the Korp Ansible scripts, which will need to get the different components from different repos instead different worktrees for different branches of the same repo.
    - It may be best to copy branches to new repos first and remove them from the old ones only after the Ansible scripts have been changed to use the new location.