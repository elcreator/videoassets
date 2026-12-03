# invo-evolution in action

Recorded from the demo's own Docker stack: Evolution CMS 3.6.0 installed outside the web root behind nginx (Evolution's `ng.inx`), PHP 8.4 FPM with Phalcon 5.24, MySQL 8.4, aPhalcon 0.2 and aLatteX 0.5, friendly URLs on. The official Phalcon INVO app runs unchanged under `/app/`. Click a clip for the MP4.

### 1. One site, two apps
The CMS pages (home, pricing, docs) and INVO's own screens share one layout, one Phalcon DI and one database. CMS pages carry `X-Rendered-By: aPhalcon`.

[![One site, two apps](01-one-site-two-apps.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/01-one-site-two-apps.mp4)

### 2. Pricing plans are child documents
Each plan is a child of Pricing. Its price, period, button text and *highlighted* flag are template variables, edited in the manager and live at once.

[![Pricing plans and TVs](02-pricing-plans-tvs.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/02-pricing-plans-tvs.mp4)

### 3. Docs: page tree, table of contents, reading order
The sidebar is the docs section's resource tree, *On this page* is built from the page's `h2`/`h3` headings, and previous/next follow the tree.

[![Docs tree and table of contents](03-docs-tree-toc.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/03-docs-tree-toc.mp4)

### 4. A new docs page needs no code
"Create Resource here" under Documentation, template *INVO: Docs*, the article pasted into the rich-text editor (dTui.editor). The page joins the sidebar, gets its own table of contents and takes its place in the reading order.

[![New docs page](04-new-docs-page.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/04-new-docs-page.mp4)

### 5. Legal pages
The footer lists the children of the Legal document. Each legal page gets a contents list from its headings and a *Last updated* date from its last save.

[![Legal pages](05-legal-pages.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/05-legal-pages.mp4)

### 6. One session for the CMS pages and the app
Signed in on INVO's login screen (its side text is a chunk), the CMS pages show *Open the app* and *Log out*. INVO's logout flash appears on the CMS home page.

[![Shared session](06-shared-session.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/06-shared-session.mp4)

### 7. INVO's own CRUD, unchanged
Companies: INVO's form, validation and model on its own `evo_invo_*` tables in the CMS database, inside the shared layout.

[![INVO companies CRUD](07-invo-companies-crud.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/07-invo-companies-crud.mp4)

### 8. The contact form: CMS text, INVO handling, manager dashboard
The contact page's text is a CMS document. The form posts to INVO's `contact/send`, the thank-you flash comes back on the home page, and the dashboard's INVO widget lists the message.

[![Contact form](08-contact-form.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/08-contact-form.mp4)

### 9. The announcement bar is a chunk
Editing the chunk `invoAnnouncement` changes the bar on every CMS page and on the screens of the INVO app.

[![Announcement chunk](09-announcement-chunk.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/09-announcement-chunk.mp4)

### 10. The landing hero's template variables
Template *INVO: Landing* adds TVs for the eyebrow, button text, link and image. The feature cards are the Home document's children.

[![Landing hero TVs](10-landing-hero-tvs.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/10-landing-hero-tvs.mp4)

### 11. Templates are Latte files
*INVO: Docs* is stored in `views/invo-docs.latte` (*In a file → Latte*). An edit saved in the manager writes the file and every docs page uses it at once.

[![Templates in files](11-templates-in-files.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/11-templates-in-files.mp4)

### 12. Replaced screens redirect, unknown paths get the CMS 404
INVO's `/app/about/index` answers 302 to the CMS page `/about` (a dispatcher listener). A path that matches no document gets a 404 with the CMS's error page.

[![Redirects and 404](12-redirects-and-404.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/12-redirects-and-404.mp4)

### 13. Outside the web root
Inside the container: `public_html` holds only links to the entry points, nginx's root is that folder and `core/` answers 404. Re-running `php artisan invo:install` is safe.

[![Outside the web root](13-outside-the-web-root.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/invo-evolution/13-outside-the-web-root.mp4)

## Screenshots

| | |
|---|---|
| ![Home page, a CMS document](screenshots/01-home-cms-page.png) | ![Pricing plans](screenshots/02-pricing-plans.png) |
| ![Docs tree and table of contents](screenshots/03-docs-tree-and-toc.png) | ![Legal page](screenshots/04-legal-page.png) |
| ![INVO app in the CMS layout](screenshots/05-invo-app-in-cms-layout.png) | ![INVO companies](screenshots/06-invo-companies.png) |
| ![Manager tree and dashboard widget](screenshots/07-manager-tree-and-dashboard.png) | ![Template in a file](screenshots/08-template-in-a-file.png) |
