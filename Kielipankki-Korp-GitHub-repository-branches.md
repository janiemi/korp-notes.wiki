# Kielipankki Korp GitHub repository branches

To keep the number of Korp-related GitHub repositories at the minimum (two), the Kielipankki Korp GitHub repositories for the backend and frontend contain several independent branches for the main code, configuration and plugins. (Språkbanken use separate repositories for configurations, for example.)


## Backend

The [Kielipankki-korp-backend repository](https://github.com/CSCfi/Kielipankki-korp-backend/) has (or will have) the following branches and branch groups:

- `master`: main
- `dev`: development
- `master-v2.8`: the old Korp backend version used in Kielipankki that still contains some features missing from `master`
- `f-*`, `t-*`, `fix-*`: feature or topic and bugfix branches for individual features and bugfixes, eventually to be passed to Språkbanken via pull requests
- `authserver/master`: authentication server main branch
- `plugins/*`: individual backend plugins
- `plugins/master`: a merge of the individual plugins (`plugins/dev` can also be used first)
- `utils/convert-corpus-configs`: a script to convert frontend corpus configurations to the backend YAML format
- `sb/master`, `sb/dev`: mirror Språkbankens `master` and `dev`
- `corpusconfig/master`: YAML corpus configurations (does not exist yet; the prefix `corpusconfig/` is tentative)
- `corpusconfig/*`: YAML corpus configurations for test instances, later to be merged to `corpusconfig/master` (do not exist yet)


## Frontend

The [Kielipankki-korp-frontend repository](https://github.com/CSCfi/Kielipankki-korp-frontend/) has the following branches and branch groups:

- `master`: main
- `dev`: development
- `master-v5`: the old Korp frontend version used in Kielipankki that still contains some features missing from `master`
- `f-*`, `t-*`, `fix-*`: feature or topic and bugfix branches for individual features and bugfixes, eventually to be passed to Språkbanken via pull requests
- `config/master`: frontend (corpus) configuration in production
- `config/*`: frontend (corpus) configuration for individual corpora in testing, before merging to `config/master`
- `news/master`: news items shown on the Korp newsdesk (and a script for compiling them to JSON)
- `plugins/*`: individual frontend plugins
- `plugins/master`: a merge of the individual plugins (`plugins/dev` can also be used first)
- `sb/master`, `sb/dev`: mirror Språkbankens `master` and `dev`

Note that even though corpus configurations will be moved to the backend, some configuration will be needed for the frontend, too, so some `config/*` branches will remain in the frontend.
