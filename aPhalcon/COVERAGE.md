# aPhalcon — coverage of the recorded clips

Every feature listed in the plugin's README.md (and its two artisan commands) is mapped here,
either to the clip that shows it or to the reason it is not recorded. Everything was recorded in
Evolution CMS 3.5.12 on PHP 8.4 with Phalcon 5, sqlite, from the plugin's `ci/` serve stack. Friendly
URLs are off in that build, so documents are linked as `index.php?id=N`. `/demo`, `/app/...` and
`/no-such-page` work as paths because the front controller and the route mount handle them.

Content added for the recording (none of it ships with the plugin): a "Phalcon site tour" folder
with sub-pages that use a file template `views/aphalcon-tour.latte`, a chunk `tourChunk`, a snippet
`tourClock`, TVs that hold `@` bindings, a weblink, and a "Page not found" document set as
`error_page`. aLatteX is set as the chunk processor.

## Installation and commands

| Feature | Clip / reason |
|---|---|
| `php artisan package:installrequire elcreator/aphalcon "*"` | Not recorded: the CI build installs the package the way the CMS does (composer partial update), before the clips start |
| `php artisan vendor:publish --provider=...` (publishes `config/aphalcon.php`) | Not recorded: the demo installer writes `core/custom/config/aphalcon.php` itself, shown in 01 and 14 |
| `php artisan aphalcon:demo:install [--force]` | **01-demo-install** (real container output, then the document and template in the manager) |
| `php artisan aphalcon:demo:remove [--force]` | **15-demo-remove** (real output; the document leaves the tree, `/app/` 404s) |
| Removal deletes only files still identical to what was installed | **15-demo-remove** (stated in the caption, and the output lists each file it removed) |

## Configuration (`core/custom/config/aphalcon.php`)

| Key | Clip / reason |
|---|---|
| The config file itself, edited in the manager's file manager | **14-config-file** |
| `providers` (Phalcon `ServiceProviderInterface` classes) | **14-config-file** (shown); its services in action in **03** |
| `routes.prefix` | **14-config-file** (changed from `app` to `phalcon`; `/phalcon/` then serves the Micro app) |
| `routes.handlers` (Micro route classes) | **14-config-file** (shown); the routes themselves in **04–07** |
| `frontend.takeover` | **02-front-controller**, **08-takeover-fallback** |
| `frontend.fallback => true` | **08-takeover-fallback** |
| `frontend.fallback => false` (plain 500/404, parser never runs) | Not recorded: needs a config the demo doesn't ship |
| `di` (custom base container class/callable) | Not recorded: needs site code (the demo uses the default `FactoryDefault`, visible in the footer in **03**) |
| `db.connection` / `db.service` | Not recorded: needs a second connection; the default CMS connection is shown in use in **04** and **09** |
| `app` (own `Phalcon\Mvc\Application` instead of a Micro) | Not recorded: needs site code (controllers and an application class) |
| `routes.middleware` | Not recorded: not visible; the default `web` group is in use for every route clip |
| `latte.function` / `latte.links_filter` / `latte.parse_filter` names | Defaults in use in **03**, **10**; renaming them is not recorded (needs a config variation) |
| `core/custom/config/alattex.php` `evo_tags => false` | **02**/**03**: the demo page prints `{{site_name}}` and `[(site_name)]` as typed |

## DI services

| Service | Clip / reason |
|---|---|
| `db` (Phalcon PDO adapter on the CMS connection) | **04** (model rows), **09** (Documents repository reads) |
| `cms` — `view()`, `respond()` | **04** (`respond('aphalcon-demo')`), **06** (`view()` returned as a string with status 404) |
| `cms` — `url()`, `setting()` | **03**/**09** (links and site name in the views) |
| `cms` — `links()` / `parse()` | **10** (through the `|links` / `|evo` filters) |
| `cms` — `snippet()`, `evo()` | Not recorded on their own: need site code; the core is used by the views through `$evo` |
| `evo`, `tablePrefix` | Used inside the demo model (`setSource()`), not visible on their own |
| `site` — `document($id)` | **07-route-page-site-service** |
| `site` — `handle($path)`, `render($row)` | **02**, **08**, **12** (the front controller is `handle()`) |
| `site` — `documents()` → `children()`, `ancestors()` | **09-menus-breadcrumbs** |
| A `Phalcon\Mvc\Model` with only a source name | **03**, **04** (`Demo\Document` over `site_content`) |
| Site services from a provider (`greeter`, `documents`) | **03** |

## Latte

| Feature | Clip / reason |
|---|---|
| `{phalcon('service')}` in a template | **03** |
| `{var $di = phalcon()}` (the container itself) | **03** (footer lists the DI class and services) |
| Works in a file template made by *Template code → In a file → Latte* | **13-manager-template-file** |
| Editing the view file, reflected live | **13-manager-template-file** |
| Three-level `{extends}` chain shared by a document and a route | **03**, **04** (captions + page text) |
| `{$content|links}` (`[~id~]`, `[(site_url)]`, `[(base_url)]`) | **10-links-evo-filters** |
| `{$content|evo}` (chunks, snippets, settings, fields) | **10-links-evo-filters** |
| Document fields and TVs as plain variables | **09**, **11** |

## Phalcon routes under the mount

| Feature | Clip / reason |
|---|---|
| Micro route rendering `views/<alias>.latte` | **04-micro-route-view** |
| Array return → JSON | **05-json-route** |
| Status on `$app->response` + string return (404 with a body) | **06-route-404** |
| Route rendering a document through `$app->site->document($id)` | **07-route-page-site-service** |
| Echoed output return | Not recorded: not used by the demo routes (needs site code) |

## Front controller (`frontend.takeover`)

| Feature | Clip / reason |
|---|---|
| Path → document by alias (`/demo`) and `?id=N` | **02-front-controller** |
| `X-Rendered-By: aPhalcon` header | **02**, **07**, **08**, **12** (response panel showing real headers) |
| Template without a view file handed back to the CMS parser (fallback) | **08-takeover-fallback** |
| Weblink redirects | **12-weblink-and-404-page** |
| Miss renders the `error_page` document with 404 | **12-weblink-and-404-page** |
| Unpublished / deleted documents are misses | Not recorded separately: same 404 path as in **12** |
| Private documents (`privateweb`) left to the parser | Not recorded: needs web users and document groups |
| `friendly_url_prefix/suffix`, `use_alias_path` resolution | Not recorded: friendly URLs are off in the php -S build (see ci/README.md) |
| Document becomes the core's current document (`documentObject`) | **11** (the stored-value column reads `$evo->documentObject`) and **10** (`[*pagetitle*]` through `|evo`) |

## TV `@` bindings

| Binding | Clip / reason |
|---|---|
| `@CHUNK`, `@DOCUMENT`, `@FILE`, `@DIRECTORY`, `@EVAL` | **11-tv-bindings** |
| `@INHERIT` | Not recorded: on sqlite the core's `getTemplateVar()` uses MySQL `IF()` (evo `core/src/Core.php:5525`, the same in 3.6.0), so the page fails with a 500. This is a core bug, not an aPhalcon one; the stock parser fails the same way |
| `@SELECT` | Not recorded: the value comes out as `Array||Array…` instead of the README's `a==b||c==d`; see the bug note below |

## Notes / bugs found

- **`@SELECT` output** — `src/aPhalconServiceProvider.php:194` calls `parseInput($output)` with the
  core's default `$columns = true`, so each row stays an array and `implode('||', ...)` prints
  `Array||Array||...`. The README ("A `@SELECT` recordset becomes the core's `a==b||c==d` text")
  does not match. The core's own `getTVDisplayFormat()` default branch calls `parseInput()` the
  same way, so the stock parser shows the same result.
- **`@INHERIT` on sqlite** — Evolution core issue described above (not aPhalcon).
