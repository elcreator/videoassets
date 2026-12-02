# aEvoAST: coverage of the recorded clips

The source is the plugin's `README.md` and its five artisan commands (`src/Commands/*.php`). aEvoAST has no manager UI.

Environment: Evolution CMS 3.5.12 (its `version.php` reports **3.5.11**), PHP 8.4, sqlite, in Docker. **No Ollama** on the host or in the container, so every clip uses the keyword path (`--no-embeddings`, `--mode=lexical`, or hybrid falling back to keywords). The only vectors come from the published `index-3.5.12` release (bge-m3), downloaded with `ast:pull` in clips 15, 16 and 18.

## Commands and options

| Feature | Clip |
|---|---|
| `ast:status`: embedder, discovered sources, cache, merged index | 01 (empty), 04 (after merge), 10 (docs source), 15 (bge-m3 model line) |
| `ast:parse` (all sources) | 02 |
| `ast:parse --no-embeddings` | 02, 03, 09, 12 |
| `ast:parse` without Ollama → "ollama embedder is not available … Continuing without embeddings" | 17 |
| `ast:parse --layer=local` | 03, 12, 17 |
| `ast:parse --force` | 03, 12 |
| `ast:parse --source=` (unknown source error) | 17 |
| `ast:parse --path= --layer=docs --name= --lang=` | 09 |
| `ast:parse --format=json` | 12 |
| `ast:parse --format=csv` | not recorded separately: the same option as json, which clip 12 shows |
| "cached" sources skipped on re-parse | 03 |
| `ast:merge` | 04, 09 |
| `ast:merge --active-only`, `--output=` | 04 |
| `ast:merge --format=json` | 12 |
| `ast:merge` before any parse → "Cache directory not found" | 17 |
| `ast:search "<question>"` (hybrid default) | 08, 09, 16 |
| `ast:search --mode=lexical` | 05, 18 |
| `ast:search --mode=vector` (refused without Ollama / on a keyword-only index) | 16, 18 |
| `ast:search` hybrid → "Falling back to keyword search." | 16 |
| `ast:search --top=` | 05, 06, 07, 08, 09, 11, 13, 16 |
| `ast:search --layer=core\|extra\|local\|docs` | 06 (local, extra), 03 (local), 11 (docs), 13, 16 (core) |
| `ast:search --source=` | 07 |
| `ast:search --lang=en` | 11 |
| `ast:search --include-overridden` | 08 |
| `ast:search --format=json` | 12 |
| `ast:search --input=` | 18 |
| Two result lists, Code and Documentation | 09 |
| `in RU` marker on non-English documentation | 11 |
| `ast:pull` (version auto-detected; no release for it) | 14 |
| `ast:pull --tag=` | 15 |
| `ast:pull --merge` | 15 |
| `ast:pull --no-docs`, `--source=` | 15 |
| `ast:pull --docs=en,ru` | 15 (ru is not in the release, so it is skipped without a message) |
| "already up to date" on a repeat pull (only changed files are downloaded) | 15 |
| SHA-256 / manifest check before install | 15 (a successful verified install; see below for the failure case) |
| `ast:pull` refusing a release built with another model ("Nothing in this release fits your setup") | 18 |
| `ast:parse --source=<valid name>` | not recorded separately: it picks from the same source list as `--layer` (03) and `ast:search --source=` (07) |
| `pulled.json` (record of what `ast:pull` installed) | not shown on screen: it is written next to the pulled files in clip 15 |

## README sections

| Section | Clip |
|---|---|
| Quick start: install, (Ollama), get the index, ask | 02, 04, 05, 14, 15. Installing with composer is not shown: the stack builds the site with the plugin already installed |
| Reading the results (method, `[layer:source]`, scores, file, "results are suggestions") | 05 |
| Add the documentation (`--path` way) | 09 |
| Add the documentation (`docs_paths` in `config/aevoast.php`) | 10 |
| Heads-up: `en/` is partly Russian, `--lang=en` | 11 |
| Keep it up to date: changed own code → `ast:parse --layer=local` + merge | 03 (needs `--force`, see bugs) |
| Keep it up to date: updated core / extras / switched model | not recorded: needs a second CMS version or a second model. The behaviour underneath is shown: cache reuse (03) and the model check (18) |
| Download instead of building (`ast:pull`) | 14, 15 |
| Using it with an AI assistant: copy-paste, a terminal assistant reading CLAUDE.md/AGENTS.md, `merged.symbols.json` | 13 |
| No Ollama: keyword search only | 02, 05, 16 (shown throughout) |
| Layers and override tracking (local > extra > core, `overridden`) | 04 (count), 08 |
| Output files (`core/storage/ast-cache`, `core/.ast`) | 02, 04, 13 |
| The index file (`.bin`), `--format=json` to look inside | 02, 12 |
| Configuration (`config/aevoast.php`): `docs_paths`, `ollama.model` | 10, 18 |
| Publishing the config (`vendor:publish --provider=...`) | not shown: the stack's build ran it (that is why `config/aevoast.php` exists in clips 10 and 18) |
| Other config keys: `chunk_by`, `search.vector_weight`/`lexical_weight`, `auto_extras`/`extra_vendors`, `local_paths`, `output.path`/`format`, `cache_path`, `batch_size` | not recorded: each only changes defaults that the clips already show. The weights only matter when vectors are searched, which needs Ollama |
| Evolution 3.5 caches its configuration, so `php artisan cache:clear-full` is needed after editing `config/aevoast.php` | 10, 18 (an Evolution behaviour, not something the plugin README mentions) |
| Privacy (`AST_ALLOW_REMOTE_LOCAL`) | not recorded: only applies to a remote embedder, which needs an external API endpoint/key |

## Common problems table

| Message | Clip |
|---|---|
| `No sources found` | not recorded: the CMS always has a core source, so the message would only appear with a deliberately broken config |
| `ollama embedder is not available` | 17 (parse), 01 (status), 16 (search) |
| `The index was built with X but the configured embedder is Y` | 18 |
| `Embeddings file not found` | 17 |
| `There is no published index for index-...` | 14 |
| `... does not match its checksum: not installed` | not recorded: needs a tampered or damaged release download |
| `Corrupt index ...` | 18 |
| `GitHub refused the request ... rate limit` | not recorded: needs the GitHub API rate limit to be used up |
| Results look unrelated → rephrase | not recorded as a separate message: it is advice, not an error. Clip 05's caption says the same |
| Out of memory → `memory_limit`, `--source=` | not recorded: the demo site is small |

## Not recordable here, and why

- **Vector / hybrid search with Ollama, the `nomic-embed-text` alternative, and the OpenAI-compatible embedder (`AST_EMBEDDER=openai`)**: there is no Ollama on this host, and a remote embedder needs an external API key, which the rules do not allow. The clips show how the plugin behaves without an embedder.
- **`eval/run.php` (measuring quality)** and **`bin/build-release.php` / the publish-index workflow (maintainers)**: both need Ollama with bge-m3, and publishing needs write access to the GitHub repository.
- **`AST_PULL_TOKEN` / `AST_PULL_REPO` / `AST_PULL_API`**: a token would be a secret. A private mirror was not built.
