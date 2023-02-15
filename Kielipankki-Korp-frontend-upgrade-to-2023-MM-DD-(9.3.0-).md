# Kielipankki Korp frontend upgrade 2022-02-02 (9.1.0) -> 2023-MM-DD (9.3.0): notes and tasks


## General

-   Goal: Merge our additions or modifications feature by feature and create pull requests.
-   Our features are in separate branches, merged to the current master branch. Many of them are based on a single base commit in Språkbanken’s code, but some depend on each other
-   Språkbanken’s code has been refactored at places, so simply merging our existing feature branches to the new code most likely won’t work in general.
-   Some of our modifications may have become obsolete or unnecessary by the changes and fixes in Språkbanken’s code.


## Major changes

-   Corpus configuration has moved to the backend, so most of the configuration will be moved there.
    -   However, some JavaScript code will remain in the frontend configuration.
    -   Because of this, the backend corpus configurations will need to be functional before the updated frontend can be used.
-   Configuration variables should be accessed as `settings["config_var"]`, not `settings.configVar` as previously.


## Features (branches) to be merged

1.  `dev-v9-kp-mods`

2.  `dev-v9-kp-ui-style`

3.  `f-v9-allow-no-preselected-corpora`

4.  `f-v9-configurable-lemgram-completion`

5.  `f-v9-corpusfolder-extra-nonfolder-props`

6.  `f-v9-generate-ui-lang-menu`

7.  `f-v9-grouped-select`

8.  `f-v9-handle-unavail-corpora`

9.  `f-v9-load-customstyles`

10. `f-v9-main-menu-include`

    -   This will need to be implemented differently, as Pug is no longer used as the source format for `index.html`.

11. `f-v9-merge-transl-files`

12. `f-v9-plugin-facility`

13. `f-v9-pug-multiple-paths-plugin`

    -   It seems that as of 2023-02-08, Pug is no longer used as the source format for `index.html`, so this is apparently no longer relevant.
    -   We should then find another way to override e.g. the main menu without having having to modify the main code for that.

14. `fix-backend-based-kwic-download`

15. `fix-corpuschooser-intermediate`

16. `fix-corpuschooser-multiple-linked-langs`

17. `fix-require-geo-map-attr-name`

18. `fix-sidebar-dataset-attr-mapping`

19. `t-calc-map-center-dynamically`

20. `t-config-attr-sidebarHideLabel`

21. `t-copy-markup-from-config`

22. `t-default-transl-langs`

23. `t-faster-attribute-mapping`

24. `t-localize-kwic`

25. `t-localize-support-within-postposition`

26. `t-mode-switch-restore-params`

27. `t-reduce-attr-select-width-in-stylesheet`

28. `t-remove-fixed-sv`

29. `t-settings-SimpleSearchGetLemgramCQP`

30. `t-settings-isKorpLabsURL`

31. `t-settings-logoKorpVersion`

32. `t-sidebar-video-configurable-size`

33. `t-stats_cqp-pass-attribute-name`

34. `t-tokens-in-custom-attr-patterns`


## Features not yet ported to Korp frontend 9 (by branch)


## Plugins

1.  General

    -   Plugins are in the Kielipankki-korp-frontend repository as branches `plugins/*`, merged to `plugins/master`.

2.  `about_modifier`

3.  `config_augment_info`

4.  `config_corpus_features`

5.  `config_corpusinfo_copier`

6.  `config_corpus_settings_modifier`

7.  `config_licence_category`

8.  `config_logical_corpora`

9.  `config_sidebar_order`

10. `config_url_opts`

11. `corpus_aliases`

12. `corpuschooser_item_formatter`

13. `corpuschooser_prompt_empty`

14. `corpusinfo_formatter`

15. `news_banner`

16. `shibboleth_auth`

17. `sidebar_link_section`


## Frontend configuration

-   Frontend configuration is in the Kielipankki-korp-frontend repository as `config/master`, with test instances as `config/*`.
-   Some of the JavaScript code that has been in the mode files need to be moved to `custom` and referenced by name from the corpus configuration in the backend.
    -   Some custom code has not been ported even to Korp 9.1.0 yet (e.g. ScotsCorr).
-   Configuration variables should be changed from camelCase to snake_case.