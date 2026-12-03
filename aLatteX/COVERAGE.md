# aLatteX: coverage of the recordings

Every feature in the plugin's `README.md`, `docs/*.md`, manager UI and artisan commands, mapped to the clip that shows it. Where a feature has no clip, the reason is given. Everything was recorded on Evolution CMS 3.5.12 (PHP 8.4, sqlite) in Docker, using the plugin's own demo set.

## Setup and commands

| Feature | Where it is shown |
|---|---|
| `php artisan alattex:demo:install` (`--force`), with its summary and chunk-processor reminder | [01](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/01-install-demo.mp4) |
| Demo set filed under one "aLatteX demo" category and the `/alattex-demo` subtree | [01](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/01-install-demo.mp4) |
| `php artisan alattex:demo:remove` (`--force`) | [28](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/28-remove-demo.mp4) |
| Selecting **aLatteX** as the *Chunks processing class* in System Settings > Site | [02](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/02-enable-parser.mp4), screenshot 01 |
| A Latte page before and after the parser is enabled | [02](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/02-enable-parser.mp4) |
| `composer demo:install` / `composer demo:remove` | Not recorded. These are Composer wrappers that run the same artisan commands shown in 01 and 28. |
| Installing with `php artisan package:installrequire elcreator/alattex` | Not recorded. The Docker stack installs the package the same way while it builds. Watching Composer run adds nothing. |

## Templates in the database and in files

| Feature | Where it is shown |
|---|---|
| A database template written in the manager, with Latte and EVO tags side by side | [03](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/03-db-template-latte-evo.mp4) |
| A resource using that template: Latte renders first, then the CMS resolves `[*content*]`, `[(site_name)]`, `{{chunk}}`, `[!snippet!]` | [04](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/04-db-template-page.mp4), screenshot 05 |
| The *Template code* switch: *Automatic* / *In the database* / *In a file* | [05](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/05-template-code-switch.mp4) |
| **Latte (.latte)** added to the file-engine dropdown | [05](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/05-template-code-switch.mp4), [06](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/06-file-template.mp4), screenshot 03 |
| *In a file* + Latte writes `views/<alias>.latte`, shown on disk and rendered | [06](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/06-file-template.mp4) |
| *Automatic*: the file is used when it matches the alias. The demo templates use this setting | [05](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/05-template-code-switch.mp4), [07](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/07-layouts-extends.mp4) |
| Compiled cache keyed by the template content: an edit is live on the next request | [21](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/21-template-cache-refresh.mp4) |
| EVO page cache (`[[cacheable]]` and `[!uncached!]`) working on top of Latte | [22](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/22-cacheable-snippets.mp4) |
| `'evo_tags' => false` in `core/custom/config/alattex.php` for pure-Latte files | [27](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/27-evo-tags-config.mp4) |
| A file template gets no page cache | Not shown on its own. It is an absence (nothing is written to the page cache), so there is nothing to see. |
| On cores older than 3.5.9 a matching `views/<alias>.latte` still renders without the UI | Not recorded. The brief targets 3.5.12, which has the UI. |

## Layouts and partials

| Feature | Where it is shown |
|---|---|
| `{extends 'base.latte'}` from a database template | [07](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/07-layouts-extends.mp4), [15](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/15-page-extends-page.mp4) |
| Three levels: `base.latte`, then `base-article.latte`, then the record, with `{include parent}` | [07](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/07-layouts-extends.mp4), [16](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/16-page-extends-article.mp4) |
| `{layout}` | Not recorded separately. In Latte it means the same as `{extends}`, and the demo uses `{extends}`. |
| `{include 'chunk:Name', arg: ...}`: a chunk compiled as Latte with native arguments | [08](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/08-chunk-partials.mp4), [11](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/11-page-basics.mp4), [16](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/16-page-extends-article.mp4) |
| A plain `{{chunk}}` keeps EVO behaviour, so Latte inside it stays literal | [08](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/08-chunk-partials.mp4), [13](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/13-page-chunks-snippets.mp4) |
| `{define}` / `{include}` blocks inside one template | [10](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/10-page-home.mp4), [11](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/11-page-basics.mp4) |
| Directory and traversal names in `{include}` are rejected | Not recorded. It is an error-path safeguard, and the demo has no page for it. |
| A non-selectable file template with alias `base` used as a CMS-managed layout | Not recorded. The demo keeps its layouts as plain `views/*.latte` files (see `docs/demo.md`). |

## EVO syntax and helpers

| Feature | Where it is shown |
|---|---|
| All six EVO tag forms passed through a Latte template | [12](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/12-page-evo-syntax.mp4) |
| Snippet parameters whose values are EVO tags, and nested snippet calls | [12](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/12-page-evo-syntax.mp4) |
| `evoChunk()`, `evoSnippet()`, `evoUncachedSnippet()`, `evoTv()`, `evoSetting()`, `evoPlaceholder()` | [09](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/09-evo-helper-functions.mp4), [12](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/12-page-evo-syntax.mp4) |
| The content field is parsed after Latte, so only EVO tags run there | [10](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/10-page-home.mp4), [13](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/13-page-chunks-snippets.mp4), [17](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/17-page-fields-tvs.mp4) |
| Snippets returning arrays to Latte; rendering a chunk through aLatteX from a snippet | [13](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/13-page-chunks-snippets.mp4) |
| Document fields as top-level variables, TVs (text, multi-value, image), `$documentObject`, `$evo` | [17](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/17-page-fields-tvs.mp4) |
| Eloquent and Laravel services called from a template | Not recorded separately. `$evo` (the core object) is shown in 17. The docs present direct Eloquent calls as possible but not recommended, and the demo has no page for them. |

## Latte features

| Feature | Where it is shown |
|---|---|
| Printing, filters, escaping, branching, loops, `n:attributes`, blocks, `{capture}`, `{spaceless}`, `{do}`, `{while}` | [11](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/11-page-basics.mp4), screenshot 06 |
| `{l}`/`{r}`, `{syntax off}`, `n:syntax="off"`, escaping contexts, `|noescape` | [14](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/14-page-raw-output.mp4) |
| Showing an EVO tag as text with HTML entities; brackets that only look like EVO tags | [14](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/14-page-raw-output.mp4) |
| Features listed as unavailable (`{sandbox}`, `{syntax double}`, `{cache}`, `|webalize`, ...) | Not recorded. These are documented limitations, so there is nothing that works to show. |

## Manager editor

| Feature | Where it is shown |
|---|---|
| Latte highlighting in the template editor (tags, `{$vars}`, filters, `n:attributes`, comments), layered on the EVO overlay | [18](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/18-editor-highlighting.mp4), screenshot 02 |
| Highlighting in a template kept in a file | [06](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/06-file-template.mp4), [19](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/19-editor-completion.mp4), screenshot 03 |
| Resource editor highlights EVO tags only | [20](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/20-resource-editor-evo-only.mp4) |
| Completion: `|` offers Latte's filters, narrowed as you type, Enter inserts | [19](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/19-editor-completion.mp4), screenshot 04 |
| Completion: `{` (tags and functions), `{$` (variables), `n:` (attributes) | **Blocked by a plugin bug, not recorded.** On 3.5.12 (and 3.6.x) the core's `manager/media/script/element-name-helper.js` change handler runs first and opens an empty `showHint` on `{` and on letters. aLatteX's handler (`src/TemplateEditor.php`, about lines 689-704) returns early while `completionActive` is set, so its list never opens. `n:` is blocked the same way, by aLatteX's own empty completion on `n`. A diagnostic run that moved aLatteX's handler first produced 64 tag items for `{` and 38 for `{$`. |

## Debugging and errors

| Feature | Where it is shown |
|---|---|
| Tracy switched on in `core/config/tracy.php` (`'active'`) | [23](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/23-tracy-panel.mp4) |
| aLatteX panel on the Tracy bar: the template tree with relations and timings | [23](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/23-tracy-panel.mp4), screenshot 07 |
| `{dump $var}` and bare `{dump}` | [24](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/24-tracy-dump.mp4), screenshot 08 |
| BlueScreen for a Latte compile error in `views/<alias>.latte`, naming the file and line | [25](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/25-tracy-bluescreen.mp4), screenshot 09 |
| An error in a database template is caught: the page is left unrendered and the error is written to Reports > System events | [26](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/26-error-event-log.mp4) |
| Runtime errors traced back to the `.latte` line | Not recorded separately. The compile-error case in 25 shows the same file/line mapping. |
| `tracy.enabled` / `tracy.dump_parameters` in `alattex.php` | Not recorded. These are opt-out and opt-in switches whose effect is that the panel is absent, or that it dumps `$evo` (which is very large). |
| A cached page has no panel | Not shown on its own. Clip 23 clears the cache first, as the docs advise. |

## Developer API

| Feature | Notes |
|---|---|
| `LattexEngine::render()`, `addExtension()`, the test suite reusing the demo files | PHP API for developers, with no UI. `render()` is exercised by the demo's `aLatteXDemoLatte` snippet (13). |
