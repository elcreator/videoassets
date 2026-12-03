# aLatteX in action

Recorded in Evolution CMS 3.5.12 (Docker, sqlite, PHP 8.4) with the plugin's own demo set. Click an animation to open the MP4.

### 1. Install the demo set
`php artisan alattex:demo:install` puts eight pages, eight templates, six chunks, five snippets, three TVs and two layout files into one "aLatteX demo" category.

[![Install the demo set](01-install-demo.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/01-install-demo.mp4)

### 2. Enable the parser
Choose **aLatteX** as the *Chunks processing class* in System Settings > Site. The page that showed raw Latte a moment earlier now renders.

[![Enable the parser](02-enable-parser.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/02-enable-parser.mp4)

### 3. A database template with Latte and EVO tags
A new template written in the manager, with Latte (`{$pagetitle|upper}`, `{if}`, `n:foreach`) and classic EVO tags side by side.

[![Database template with Latte and EVO tags](03-db-template-latte-evo.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/03-db-template-latte-evo.mp4)

### 4. A page using that template
Latte renders first, then the CMS resolves `[*content*]`, `[(site_name)]`, the chunk and the uncached snippet.

[![A page using the template](04-db-template-page.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/04-db-template-page.mp4)

### 5. The Template code switch
*Automatic*, *In the database* or *In a file*. aLatteX adds **Latte (.latte)** to the list of file engines.

[![The Template code switch](05-template-code-switch.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/05-template-code-switch.mp4)

### 6. Move a template into a file
Choosing *In a file* with Latte writes the template to `views/my-latte-page.latte`. The page renders the same from the file.

[![Move a template into a file](06-file-template.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/06-file-template.mp4)

### 7. Layouts: `{extends}` across files and records
A database template extends `views/base-article.latte`, which in turn extends `views/base.latte`.

[![Layouts](07-layouts-extends.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/07-layouts-extends.mp4)

### 8. Chunks as Latte partials
`{include 'chunk:aLatteXDemoPartial', title: ..., items: ...}` compiles a chunk as Latte with native arguments. A plain `{{chunk}}` keeps its EVO behaviour.

[![Chunk partials](08-chunk-partials.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/08-chunk-partials.mp4)

### 9. The evo* helper functions
`evoChunk()`, `evoSnippet()`, `evoUncachedSnippet()`, `evoTv()`, `evoSetting()` and `evoPlaceholder()` inside Latte expressions.

[![evo* helper functions](09-evo-helper-functions.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/09-evo-helper-functions.mp4)

### 10. Demo page: index
One `{define}` layout filled per section, with the page index built both in Latte and by a snippet.

[![Demo index page](10-page-home.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/10-page-home.mp4)

### 11. Demo page: Latte basics
Printing, branching, loops, blocks and statements: Latte 3 in full, rendered inside the CMS.

[![Latte basics page](11-page-basics.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/11-page-basics.mp4)

### 12. Demo page: EVO syntax
All six EVO tag forms passed through untouched, then the same six through the evo* functions.

[![EVO syntax page](12-page-evo-syntax.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/12-page-evo-syntax.mp4)

### 13. Demo page: chunks and snippets
Why Latte in an ordinary chunk prints literally, the ways round it, and snippets that return arrays.

[![Chunks and snippets page](13-page-chunks-snippets.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/13-page-chunks-snippets.mp4)

### 14. Demo page: raw output
`{l}`/`{r}`, `{syntax off}`, escaping contexts, and the two brace traps.

[![Raw output page](14-page-raw-output.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/14-page-raw-output.mp4)

### 15. Demo page: extending a layout
A database template extending `views/base.latte`. The repeated paragraph comes from a bug in the demo content, explained in the caption.

[![Extending a layout page](15-page-extends-page.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/15-page-extends-page.mp4)

### 16. Demo page: three levels deep
`base.latte`, then `base-article.latte`, then the record, with `{include parent}` and a chunk partial at the bottom.

[![Three levels deep page](16-page-extends-article.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/16-page-extends-article.mp4)

### 17. Demo page: fields and TVs
Document fields, three TV types, `$documentObject` and `$evo` as Latte values.

[![Fields and TVs page](17-page-fields-tvs.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/17-page-fields-tvs.mp4)

### 18. Latte highlighting in the template editor
Tags, variables, filters, `n:attributes` and comments get their own colours, on top of the core's EVO highlighting.

[![Template editor highlighting](18-editor-highlighting.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/18-editor-highlighting.mp4)

### 19. Filter completion
Typing `|` in the template editor lists the filters the installed Latte engine provides.

[![Filter completion](19-editor-completion.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/19-editor-completion.mp4)

### 20. The Resource editor highlights EVO tags only
Page content is substituted after Latte has finished, so only EVO tags are coloured there.

[![Resource editor](20-resource-editor-evo-only.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/20-resource-editor-evo-only.mp4)

### 21. Edits show up at once
The compiled cache is keyed by the template source, so a saved edit is live on the next request.

[![Template cache refresh](21-template-cache-refresh.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/21-template-cache-refresh.mp4)

### 22. EVO page caching still works
`[[cacheable]]` and `[!non-cacheable!]` snippet calls behave as usual on a Latte-rendered page.

[![Cacheable snippets](22-cacheable-snippets.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/22-cacheable-snippets.mp4)

### 23. Tracy: the aLatteX panel
With Tracy switched on in `core/config/tracy.php`, the bar gets an aLatteX tab listing the templates the request rendered.

[![Tracy panel](23-tracy-panel.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/23-tracy-panel.mp4)

### 24. Tracy: `{dump}`
`{dump $pagetitle}` and a bare `{dump}` send values to Tracy's dump panel.

[![Tracy dump](24-tracy-dump.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/24-tracy-dump.mp4)

### 25. Tracy: Latte compile errors on the BlueScreen
A broken `views/*.latte` file is reported against the template source and line.

[![Tracy BlueScreen](25-tracy-bluescreen.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/25-tracy-bluescreen.mp4)

### 26. Errors without Tracy
A Latte error in a database template does not take the site down: the page comes back unrendered and the error goes to the event log.

[![Error in the event log](26-error-event-log.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/26-error-event-log.mp4)

### 27. `evo_tags => false` for pure-Latte files
One config line stops the EVO parser pass on `.latte` file templates.

[![evo_tags config](27-evo-tags-config.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/27-evo-tags-config.mp4)

### 28. Remove the demo
`php artisan alattex:demo:remove` takes everything out again, by name.

[![Remove the demo](28-remove-demo.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aLatteX/28-remove-demo.mp4)

## Screenshots

![aLatteX in the Chunks processing class setting](screenshots/01-settings-chunk-processor.png)

![Latte highlighting in the template editor](screenshots/02-editor-latte-highlighting.png)

![A template kept in views/my-latte-page.latte with the Latte engine](screenshots/03-file-template-latte-engine.png)

![Filter completion after |](screenshots/04-editor-filter-completion.png)

![A page rendered from Latte and EVO tags together](screenshots/05-front-latte-and-evo.png)

![The Latte basics demo page](screenshots/06-front-latte-basics.png)

![The aLatteX panel on the Tracy bar](screenshots/07-tracy-alattex-panel.png)

![{dump} output in Tracy](screenshots/08-tracy-dump.png)

![A Latte compile error on the Tracy BlueScreen](screenshots/09-tracy-bluescreen.png)
