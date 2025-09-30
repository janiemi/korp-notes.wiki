
# Kielipankki Korp backend upgrade, autumn 2025 (8.0.1 to 8.2.x): notes and tasks


## Goals

- Use the same codebase as Språkbanken, with Kielipankki modifications implemented in the configuration or as plugins.

- Merge Kielipankki additions and modifications feature by feature to Språkbanken’s code and create pull requests to Språkbanken.


## Current state as of September 2025


### Språkbanken’s Korp backend

- The current version of [Språkbanken’s Korp backend](https://github.com/spraakbanken/korp-backend) is 8.2.5.
    - Språkbanken’s Korp backend has been stable since early 2023, with only a handful of bug-fix and documentation update commits after that.

- The previous monolithic `korp.py` has been split into separate modules, and accessing the configuration has also changed.
    - Modularizing the code is in many ways a good thing.

- THe current version runs (at least with minor dependency updates) on Python 3.9 but not 3.11.
    - Running on more recent Python versions would require at least updating dependencies and possibly also code, which could be done at Språkbanken in autumn 2025 at the earliest (see [@MartinHammarstedt’s comment](https://github.com/spraakbanken/korp-backend/issues/33#issuecomment-3012579223)).

- Språkbanken have also implemented Shibboleth (?) and JWT authentication as plugins.

- New code in the Korp backend contains some type hints.


### Kielipankki Korp backend

- [The Kielipankki Korp backend](https://github.com/CSCfi/Kielipankki-korp-backend/) is based on Språkbanken’s version 8.0.1.

- Because of the major changes in Språkbanken’s Korp, Git merging cannot be used directly to incorporate them into our code.

- Kielipankki features are in separate branches, merged to the current master branch. In general, they are based on a single base commit in Språkbanken’s code, but the plugin library branch is based on the custom response branch.

- Some of the Kielipankki modifications may have become obsolete or unnecessary by the changes and fixes in Språkbanken’s code.

- Much of the porting work has already been done (in 2023), but testing, documentation and creating pull requests still remains to be done, as well as porting a couple of features.

- If we need to make the Korp backend run on more recent Pythons before Språkbanken’s update, we will need to update the dependencies ourselves. We could then create a pull request for the changes.
    - A reasonable update would perhaps make Korp run on all currently (or until recently) supported Python versions (3.9 to 3.14), but would it be too difficult? Probably at least versions 3.10 to 3.12 should be supported.
    - At least in the development phase, we can use a virtual environment with Python 3.9.

- Språkbanken’s authentication implementation it is different from ours, so we will have to see if we can use it at least partially or with some additions

- It would be nice to add type hints to our code, too, but that would be a major undertaking that would probably delay the upgrade.


## Pytest testing support

- Preliminary [Pytest](https://pytest.org) testing support has been added in branch `t-pytest-tests`.

- It would be great if the testing support were in place (merged to Språkbanken’s code) and our features had tests before creating pull requests for them.

- A [pull request](https://github.com/spraakbanken/korp-backend/pull/21) has been created from a previous state of the branch, and @MartinHammarstedt has tentatively approved it, but the branch has been updated since then.

- The intention is to add a couple of features to the testing support before updating the pull request:
    - Use `cwb-makeall` instead of `cwb-make` in creating test corpora, to avoid having to install the CWB-Perl package, as suggested by @MartinHammarstedt.
    - Support specifying corpus data in the “pretty” XML format produced by Sparv.
    - Specify default collation for database.
    - Remove possibly existing corpus data from a multi-corpus table before importing.

- It would be great if some support could be added for testing plugins, but that may more complicated.


## Features (branches) to be merged

-   Note that – perhaps somewhat confusingly – branch names beginning with `f-` are based on the previous Korp backend version 8.0.1, whereas those beginning with `t-` have been (or are being) ported to 8.2.

1.  _(In review)_ `t-boolean-params`

    -   Done except for testing and a pull request

2.  _(In review)_ `t-config-db-charset`

    -   Done except for testing and a pull request

3.  _(Not needed)_ `f-config-db-collate-lemgram`

    -   This is no longer needed, as Korp now relies on the database definition using the correct collation

4.  _(In review)_ `t-config-sort-corpora`

    -   Done except for testing and a pull request

5.  _(In review)_ `t-custom-response`

    -   Required by `t-pluginlib`
    -   Done except for testing and a pull request

6.  _(Not needed)_ `f-extract-get-protected-corpora`

    -   Modified by `f-pluginlib`
    -   In Språkbanken’s code, this has now been moved to the authentication plugin, but `utils.py` contains `get_protected_corpora`, which in turn calls `authorizer.get_protected_corpora`. `authorizer` is an instance of abstract class `Authorizer`, for which a concrete subclass is defined in the authentication plugin `sbauth`.
    -   It would thus appear that this change need not be ported but the authentication/authorization plugin will need to be adapted appropriately.

7.  _(In progress)_ `t-pluginlib`

    -   By far, the largest feature and the one to require most work
    -   Required changes
        -   _(Done)_ Rename the `korppluginlib` package to `korp.pluginlib`
            -   Also remove prefix `Korp` from `KorpEndpointPlugin` and `KorpCallbackPlugin`
        -   _(In progress)_ Move hook points to the respective view modules
        -   _(Done)_ Make endpoint plugins work with the new module organization
            -   Consolidate with Martin Hammarstedt’s simple plugin approach, so that both approaches can be supported
        -   _(Done)_ Change accessing configuration variables
            -   Maybe allow configuration in `PLUGINS_CONFIG["pluginnname"]` and `PLUGINS["pluginname"][1]` in the global config, removing support for `PLUGIN_CONFIG_PLUGINNAME` and module `pluginname.config`
                -   Copy values from the other places to `PLUGINS_CONFIG["pluginnname"]`
            -   Only support `dict`-like access: remove support for namespaces
        -   _(Done)_ For endpoint plugins, convert to using additional decorators instead of an implicit `@main_handler` (added in @plugin.route) and passing the rest as arguments to `@plugin.route`
        -   Change access to global variables: they can now be imported from modules
            -   In fact, this is in the plugins themselves, not in `pluginlib`
    -   Plan
        -   Maybe first convert `korppluginlib`
        -   Then add hook points
        -   How to implement changes gradually so that the intermediate stages also work, and in which order?

8.  _(Waiting)_ `t-report-undefined-corpora`

    -   This has been done except for amending the API specification and creating a pull request

9.  _(To do)_ `f-secondary-contexts`

    - This has been ported only relatively recently to Kielipankki Korp 8.0 ans is yet to be ported to 8.2.

10. _(To do)_ `t-corpusconfig-attrlist-presets`

    - This extension to the YAML corpus configurations might be ported only later.

11. _(To do)_ `t-corpusconfig-subdir-templates`

    - This extension to the YAML corpus configurations might be ported only later.


## Plugins

1.  General

    -  The plugin facility (`korp.pluginlib`, branch `t-pluginlib`) needs to be fully ported before before porting the plugins.
    -  Rename `korppluginlib` -> `korp.pluginlib` and classes where appropriate.
    -  Import the required symbols from `korp.util` instead of `pluginlib.app_globals`.
    -  Change configuration access: `config.VAR` -> `app.config["VAR"]̃` or the like.
    -  For view functions in endpoint plugins, use the usual decorator syntax.

2.  _(In progress)_ `plugins/charcoder`

    - To be documented and tested.

3.  _(In progress)_ `plugins/contenthider`

    - To be documented and tested.

4.  _(In progress)_ `plugins/kwicdownload`

    - To be documented and tested.

5.  _(In progress)_ `plugins/lemgramcompleter`

    - To be documented and tested.

6.  _(In progress)_ `plugins/logger`

    - Incorporate @Traubert’s changes used in the production Korp.
    - To be documented and tested.

7.  _(In progress)_ `plugins/protectedcorporadb`

    - Incorporate @Traubert’s fixes used in the production Korp.
    - To be documented and tested.

8.  _(To do)_ `plugins/shibauth`

    - It would be good to be able to consolidate this with Språkbanken’s plugin for Shibboleth authentication if possible.
    - But is the Kielipankki authentication using Shibboleth any more?
