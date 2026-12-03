# aPhalcon in action

Recorded in Evolution CMS 3.5.12 (PHP 8.4, Phalcon 5, sqlite) with the plugin's demo installed and a few extra tour pages seeded for the menu, filter and TV examples. Friendly URLs are off in this build, so documents are linked as `index.php?id=N`. Click a clip for the MP4.

### 1. Install the demo
`php artisan aphalcon:demo:install` adds a Latte file template, the `/demo` document, the views and the config, shown here with its real output and then in the manager.

[![Install the demo](01-demo-install.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/01-demo-install.mp4)

### 2. The front controller serves `/demo`
With `frontend.takeover` on, Phalcon resolves `/demo` (or `index.php?id=N`) to the document and renders it itself. Every response carries `X-Rendered-By: aPhalcon`.

[![Front controller](02-front-controller.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/02-front-controller.mp4)

### 3. Phalcon services in a Latte template
`{phalcon('greeter')}` and `{phalcon('documents')->latest()}`: a service from the site's provider and rows from a `Phalcon\Mvc\Model`, called from the template.

[![Phalcon services in Latte](03-phalcon-services-in-latte.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/03-phalcon-services-in-latte.mp4)

### 4. A Phalcon Micro route renders a CMS view
`/app/` is a `Phalcon\Mvc\Micro` route returning `$app->cms->respond('aphalcon-demo', ...)`. The page is rendered from the CMS's `views/aphalcon-demo.latte`.

[![Micro route with a CMS view](04-micro-route-view.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/04-micro-route-view.mp4)

### 5. An array return becomes JSON
`/app/documents.json` returns a PHP array, and the browser receives `application/json`.

[![JSON route](05-json-route.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/05-json-route.mp4)

### 6. A 404 from a route, with a body
The handler sets the status on `$app->response` and returns a rendered view, so the browser gets a 404 page with content.

[![Route 404](06-route-404.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/06-route-404.mp4)

### 7. A CMS document from a route
`/app/page/{id}` returns `$app->site->document($id)`, the same render the front controller does.

[![Route rendering a document](07-route-page-site-service.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/07-route-page-site-service.mp4)

### 8. Takeover with fallback
The stock start page keeps its database template, so it is handed back to the CMS parser (no `X-Rendered-By`), while `/demo` is rendered by aPhalcon. Templates can move over one at a time.

[![Takeover and fallback](08-takeover-fallback.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/08-takeover-fallback.mp4)

### 9. Menus and breadcrumbs from the Documents repository
`phalcon('site')->documents()->children($id, true)` builds the menus and `ancestors($id)` builds the breadcrumbs, all read through Phalcon's connection.

[![Menus and breadcrumbs](09-menus-breadcrumbs.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/09-menus-breadcrumbs.mp4)

### 10. `|links` and `|evo` on rich text
`{$content|links}` resolves only `[~id~]` links, while `{$content|evo}` runs the CMS parser (settings, chunks, snippets, fields).

[![links and evo filters](10-links-evo-filters.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/10-links-evo-filters.mp4)

### 11. TV `@` bindings
`@CHUNK`, `@DOCUMENT`, `@FILE`, `@DIRECTORY` and `@EVAL` values arrive in the view already evaluated by the core's `ProcessTVCommand()`.

[![TV bindings](11-tv-bindings.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/11-tv-bindings.mp4)

### 12. Weblinks and the error page
A weblink document answers with a 302 to its target. A path that matches no document renders the site's `error_page` document with a 404.

[![Weblink and 404 page](12-weblink-and-404-page.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/12-weblink-and-404-page.mp4)

### 13. The template in the manager: *In a file → Latte*
The demo template's code lives in `views/aphalcon-demo-page.latte`. An edit saved in the manager writes the file and shows on the page at once.

[![Template file in the manager](13-manager-template-file.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/13-manager-template-file.mp4)

### 14. `core/custom/config/aphalcon.php`
The site's config, opened in the manager's file manager. Changing `routes.prefix` to `phalcon` and clearing the cache moves the Phalcon app to `/phalcon/`.

[![Config file](14-config-file.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/14-config-file.mp4)

### 15. Remove the demo
`php artisan aphalcon:demo:remove` deletes only what it installed, unchanged. The document leaves the tree and `/app/` has no route any more.

[![Remove the demo](15-demo-remove.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aPhalcon/15-demo-remove.mp4)

## Screenshots

| | |
|---|---|
| ![Demo page served by the front controller](screenshots/01-demo-page-front-controller.png) | ![phalcon() in the Latte template](screenshots/02-template-phalcon-function.png) |
| ![Micro route rendering a CMS view](screenshots/03-micro-route-cms-view.png) | ![Menus and breadcrumbs](screenshots/04-menus-breadcrumbs.png) |
| ![links and evo filters](screenshots/05-links-evo-filters.png) | ![TV bindings](screenshots/06-tv-bindings.png) |
| ![Template in a file, Latte](screenshots/07-manager-template-in-a-file.png) | ![Config file](screenshots/08-config-file.png) |
