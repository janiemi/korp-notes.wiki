
# Kielipankki Korp frontend upgrade, autumn 2025 (9.1.0 (2022-02-02) to 9.11.3+ (2025-MM-DD)): notes and tasks


## Goals

- Use the same codebase as Språkbanken, with Kielipankki modifications implemented in the configuration or as plugins.

- Merge Kielipankki additions and modifications feature by feature to Språkbanken’s code and create pull requests to Språkbanken.


## Current state as of September 2025


### Språkbanken’s Korp frontend

- The current version of [Språkbanken’s Korp frontend](https://github.com/spraakbanken/korp-frontend/) is 9.11.3 (as of 2025-09-25).

- The code has been changed (and will probably still be changed) significantly:
    - Much of the code has been [rewritten](https://github.com/spraakbanken/korp-frontend/issues/374).
    - The code is being migrated from the obsolete AngularJS to [Vue.js](https://vuejs.org) (this is still in progress).
    - The code has been modernized in many respects.
    - Dependency on obsolete or no longer maintained technologies and libraries has been (or is being) dropped, for example AngularJS, JQuery and generating HTML from Pug.
    - Most of the code has been converted to TypeScript.

- Corpus configuration has moved to the backend, so most of the configuration will be moved there.
    - However, some JavaScript code will remain in the frontend configuration.
    - Because of this, the backend corpus configurations will need to be functional before the updated frontend can be used.

- Configuration variables should be accessed as `settings["config_var"]` instead of `settings.configVar`.

- The corpus selector has been completely reimplemented.

- Language codes now use ISO 639-2 (three-letter codes) instead of two-letter codes.

- Authentication has been reimplemented apparently with Shibboleth and JWT support.


### Kielipankki Korp frontend

- The current version of the [Kielipankki Korp frontend](https://github.com/CSCfi/Kielipankki-korp-frontend) is based on Språkbanken’s version 9.1.0 (2022-02-02).

- The major changes in Språkbanken’s code mean that most if not all of the Kielipankki modifications will probably need to be reimplemented on top of the new code.

- In particular, the plugin system will need to be completely rethought.
    - How to include HTML, CSS and TypeScript associated with a plugin?
    - Or could we perhaps make do without a plugin system, passing the features currently implemented as plugins to Språkbanken?

- We probably should check if we could adapt Språkbanken’s authentication to the Kielipankki environment.

- Our features are mostly in separate branches, merged to the current `master` branch. Many of them are based on a single base commit in Språkbanken’s code, but some depend on each other.

- Since much of Språkbanken’s code has been refactored or rewritten, simply merging (or rebasing) our existing feature branches to the new code won’t work.
    - The changes could perhaps be rebased interactively (to retain original commit information), but it would in most cases require moving and modifying the changes.
    - In that case, it might also be better to make some changes (such as converting configuration variable access) in a separate commit.
    - Types should be added for TypeScript.

- Some of our modifications have become obsolete or unnecessary by the changes and fixes in Språkbanken’s code.

- Our frontend configuration also contains code that will need to be changed because of changes in Språkbanken's code. At least the following need to be done:
    - `config.js` needs to be replaced with `config.yml`.
    - Extended search components should be defined differently: they should not be in-line in attribute definitions but in `custom/extended.js` and referred to by name in attribute definitions.

- Thus far, little work has been done on porting the features on top of Språkbanken’s current Korp code.


## Features (branches) to be merged

- Feature branches have several different prefixes, which often carry some meaning:
    - `dev-v9-kp-`: Strictly Kielipankki-specific branches. We should find a different way of implementing (maybe as plugins or via configuration), so that these would not be needed.
    - `f-v9-`: These branches may need more work. Some of them may have become obsolete and many features should be discussed with Språkbanken first, as the present approach might not work any more or be the best one.
    - `fix-`: These contain bug fixes, but they may have been fixed at Språkbanken.
    - `t-`: In general, these might be most relevant to Språkbanken and perhaps also easiest to port.
    - `feat-`: Most recent code, on top of relatively up-to-date Språkbanken’s code.

- Plugins are in the Kielipankki-korp-frontend repository as branches `plugins/*`, merged to `plugins/master`.
    - The name of the branch for plugin `a_b_c` is `plugins/a-b-c`.
    - Many plugins could probably be implemented as code modifications depending on configuration, if Språkbanken approves.

- The following subsections list features (branches) in a rough priority order, the most important first.
    - Plugins are listed along with other features, as at least some of them might be implemented as configurable code modifications.
    - The list may lack some features, in particular ones that have no corresponding branch.


### Features in progress

1. (_In progress_) `feat-config-main-menu` (re-implementation of `f-v9-main-menu-include`)

    - Specify the content of the main menu in the configuration.
    - This is waiting for checking if some changes should be made based on @arildm’s modifications to the code for [PR #464](https://github.com/spraakbanken/korp-frontend/pull/464) before creating a PR.


### Required features

The following features are required for Korp to work in the Kielipankki environment.

1. (_To do, Required_) `f-v9-handle-unavail-corpora`

    - Support handling configured but unavailable corpora (configurable behaviour).
    - This requires that the backend `/corpus_info` endpoint recognizes the parameter `report_undefined_corpora`.
    - This is required for Korp to work if the configuration refers to corpora whose data is not available.


### Important features

1. (_To do_) `f-v9-configurable-lemgram-completion`

    - Support configurable lemgram completion, instead of using only Karp.

2. (_To do_) `f-v9-allow-no-preselected-corpora`

    - Allow selecting no corpora initially (configurable).

3. (_To do?_) Plugin `corpus_aliases`

    - Modify the URL (parameter `corpus`), mapping possible corpus id aliases defined in the configuration to actual corpus ids.
    - Hooked to `modifyLocationOnDomReady`.
    - With corpus configurations in the backend, it would probably be logical to define also corpus aliases there. But how?
    - Many PIDs point to Korp URLs with corpus aliases, so this would be needed for them to work.

4. (_To do_) Plugin `shibboleth_auth`

    - Implement authentication and authorization via Shibboleth.
    - Hooked to `beforeLoadApp`, `modifyLocation`, `beforeShowLogin`, `finishLogout`, `filterLoginInfo`, `onAuthRequestDone`, `modifyHeaderController`, `onDomReady`, `filterLoginNeededFor`.
    - This will probably need to be rethought completely, probably modelled after Språkbanken’s authorization code.


### Corpus metadata

1. (_To do_) Plugin `config_augment_info`

    - Augment corpus and folder title and description based on configurable properties in the corpus and folder configuration.
    - Used to support corpus status (e.g. “release candidate”).
    - Hooked to `modifyCorpusConfigs`.

2. (_Not needed?_) Plugin `config_corpus_features`

    - Initialize properties in corpus configurations based on their property `features` and the properties in `settings.corpusFeatures`.
    - Used to add standard sets of attributes (and other properties) to corpus configurations.
    - Hooked to `modifyCorpusConfigs`.
    - This has most likely been made obsolete by moving the corpus configurations to the backend.
        - If desired, a similar mechanism could perhaps be implemented in the backend.

3. (_Not needed?_) Plugin `config_corpusinfo_copier`

    - Copy (extra) corpus information (metadata) in the `info` property of a corpus configuration to top-level properties to propagate the information in a corpus folder to its corpora.
    - Used to copy e.g. PID and licence information and other metadata from a corpus folder to corpora in the folder.
    - Hooked to `modifyCorpusConfigs`.
    - This may be have been made obsolete by moving the corpus configurations to the backend.
        - Alternatively, it would still be possible to implement the property propagation in the frontend.

4. (_To do_) Plugin `config_licence_category`

    - Add properties `licenceType` and `limitedAccess` to corpus configurations based on licence name, and append “[ACA]” or “[RES]” to the title of a restricted corpus.
    - Requires `config_logical_corpora`.
    - Hooked to `modifyCorpusConfigs`, `modifyCorpusConfigsList`, `filterCorpusChooserSingleSelectedCorpusName`.

5. (_To do_) Plugin `config_logical_corpora`

    - Add properties `logicalCorpus` and `corpusType` to corpus configurations and `info.folderType` to corpus folders, based on PID information.
    - `logicalCorpus` is used for showing what corpus a subcorpus is a part of.
    - Corpus and folder type are used to style differently corpus folders with multiple corpora and ones with subcorpora of a single corpus.
    - Hooked to `modifyCorpusConfigs`.

6. (_To do_) Plugin `corpusinfo_formatter`

    - Format (extra) corpus information (metadata) in the corpus information popup and sidebar.
    - Hooked to `formatPopupCorpusInfo`, `formatPopupFolderInfo`, `formatSidebarCorpusInfo`.


### Fixes

1. (_To do_) `fix-corpuschooser-multiple-linked-langs`

    - Fix the corpus chooser to support multiple linked languages in parallel corpora.
    - We should check if the functionality has been implemented at Språkbanken, but at least this has to be rewritten as the corpus chooser has been reimplemented.

2. (_To do?_) `fix-corpuschooser-intermediate`

    - Fix the corpus chooser to mark correctly with folders with both locked and unlocked corpora.
    - This may have become obsolete if Språkbanken have fixed the issue, or at least it probably needs to be rewritten because the corpus chooser has been compeletely reimplemented.

3. (_To do_) `fix-backend-based-kwic-download`

    - Fix the KWIC download that uses the backend CGI script `korp_download.cgi`.
    - Språkbanken has implemented KWIC download in the frontend, so they do not currently use the backend-based approach, and some changes elsewhere had made it unworking.
    - The backend CGI script should be converted to an endpoint plugin for the current Korp backend.

4. (_To do_) `fix-kwic-download`

    - Fixes and speed improvements to the backend-based KWIC download.
    - The code for the backend-based KWIC download will need to be modified also otherwise after porting the backend KWIC download to a backend plugin.

5. (_To do_) `fix-sidebar-dataset-attr-mapping`

    - Map values of attributes with non-array datasets through the dataset mapping to show their values in the sidebar.
    - We should check the current behaviour and perhaps ask if this is the desired behaviour or not.

6. (_To do_) `fix-extended-list-attrs-only-once`

    - Two fixes:
        - List intra-sentence structural attributes only as word attributes in the extended search attribute selector, instead of also as text attributes. We should check if this has been fixed in Språkbanken’s code.
        - Do not duplicate “word” under word attributes in the extended search attribute selector even if “word” is listed in positional attributes (for special features; used in ScotsCorr).

7. (_To do?_) `t-structservice-workaround-empty-objects`

    - Filter out from the result empty _objects_ returned by the backend for corpora with only empty set values.
    - This is probably something that should be fixed in the backend. We should check if this has already been fixed at Språkbanken.


### Styling and localization

1. (_To do_) `f-v9-load-customstyles`

    - Load custom styles (modifications) in the configuration.
        - Make `app/index.js` require (optional) `custom/style_loader.js` that can be used to load styles overriding the default ones or defining ones used by custom code in the configuration, by using Webpack `require`.
    - There may be better ways to implement this kind of functionality, so this could be discussed with Språkbanken.

2. (_To do_) `t-localize-kwic`

    - Allow localizing “KWIC” in the Korp UI.
    - This is a tiny change that will have to be rewritten because Pug is no longer used.

3. (_To do_) `t-remove-fixed-sv`

    - Remove fixed references to Swedish as the default UI language, and allow configuring the locales used by different UI languages.
    - We should check if this is needed any more.

4. (_To do_) `fix-empty-translation`

    - Fix to allow empty string as a translation in `jquery.localize.js` (which still seems to be in use).

5. (_To do_) `f-v9-merge-transl-files`

    - A Webpack configuration modification to merge `locale-*.json` translation files from configuration and plugins, to allow overriding some translations locally.
    -  There may be better ways to do this; maybe ask in a GitHub discussion?

6. (_To do_) `t-default-transl-langs`

    - Configure languages to fall back to if a translation is not found for a UI item or attribute value.
    - We should check how this currently works in Språkbanken’s Korp.

7. (_To do_) `t-localize-support-within-postposition`

    - Support adding a postposition after the “within” selection list.
    - A tiny change that will have to be partly rewritten because Pug is no longer used.

8. (_To do_) `t-reduce-attr-select-width-in-stylesheet`

    - Move the width of the statistics attribute selection list to the stylesheet instead of having it fixed in the Pug/HTML code.

9. (_To do_) Plugin `about_modifier`

    - Specify modifications to the “About Korp” modal in the configuration.
    - Used to add Kielipankki-specific information to the “About Korp” modal.
    - Hooked to `filterModalParams`.


### Configuration additions

1. (_To do_) `t-config-attr-sidebarHideLabel`

    - Support attribute property `sidebarHideLabel` to hide a label in the sidebar.
    - At least the name of the property should be converted to `sidebar_hide_label`.

2. (_To do_) `sidebar-mod-empty-values`

    - Support attribute property `emptyValue` to specify an attribute-specific empty value.

3. (_To do_) `t-settings-SimpleSearchGetLemgramCQP`

    - Support a configurable way to construct lemgrams in the simple search, instead of using Språkbanken’s default.
    - This probably requires changes because of changes in the configuration system: we should find out a where the function for constructing lemgrams should be defined.

4. (_To do_) `t-sidebar-video-configurable-size`

    - Allow configuring the sidebar video size, instead of using `100%`.

5. (_To do?_) Plugin `config_sidebar_order`

    - Initialize the property `order` of all attributes of all corpora based on global and corpus-specific attribute list order properties.
    - Hooked to `modifyCorpusConfigs`.
    - It might be good to try to use the `order` property natively supported by Korp.


### Nice-to-have features

1. (_To do_) `t-mode-switch-restore-params`

    - Support saving and restoring hash parameters when switching modes in Korp (configurable).

2. (_To do_) Plugin `corpuschooser_item_formatter`

    - Format corpus and folder titles in the corpus chooser according to the type of the corpus or folder; for example, to differentiate a folder with multiple corpora from one with multiple subcorpora of a single corpus.
    - Requires `config_logical_corpora`.
    - Hooked to `formatPopupFolderTitle`, `formatCorpusChooserCorpusTitle`, `filterCorpusChooserSingleSelectedCorpusName`.

3. (_To do_) Plugin `corpuschooser_prompt_empty`

    - Add a prompt (“Select corpora”) to the top frame of the corpus chooser if no corpora are selected.
    - This is accompanied with a style sheet and translations.
    - Hooked to `onCorpusChooserChange`.

4. (_To do?_) Plugin `config_url_opts`

    - Add a `pattern` property to attribute configurations with the appropriate `urlOpts`, for rendering a link without having to modify the sidebar code.
    - Hooked to `modifyCorpusConfigs`.
    - This could perhaps be incorporated in the sidebar code.

5. (_To do_) Plugin `news_banner`

    - Implement a closeable news banner for important news, typically at the very top of the Korp window.
    - Note that unlike the other plugins, this is an AngularJS module.

6. (_To do_) Plugin `sidebar_link_section`

    - Initialize property `linkAttributes` in corpus configurations and render the link section in the sidebar.
    - Hooked to `modifyCorpusConfigs`, `modifySidebarContent`.


### Minor features

1. (_To do_) `t-stats_cqp-pass-attribute-name`

    - Pass the attribute name to a `stats_cqp` function to allow the same custom function to be used for different attributes.
    - This is used in overriding the default, Språkbanken-specific behaviour for attributes `lemma` and `sense` with a single function, instead of two identical functions with different names for the different attributes.

2. (_To do_) `t-tokens-in-custom-attr-patterns`

    - Allow referring to all tokens in the hit in custom attribute patterns.
    - This is used for some attributes of some corpora, at least for the NLF links in KLK.

3. (_To do_) `t-calc-map-center-dynamically`

    - Calculate the map centre coordinates dynamically based on the points on the map.

4. (_To do?_) `t-settings-isKorpLabsURL`

    - Specify a function in the configuration to test whether using the “Korp Labs” version of Korp (a test version) or not.
    - Is this still needed?

5. (_To do_) `dev-v9-kp-mods`

    - This branch currently only disables GitHub workflow “Korp with SB config”, which requires Språkbankens configuration.
    -  It would be better if we could make do without this, but how?


### Optimization

1. (_To do?_) `t-faster-attribute-mapping`

    - Speed up some functions used in the corpus selector.
    - We should check if this is still relevant.


### Features used for only a couple of corpora

1. (_To do?_) `t-copy-markup-from-config`

    - A Webpack configuration change to copy markup files from the configuration directory.
    - Markup files in the configuration are used for Kielipankki information in the “about Korp” modal, a list of signums in the DMA corpus and a video page in Eduskunta.
    - This might be obsolete, or at least we should discuss how to implement it.

2. (_To do_) `t-parallel-corpora-without-startlang`

    - Do not require that all parallel corpora have at least one common language.
    - This is needed for some of the parallel Uralic corpora that have no Finnish part.

3. (_To do_) `t-scotscorr-mods`

    - Add plugin hook points to be used in plugin `cqp_between_tokens`, and copy files in `corpus_info/` of the configuration to the pack.
    - We should ask what would be a good way to provide extra corpus information in the configuration.

4. (_To do_) Plugin `cqp_between_tokens`

    - Handle the `ignoreBetweenTokensCQP` property of corpus configurations: specify a CQP expression to insert between tokens in the extended search, effectively ignoring tokens matching it between tokens when searching.
    - Hooked to `onCorpusListingConstructed`, `onCorpusListingSelect`, `onCorpusChooserChange`, `filterExpandedCQP`, `filterExtendedCQP`.
    - This is used only for a handful of corpora, at least LA-murre and ScotsCorr.


### Plugin features

1. (_To do_) `f-v9-plugin-facility`

    - A plugin facility for the Korp frontend.
    - In addition to `plugins.js`, the changes include hook points in many parts of the code that have probably been refactored.
    - Also the Webpack configuration contains code for discovering plugins.
    - Some hook points may have become obsolete.
    - This incorporates `f-v9-merge-transl-files` (see the previous item) and `f-v9-pug-multiple-paths-plugin` (see the next item), so some major changes are likely to be required for the plugins to work as currently.
    - We should discuss with Språkbanken what would be a good way to implement plugins, in particular ones that may be accompanied with stylesheets and translations of their own.
        - An old proposal of the plugin facility is [in this GitHub discussion](https://github.com/spraakbanken/korp-frontend/discussions/278#discussion-4492335). However, no-one has commented on it.

2. (_To do?_) `t-extendedsearch-pass-updateExtendedCQP-to-plugins`

    - Pass `updateExtendedCQP` to plugins.
    - This is specific to the plugin facility that needs to be rethought.


### Features apparently not currently used

1. (_To do_) `f-v9-grouped-select`

    - Add a `datasetSelectController` with value grouping to the extended search.
    - This is apparently currently not used but could be useful for some attributes.

2. (_Not used_) Plugin `config_corpus_settings_modifier`

    - Allow (arbitrary) corpus and corpus folder modifications to be defined in the configuration.
    - This would appear not to be used in practice.
    - Hooked to `modifyCorpusConfigs`.


### Already implemented, obsolete or not needed

The following features have already been implemented or are obsolete or not needed because of fixes and other changes in Språkbanken’s Korp.

1. (_Done_) `dev-v9-kp-ui-style`

    - Add Kielipankki logo images.
    - This has been superseded by a feature to specify logos in the configuration, already incorporated in Språkbanken’s code ([PR #464](https://github.com/spraakbanken/korp-frontend/pull/464)).

2. (_Obsolete_) `f-v9-pug-multiple-paths-plugin`

    - As Pug is no longer used as the source format for `index.html`, we should find another way to add a news banner to the top of the page, unless Språkbanken would also be interested in supporting such a banner.
    - We should probably ask in a GitHub discussion what would be a good way to do that.
    - (This has also been used for overriding the main menu but that is now being implemented differently; see `feat-config-main-menu` above.)

3. (_Not needed_) `f-v9-generate-ui-lang-menu`

    - Specify UI languages in the configuration instead of editing `index.pug`.
    - This is most probably obsolete, as similar functionality has been implemented by Språkbanken.

4. (_Not needed_) `fix-require-geo-map-attr-name`

    - Fix to actually require `geo` in the names of map attributes.
    - This has been fixed at Språkbanken, so this is obsolete.

5. (_Not needed_) `t-settings-logoKorpVersion`

    - Allow specifying in the configuration the version number shown with the Korp logo.
    - This is probably no longer needed as Språkbanken’s current Korp does not show the version number with the logo.

6. (_Not needed_) `f-v9-corpusfolder-extra-nonfolder-props`

    - Specify a list of property names in a corpus folder that do not designate a subfolder.
    - This has been obsoleted by changes in the corpus configuration format.


### Features not yet ported to Kielipankki Korp frontend 9

- Some features in [Kielipankki Korp 5](https://korp.csc.fi/korp-old) have not yet been (and will not be any more) ported to Kielipankki Korp frontend 9.
    - These features are in most cases _not_ in separate branches, so the relevant changes should be extracted based on commit information and diffs.
    - At least some of them could or should perhaps be implemented as plugins.

- Unported features include at least the following.

1. Restricted corpora modal

    - When the user tries to access a restricted corpus, a modal dialogue opens informing them of that and offering login.

2. Support a “prequery” in the simple search

    - Search only within structures (texts, paragraphs or sentences) containing the given word forms or lemmas.
    - This should perhaps be implemented as a plugin or at least be configurable.

3. Fix or augment statistics stringify (?)

    - Find out more about this!


## Frontend configuration

- Frontend configuration is in the Kielipankki-korp-frontend repository as `config/master`, with test instances as `config/*`.

- Some of the JavaScript code that has been in the mode files need to be moved to `custom` and referenced by name from the corpus configuration in the backend.
    - Some custom code may not have been ported even to Korp 9.1.0 yet.

- Configuration variables should be changed from camelCase to snake_case.

- The Kielipankki Korp frontend configuration also includes a number of (S)CSS style modifications or definitions in [`app/styles`](https://github.com/CSCfi/Kielipankki-korp-frontend/tree/config/master/app/styles).
    - For example, the sidebar and newsdesk styles are modified, and the ScotsCorr word list styles are defined.
    - These are loaded by `app/custom/style_loader.js`.
