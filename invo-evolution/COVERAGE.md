# invo-evolution: coverage of the recorded clips

Every part of the demo's README is mapped here, either to the clip that shows it or to the reason it is
not recorded. Recorded from the demo's Docker stack (Evolution CMS 3.6.0, PHP 8.4 FPM, Phalcon 5.24,
nginx, MySQL 8.4, aPhalcon 0.2.0, aLatteX 0.5.1), with friendly URLs on and the CMS outside the web root.
The content is what `php artisan invo:install` ships; it is reset before every clip. Nothing extra is
seeded, except what the clips themselves add on screen: a contact message, a company and a docs page.

## Quick start and installation

| Feature | Clip / reason |
|---|---|
| `docker compose up -d --build`, first start installs everything | Not recorded: a several-minute build and install, nothing to see but logs |
| Site, docs, INVO app (`demo` / `phalcon`) and manager URLs | **01** (site, docs, app), **02**, **04**, **08–11** (manager) |
| `install.sh` on a server (steps 1–6) | Not recorded as a whole (needs a fresh host); its results are shown: **13** (web root, nginx config, installer re-run) |
| Step 2: `site:link` puts only links in the web root, `core/` never under it | **13** |
| Step 3: nginx config rendered from `ng.inx`, "outside the web root" variants, denies kept | **13** (`root /var/www/invo/public_html`, the `(core|views|vendor|tmp)` deny, `core/.env` → 404) |
| Steps 4–5: aPhalcon and the INVO package installed with `package:installrequire` | Not recorded: composer output; the running result is in every clip |
| Step 6: `invo:install` creates INVO's tables, templates, TVs, chunks, pages, `site_start` and `error_page` | **13** (re-run output); the content in **01–12**; `error_page` in **12** |
| Idempotent re-runs keep edited pages, chunks, views and configs unless `FORCE=1` | **13** (caption; the output lists each view and config) |

## What is where

| Feature | Clip / reason |
|---|---|
| `/`, `/pricing`, `/docs/…`, `/about`, `/contact`, `/legal/…`, 404 rendered by aPhalcon from `views/invo-*.latte` | **01**, **02**, **03**, **05**, **08**, **12** (`X-Rendered-By: aPhalcon` in **01** and **12**) |
| `/app/…`: sign in, invoices, companies, products, profile from INVO's `Phalcon\Mvc\Application` | **01** (sign in, invoices), **06**, **07** (companies); products and profile appear in the app's menu |
| Sign up (`/app/register`) | Not recorded: it would create a real user; the login screen it sits next to is in **01** and **06** |
| Navigation from the resource tree (menu order, *Show in menu*) | **01**, **03**, **04** |
| Footer and announcement bar chunks, shared by both apps | **01**, **09** |
| Login-page text from a chunk (`invoLoginAside`) | **06** |
| Page templates are Latte files (*In a file*) | **11** |
| Contact messages listed on the manager's dashboard | **08** |
| dTui.editor as the site's rich-text editor | **04** (content pasted into it), **02** / **10** (visible on the document form) |

## Page types

| Feature | Clip / reason |
|---|---|
| Landing: hero eyebrow, button text, link and image as TVs; feature cards are child documents | **10** (eyebrow and button text changed; link and image fields shown) |
| Pricing: one plan per child document, price, period, button text, *highlighted* TVs | **02** (price and button text changed, the highlighted plan shown) |
| Docs: section tree on the left, previous/next, *On this page* from `h2`/`h3` | **03** |
| A new page in the resource tree is all a new doc needs | **04** |
| Legal: table of contents and last-edited date | **05** |
| Contact: CMS text, INVO's form posting to `/app/contact/send`, `ContactForm`, `Contact` model, flash messages | **08**. Server-side validation errors are not shown: the form's `required` and `type=email` attributes make the browser stop an invalid submit first (shown in **08**) |

## How the app is plugged in

| Feature | Clip / reason |
|---|---|
| `InvoProvider` registers INVO's services into aPhalcon's DI, `db` is the CMS connection, `evo_invo_` prefix | **07** (caption: INVO's own tables in the CMS database), **08** (the dashboard reads them) |
| `config/aphalcon.php`: `Phalcon\Mvc\Application` at `/app/`, `frontend.takeover` for other paths | **01**, **12** |
| `volt/index.volt` hands INVO's screens to the shared Latte layout | **01**, **07** (app screens inside the layout) |
| `volt/layouts/main.volt` without the navigation and footer | **01**, **07** |
| `volt/session/index.volt` side text from a chunk | **06** |
| `CmsPagesPlugin` sends INVO's `index`, `about`, `contact/index` screens to the CMS pages | **12** (`/app/about/index` → 302 → `/about`) |
| `Portal` (`{phalcon('portal')}`): menu, docs tree, table of contents, chunks, the visitor's INVO session | **01**, **03**, **06**, **09** |
| A visitor without a session never gets one started | Not recorded: not visible; covered by `tests/PortalTest.php` |
| Page bodies through `|evo`: `[~id~]` links, chunks, snippets, settings, fields | **01** (the announcement's `[~docs~]` link), **03** (links in the docs text) |

## Tests

| Feature | Clip / reason |
|---|---|
| PHPUnit suite (`vendor/bin/phpunit`) | Not recorded: terminal output only (31 tests pass on the recorded build) |
| `tests/smoke.sh` HTTP smoke test | Not recorded: terminal output only; it passes on the recorded stack |
