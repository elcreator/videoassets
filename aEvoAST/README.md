# aEvoAST in action

Recorded in a real Evolution CMS 3.5.12 (Docker, PHP 8.4, sqlite) with aEvoAST installed, driving the `ast:*` artisan commands in a web terminal. This machine has **no Ollama**, so the clips use the documented keyword path (`ast:parse --no-embeddings`, `--mode=lexical`). The demo site has three classes of its own (a cart snippet, an order plugin, a sales module), a patched copy of core `Mail::Send()` in `core/custom`, and one real extra from packagist (`evolution-cms-extras/doclister`). The documentation layer is a clone of [evolution-cms/docs](https://github.com/evolution-cms/docs).

### 1. Status before anything is indexed
`ast:status` shows the embedder (no Ollama here), the sources it found (core, the DocLister extra, your own code) and that nothing is indexed yet.

[![Status before anything is indexed](01-status.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/01-status.mp4)

### 2. Parse the project into a keyword-only index
`ast:parse --no-embeddings` reads core, extras and your own code into symbol maps and keyword-only chunk files in `core/storage/ast-cache`.

[![Parse the project into a keyword-only index](02-parse-keyword-only.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/02-parse-keyword-only.mp4)

### 3. Re-index only your own code (--layer=local)
After you add a snippet class, `ast:parse --layer=local` re-reads only your code (it needs `--force` here, a known issue), and after a merge the new method is searchable.

[![Re-index only your own code (--layer=local)](03-parse-local-layer.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/03-parse-local-layer.mp4)

### 4. Merge everything into one project index
`ast:merge` builds the project index in `core/.ast/`, counts the chunks your code overrides, and `--active-only --output=` writes a copy that keeps only the winners.

[![Merge everything into one project index](04-merge.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/04-merge.mp4)

### 5. Search in plain English and read the results
`ast:search "run a snippet by name from PHP"` finds `Core::runSnippet`, and the captions explain the signature, the `[layer:source]` tag, the score and the file.

[![Search in plain English and read the results](05-search-and-read-results.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/05-search-and-read-results.mp4)

### 6. Limit results with --top and --layer
`--top` sets how many results you get, and `--layer=local` or `--layer=extra` limits the search to your own code or to installed extras.

[![Limit results with --top and --layer](06-search-top-and-layer.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/06-search-top-and-layer.mp4)

### 7. Search one source with --source
`--source=` limits the search to one source, such as your snippets folder or the DocLister package.

[![Search one source with --source](07-search-source.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/07-search-source.mp4)

### 8. See what you override with --include-overridden
Your patched copy of `Mail::Send()` replaces core's in the results, and `--include-overridden` shows the core original marked `[OVERRIDDEN]`.

[![See what you override with --include-overridden](08-overrides.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/08-overrides.mp4)

### 9. Add the documentation layer
`ast:parse --path=… --layer=docs --name=evo-docs --lang=en` adds 2,084 sections of the Evolution CMS docs, and results then come as separate Code and Documentation lists.

[![Add the documentation layer](09-docs-layer.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/09-docs-layer.mp4)

### 10. Configure the docs once with docs_paths
After you list the docs in `docs_paths` in `config/aevoast.php` and clear Evolution's config cache, `ast:status` shows `evo-docs` as a docs source.

[![Configure the docs once with docs_paths](10-docs-config.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/10-docs-config.mp4)

### 11. Filter documentation by language with --lang
About half of the `en/` docs folder is still in Russian, so those sections are marked `in RU`, and `--lang=en` keeps only the English ones.

[![Filter documentation by language with --lang](11-search-lang.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/11-search-lang.mp4)

### 12. Look inside with --format=json
`--format=json` writes a chunk file you can read, and `ast:merge` and `ast:search` work with that format too.

[![Look inside with --format=json](12-format-json.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/12-format-json.mp4)

### 13. Use it with an AI assistant
For AI assistants: the `merged.symbols.json` API map, a `CLAUDE.md`/`AGENTS.md` rule that has a terminal assistant look methods up, and search results you can copy and paste into a question.

[![Use it with an AI assistant](13-symbols-for-ai.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/13-symbols-for-ai.mp4)

### 14. ast:pull when there is no index for your version
This 3.5.12 tree reports version 3.5.11, so `ast:pull` finds no `index-3.5.11` release and says so, listing the releases that do exist.

[![ast:pull when there is no index for your version](14-pull-no-index.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/14-pull-no-index.mp4)

### 15. ast:pull a neighbouring release (--tag, --merge)
`ast:pull --tag=index-3.5.12 --merge` downloads and verifies a neighbouring release, and `--no-docs`, `--source=` and `--docs=` choose what to take without downloading unchanged files again.

[![ast:pull a neighbouring release (--tag, --merge)](15-pull-tag-and-merge.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/15-pull-tag-and-merge.mp4)

### 16. Search modes without Ollama
Without Ollama, the default hybrid mode falls back to keyword search, while `--mode=vector` refuses to run.

[![Search modes without Ollama](16-search-modes.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/16-search-modes.mp4)

### 17. Common messages before anything is indexed
The messages you get before anything is indexed: searching before a merge, merging before a parse, an unknown `--source`, and parsing without Ollama.

[![Common messages before anything is indexed](17-errors-before-index.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/17-errors-before-index.mp4)

### 18. Common messages about the index itself
The messages about the index itself: a wrong `--mode`, vector search on a keyword-only index, an index or published release built with another model, and a corrupt file.

[![Common messages about the index itself](18-errors-index.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aEvoAST/18-errors-index.mp4)

## Screenshots

![ast:status before anything is indexed](screenshots/01-status-before-parse.png)

![ast:parse --no-embeddings reading core, the DocLister extra and local code](screenshots/02-parse-keyword-only.png)

![ast:merge: one project index, overrides counted](screenshots/03-merge.png)

![ast:search finds Core::runSnippet from a plain-English question](screenshots/04-search-run-snippet.png)

![--include-overridden: core Mail::Send() marked OVERRIDDEN next to the local patch](screenshots/05-search-include-overridden.png)

![Code and Documentation result lists](screenshots/06-search-code-and-docs.png)

![--lang=en keeps English documentation only](screenshots/07-search-lang-en.png)

![ast:pull reporting that no index exists for this version](screenshots/08-pull-no-published-index.png)

![A cut-off index file refused as corrupt](screenshots/09-error-corrupt-index.png)
