# Kielipankki Korp backend upgrade 8.0.1 -> 8.2.x: notes and tasks


## General observations

-   Goal: Merge our additions feature by feature and create pull requests.
-   Our features are in separate branches, merged to the current master branch. In general, they are based on a single base commit in Språkbanken’s code, but the plugin library branch is based on the custom response branch.
-   The monolithic `korp.py` has been split into separate files and accessing the configuration has also changed, so Git merging cannot be used directly.
-   Some of our modifications may have become obsolete or unnecessary by the changes and fixes in Språkbanken’s code.
-   Språkbanken have also implemented Shibboleth authentication, but it is different from ours, so we will have to see if we can use it at least partially or with some additions.


## Features (branches) to be merged

-   Note that – perhaps somewhat confusingly – branch names beginning with `f-` are based on the previous Korp version 8.0.1, whereas those beginning with `t-` have been (or are being) ported to 8.2.

1.  _(In review)_ `t-boolean-params`

    -   Done except for testing and the pull request

2.  _(In review)_ `t-config-db-charset`

    -   Done except for testing and the pull request

3.  _(Not needed)_ `f-config-db-collate-lemgram`

    -   This is no longer needed, as Korp now relies on the database definition using the correct collation

4.  _(In review)_ `t-config-sort-corpora`

    -   Done except for testing and the pull request

5.  _(In review)_ `t-custom-response`

    -   Required by `t-pluginlib`
    -   Done except for testing and the pull request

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

9.  _(Todo)_ `t-corpusconfig-attrlist-presets`

10. _(Todo)_ `t-corpusconfig-subdir-templates`


## Features not yet ported to Korp backend 8

1.  _(Todo)_ Secondary contexts

2.  _(Todo)_ [`korp_download.cgi`](https://github.com/CSCfi/Kielipankki-korp-backend/blob/master-v2.8/korp_download.cgi) and the [`korpexport`](https://github.com/CSCfi/Kielipankki-korp-backend/tree/master-v2.8/korpexport) package

    -  The functionality should be ported as an endpoint plugin.
    -  This is still a CGI script written in Python 2.7.


## Plugins

1.  General

    -  The plugin facility (`korp.pluginlib`) needs to be fully ported before before porting the plugins.
    -  Rename `korppluginlib` -> `korp.pluginlib` and classes where appropriate.
    -  Import the required symbols from `korp.util` instead of `pluginlib.app_globals`.
    -  Change configuration access: `config.VAR` -> `app.config["VAR"]̃` or the like.
    -  For view functions in endpoint plugins, use usual decorator syntax.

2.  _(Todo)_ `charcoder`

3.  _(Todo)_ `contenthider`

4.  _(Todo)_ `lemgramcompleter`

5.  _(Todo)_ `logger`

6.  _(Todo)_ `protectedcorporadb`

7.  _(Todo)_ `shibauth`

    -   It would be good to be able to consolidate this with Språkbanken’s plugin for Shibboleth authentication if possible.
