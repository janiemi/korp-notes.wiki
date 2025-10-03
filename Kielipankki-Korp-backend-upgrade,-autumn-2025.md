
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

- Note that – perhaps somewhat confusingly – branch names beginning with `f-` are based on the previous Korp backend version 8.0.1, whereas those beginning with `t-` have been (or are being) ported to 8.2.

- The features have been ordered in a rough priority order, the most important ones first.

- The feature branch name is preceded by the current status of porting the feature to Korp backend 8.2.

1.  _(Waiting, Required)_ `t-report-undefined-corpora`

    - Support reporting undefined corpora in the `corpus` parameter instead of returning an error and filtering out undefined corpora from the result of `/info`.
    - Required so that we need not have corpus data for all the configured corpora.
    - This has been done except for amending the API specification and creating a pull request

2.  _(In review, Required)_ `t-config-db-charset`

    - Configure database character set.
    - Required, since we use the non-default database character set `utf8mb`.
    - Done except for testing and a pull request

3.  _(In progress, Required)_ `t-pluginlib`

    - Implement support for Korp backend plugins, or rather, extend Språkbanken’s plugin facility in many ways to support the kinds plugins Kielipankki has been using.
    - Required, since the plugin `charcoder` is required.
    - By far, the largest feature and the one to require most work
    - Required changes
        - _(Done)_ Rename the `korppluginlib` package to `korp.pluginlib`
            - Also remove prefix `Korp` from `KorpEndpointPlugin` and `KorpCallbackPlugin`
        - _(In progress)_ Move hook points to the respective view modules
        - _(Done)_ Make endpoint plugins work with the new module organization
            - Consolidate with Martin Hammarstedt’s simple plugin approach, so that both approaches can be supported
        - _(Done)_ Change accessing configuration variables
            - Maybe allow configuration in `PLUGINS_CONFIG["pluginnname"]` and `PLUGINS["pluginname"][1]` in the global config, removing support for `PLUGIN_CONFIG_PLUGINNAME` and module `pluginname.config`
                - Copy values from the other places to `PLUGINS_CONFIG["pluginnname"]`
            - Only support `dict`-like access: remove support for namespaces
        - _(Done)_ For endpoint plugins, convert to using additional decorators instead of an implicit `@main_handler` (added in @plugin.route) and passing the rest as arguments to `@plugin.route`
        - Change access to global variables: they can now be imported from modules
            - In fact, this is in the plugins themselves, not in `pluginlib`
    - Plan
        - Maybe first convert `korppluginlib`
        - Then add hook points
        - How to implement changes gradually so that the intermediate stages also work, and in which order?

4.  _(In review)_ `t-custom-response`

    - Support responses with custom MIME type and headers. This makes it possible to add endpoints returning non-JSON responses, for example, for downloading data in a specific format.
    - Required by (included in) `t-pluginlib`.
    - Done except for testing and a pull request

5.  _(In review)_ `t-config-sort-corpora`

    - Configure if the `corpus` parameter is sorted by default or not (previously, always sorted) and allow overriding the default with the parameter `sort_corpora=true|false`.
    - Done except for testing and a pull request

6.  _(In review)_ `t-boolean-params`

    - Support true Boolean parameters to endpoints, e.g. when passing parameters as JSON.
    - Done except for testing and a pull request

7.  _(To do)_ `f-secondary-contexts`

    - Support secondary contexts used to the KWIC context further if necessary.
    - This is used by the ScotsCorr corpus.
    - This has been ported only relatively recently to Kielipankki Korp 8.0 and is yet to be ported to 8.2.

8.  _(To do)_ `f-corpusconfig-attrlist-presets`

    - Support in YAML corpus configurations presets for attribute lists and configurable other items (context, within, opts, translation), in addition to attribute presets.
    - This extension to the YAML corpus configurations might be ported only later.

9.  _(To do)_ `f-corpusconfig-subdir-templates`

    - Support in YAML corpus configurations corpus subdirectories and template files with common values for all the corpora in a subdirectory.
    - This extension to the YAML corpus configurations might be ported only later.

10. _(Not needed)_ `f-config-db-collate-lemgram`

    - Configure database collation for `/lemgram_count`.
    - This is no longer needed, as Korp now relies on the database definition using the correct collation

11. _(Not needed)_ `f-extract-get-protected-corpora`

    - Extract a function that lists protected corpora.
    - Modified by `f-pluginlib`
    - In Språkbanken’s code, this has now been moved to the authentication plugin, but `utils.py` contains `get_protected_corpora`, which in turn calls `authorizer.get_protected_corpora`. `authorizer` is an instance of abstract class `Authorizer`, for which a concrete subclass is defined in the authentication plugin `sbauth`.
    - It would thus appear that this change need not be ported but the authentication/authorization plugin will need to be adapted appropriately.


## Plugins

- Tasks for all plugins in general:
    - The plugin facility (`korp.pluginlib`, branch `t-pluginlib`) needs to be fully ported before before porting the plugins.
    - Rename `korppluginlib` -> `korp.pluginlib` and classes where appropriate.
    - Import the required symbols from `korp.util` instead of `pluginlib.app_globals`.
    - Change configuration access: `config.VAR` -> `app.config["VAR"]̃` or the like.
    - For view functions in endpoint plugins, use the usual decorator syntax.

- The following lists the plugins in a rough priority order.

1.  _(In progress, Required)_ `plugins/charcoder`

    - Convert spaces, `/`, `<` and `>` (and `|`) to and from the special characters to which they are encoded in Kielipankki corpora.
    - To be documented and tested.
    - Required to show the corpus data correctly in Korp and to make searches for values containing the encoded characters work.
    - The converted characters are used as separators or delimiters in the CWB KWIC output. More recent CWB versions (3.4.25+) have options to use different different characters (or strings), so we could probably get rid of this plugin.
        - That would require some modifications to Korp code and re-encoding all corpora.

2.  _(In progress, Required)_ `plugins/contenthider`

    - Hide structures marked with a given attribute in KWIC results by replacing their attribute values with specified fixed strings.
    - This is used in Suomi24 to hide messages whose deletion was requested, so this his required for Suomi24.
    - To be documented and tested.

3.  _(In progress)_ `plugins/logger`

    - Log various information on each Korp request.
    - Incorporate @Traubert’s changes used in the production Korp.
    - Do we need a logger like this in the long run?
    - To be documented and tested.

4.  _(In progress)_ `plugins/lemgramcompleter`

    - Provide lemgram completions for the simple search.
    - To be documented and tested.

5.  _(In progress)_ `plugins/kwicdownload`

    - Implement the backend-based KWIC download (a port of `korp_download.cgi`).
    - If we used only the frontend-based KWIC download, this would not be needed, but the backend-based implementation can be configured more easily.
    - To be documented and tested.

6.  _(In progress, not needed?)_ `plugins/protectedcorporadb`

    - Get information on whether a corpus is protected from the `korp_auth` database instead of a text file.
    - Incorporate @Traubert’s fixes used in the production Korp.
    - However, we could make do without this if we used the `.info` files in the CWB corpus data to record that a corpus is protected, as Språkbanken’s Korp now does.
    - To be documented and tested.

7.  _(To do or not needed?)_ `plugins/shibauth`

    - Support Shibboleth authentication and authorization using the `auth.py` auth server.
    - It would be good to be able to consolidate this with Språkbanken’s plugin for Shibboleth authentication if possible.
    - But is the Kielipankki authentication using Shibboleth any more?
    - CSC will implement authentication and authorization as they find best.
