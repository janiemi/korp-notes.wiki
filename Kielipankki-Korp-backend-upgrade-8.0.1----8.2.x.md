# Kielipankki Korp backend upgrade 8.0.1 -> 8.2.x: notes and tasks


## General observations

-   Goal: Merge our additions feature by feature and create pull requests.
-   Our features are in separate branches, merged to the current master branch. In general, they are based on a single base commit in Språkbanken’s code, but the plugin library branch is based on the custom response branch.
-   The monolithic `korp.py` has been split into separate files and accessing the configuration has also changed, so Git merging cannot be used directly.
-   Some of our modifications may have become obsolete or unnecessary by the changes and fixes in Språkbanken’s code.
-   Språkbanken have also implemented Shibboleth authentication, but it is different from ours, so we will have to see if we can use it at least partially or with some additions.


## Features (branches) to be merged

1.  DONE `f-boolean-params`

    -   Done except for testing and the pull request

2.  DONE `f-config-db-charset`

    -   Done except for testing and the pull request

3.  CANCELLED `f-config-db-collate-lemgram`

    -   This is no longer needed, as Korp now relies on the database definition using the correct collation

4.  DONE `f-config-sort-corpora`

    -   Done except for testing and the pull request

5.  DONE `f-custom-response`

    -   Required by `f-pluginlib`
    -   Done except for testing and the pull request

6.  CANCELLED `f-extract-get-protected-corpora`

    -   Modified by `f-pluginlib`
    -   In Språkbanken’s code, this has now been moved to the authentication plugin, but `utils.py` contains `get_protected_corpora`, which in turn calls `authorizer.get_protected_corpora`. `authorizer` is an instance of abstract class `Authorizer`, for which a concrete subclass is defined in the authentication plugin `sbauth`.
    -   It would thus appear that this change need not be ported but the authentication/authorization plugin will need to be adapted appropriately.

7.  NEXT `f-pluginlib`

    -   By far, the largest feature and the one to require most work
    -   Required changes
        -   Rename the `korppluginlib` package to `korp.pluginlib`
            -   Also remove prefix `Korp` from `KorpEndpointPlugin` and `KorpCallbackPlugin`
        -   Move hook points to the respective view modules
        -   Make endpoint plugins work with the new module organization
            -   Consolidate with Martin Hammarstedt’s simple plugin approach, so that both approaches can be supported
        -   Change accessing configuration variables
            -   Maybe allow configuration in `PLUGINS_CONFIG["pluginnname"]` and `PLUGINS["pluginname"][1]` in the global config, removing support for `PLUGIN_CONFIG_PLUGINNAME` and module `pluginname.config`
                -   Copy values from the other places to `PLUGINS_CONFIG["pluginnname"]`
            -   Only support `dict`-like access: remove support for namespaces
        -   For endpoint plugins, convert to using additional decorators instead of an implicit `@main_handler` (added in @plugin.route) and passing the rest as arguments to `@plugin.route`
        -   Change access to global variables: they can now be imported from modules
            -   In fact, this is in the plugins themselves, not in `pluginlib`
    -   Plan
        -   Maybe first convert `korppluginlib`
        -   Then add hook points
        -   How to implement changes gradually so that the intermediate stages also work, and in which order?

8.  WAITING `f-report-undefined-corpora`

    -   This has been done except for amending the API specification and creating a pull request

9.  TODO `f-corpusconfig-attrlist-presets`

10. TODO `f-corpusconfig-subdir-templates`


## Features not yet ported to Korp backend 8

1.  Double contexts


## Plugins

1.  General

    -  Import the required symbols from `korp.util` instead of `pluginlib.app_globals`
    -  Change configuration access: `config.VAR` -> `app.config["VAR"]̃` or the like

2.  TODO `charcoder`

3.  TODO `contenthider`

4.  TODO `lemgramcompleter`

5.  TODO `logger`

6.  TODO `protectedcorporadb`

7.  TODO `shibauth`

    -   It would be good to be able to consolidate this with Språkbanken’s plugin for Shibboleth authentication if possible.