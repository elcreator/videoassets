# aDataForSeo: coverage of the recorded demos

Build: Evolution CMS from the 3.5.12 checkout (the installed manager reports 3.5.11 and offers 3.5.12), running in the
plugin's own `ci/compose.demo.yaml` stack (PHP built-in server, sqlite, PHP 8.4). Data: the plugin's offline **demo data** (`Api\DemoTransport`). The demo project was seeded with
`php core/artisan adfs:demo --documents --run --domain=localhost:8181`, and the queue worker and scheduler
ran in a loop (`system:task-worker --once`, `stask:worker`, `schedule:run`). The first clip (wizard) was recorded
on a fresh project before seeding.

**With and without sSeo.** Clips 01-21 run **without sSeo**, so the fixes that write through sSeo show
**instructions instead of Apply**, as the README says. Clips 26-29 run **with sSeo** (the local checkout, branch
`feat/seo-fields-extension-event`, with the `sSeoFieldsRender` event from Seiger/sSeo#19), installed into the same build
as a path package and migrated. Clip 25 runs on Evolution 3.6.0 without sSeo.

Neither build has sTask, eMCP, sLang or sMultisite. The queue driver is `system` (auto).

In 3.5 the menu item reads **Modules → aDataForSeo**; the page title is "Search". The README says
"Modules → Search".

## Usages, each mapped to its clip

| Usage (README / docs/DESIGN.md / module UI) | Clip |
|---|---|
| Beginner wizard: key or **demo data** → markets (country, languages, places with spellings) → budget → first run (coverage + audit) | `01-wizard-demo-data` |
| Wizard data-source options: demo, own DataForSEO account, ai.artur.work balance, sandbox | `01`, `19` (choices shown) |
| "Do this now" cards: severity, effort, why it matters, Fix / How to fix / Ignore, "create a page" cards with demand and proposed URL | `02-do-this-now-cards` |
| Run bar: every check shows its estimate before Start | `03`, `12` |
| Index coverage: sitemap vs Google `site:`, pages not in Google, indexed search pages not in the sitemap, no-sitemap finding | `03-index-coverage` |
| Jobs tab: estimate vs spent, status, progress, queued → done | `03`, `12` |
| Job details: steps, endpoints, estimate and cost per step, result JSON | `04`, `10` |
| Technical audit findings (missing description, short title, duplicate titles, canonicals, H1, redirect chain, broken links) | `02`, `04` (Issues list) |
| One-click title/description fix: preview with current and suggested value, editable | `04-audit-title-description-fix` (no sSeo in the build, so the instructions and "Install sSeo" are shown instead of Apply) |
| 404 → 301 redirect fix with a suggested target, and the broken links that point at it | `05-404-redirect-fix` (no sSeo, so instructions) |
| Manual findings: instructions, "Mark as done" | `03`, `10` (button shown, not clicked) |
| Keyword demand → page matrix: real vs naive demand (×ratio), ambiguous demand, status, P1–P3 filter | `06-keyword-demand-page-matrix` |
| Keywords tab: counted / variant-of cluster, language, volume, classification, source | `06` |
| Difficulty from the real top 10: hosts, strength, UGC, share of results in the page's language, KD, score | `07-difficulty-serp-top10` |
| Rank tracking: positions per run, ▲/▼ change, AI Overview marker | `08-rank-tracking` |
| Dashboard widget (OnManagerWelcomeHome) | `09-dashboard-widget` |
| Competitors: field in Settings, "pages they have that you don't" cards, SERP competitors → relevant pages job | `10-competitors` |
| API explorer: endpoint + payload, Estimate (price preview), Run, raw JSON with estimate and cost | `11-api-explorer-price-preview` (demo key) |
| Budgets: monthly cap, cap per job, "Ask me above" | `12`, `13` |
| Approval gate: job stops in "waiting for approval", Approve, then runs | `12-approval-gate` |
| Ledger ("Spending"): by month, every API call with estimate, cost, items, cache flag; `task_get` booked at $0; header spend vs limit | `13-budgets-and-ledger` |
| CSV / XLSX exports (matrix, keywords; the same links on Rankings and Issues) | `14-export-csv-xlsx` |
| Create a draft page from a target (unpublished, titles/description/alias filled) | `15-create-draft-page` |
| Applied-change history with before/after, **undo** (deletes the draft) | `16-undo-a-change` |
| "Search" tab on the document form: target searches, demand, tier, top 10, positions, open findings | `17-document-search-block` |
| Settings: market, site languages, competitors, brand words, crawl size, seeds, **AI title/description suggestions** (Templates / ai.artur.work), schedules, priority weights, queue panel with worker/cron hints, Simple/Professional switch, "Open the wizard" | `18-settings-ai-suggestions-mode` |
| "Try DataForSeo for free" sign-up button: affiliate link marked "Ad", with disclosure (shown, not followed) | `19-try-dataforseo-signup`, also in `21` |
| Ignore a finding, restore it under Issues → ignored | `20-ignore-and-restore` |
| Account: how the site pays (own account / ai.artur.work), Connect or paste a key, data source (DataForSEO / sandbox / demo), scope (whole site / only me), password inputs, "stored encrypted, never shown again" | `21-account-keys-and-billing` |
| Background work via the CMS task queue + `adfs:tick` from the scheduler | implicit in `01`, `03`, `12` (jobs finish in the background) |
| `adfs:demo --documents --run` | used to seed the demo (not a clip) |
| **With sSeo:** one-click title/description Apply through `sSeo::updateSeoFields()`, the value shown in sSeo's Meta Title on the document form | `26-sseo-apply-title-fix` |
| **With sSeo:** undo restores the previous sSeo value | `27-sseo-undo-restores-value` |
| **With sSeo:** 404 → 301 written into sSeo's `s_redirects`, served by sSeo | `28-sseo-404-redirect-written` (proved by a live request; sSeo's Redirects admin page fails on SQLite, see Observations) |
| **With sSeo:** the "Search" block under sSeo's fields (`sSeoFieldsRender`), "Use this" fills the field, the document's Save stores it, SeoFieldsJournal books it in the history and closes the finding | `29-sseo-use-this-on-document` |
| Without sSeo the document "Search" block is a tab of its own; with sSeo it moves into sSeo's tab | `17` vs `29` |
| Evolution 3.6 evo-ui shell: the module follows the theme modes (dark, lightness, light, darkness) | `25-evo-3-6-light-dark-theme` |

## Not recorded, and why

| Usage | Reason |
|---|---|
| Real DataForSEO account: connect a login (masked display), real index coverage / audit / demand / tracking / competitors, real API explorer calls, balance, ledger reconciliation with `money.balance`, refunds booked as negative rows | Paid. The user approved up to 0.50 and supplied credentials, but the session's permission guard blocked the paid recording run. A script for it exists (clips 22-23 in the recording kit, about $0.015 in total). Nothing was spent; the ledger has only demo rows. |
| ai.artur.work gateway: Connect (PKCE), pasting a key, gateway billing for coverage/audit/difficulty with euro quotes | Same reason (clip 24 in the kit, free calls only). Recorded only up to the Connect button / key field (`21`) and the billing choice. |
| "Suggest with AI" (title/description variants, `/writer/quote`, `/writer/meta`) | Needs an ai.artur.work key (paid run blocked, as above). The button appears only with sSeo installed and the writer set to ai.artur.work, under sSeo's fields (`29` shows where it would be) and in the fix dialog. The setting itself is shown in `18`. |
| DataForSEO free sandbox (`adfs:demo --sandbox --run`) | Free, but it needs the user's DataForSEO login. The login arrived late, together with the paid approval, and every run with the real credentials was held back along with the paid clips (see above). The Sandbox choice itself is shown in `21`. |
| sSeo Apply for robots and canonical, undoing a redirect, sitemap regeneration via sSeo, sLang language tabs under sSeo's fields | Not separately recorded. The title Apply/undo (`26`, `27`) and redirect Apply (`28`) use the same paths, and there is no sLang (one "base" language tab). |
| sTask queue driver (`queue.driver = stask`, `JobWorker`) | sTask is not installed; the build runs the CMS task queue. |
| MCP tools (`adataforseo.coverage`, `.audit`, `.matrix`, `.serp`, `.rankings`, `.estimate`, `.apply_fix`, `.create_draft`, `.start_job`, `.undo_change`) and the agent skill | eMCP is not installed; these are agent tools with no manager UI. |
| Pingback (`queue.pingback`) | Off by default. DataForSEO would have to call a public URL, which a localhost demo cannot receive. |
| sLang languages, sMultisite domains | Not installed in this build. |
| Permissions `adataforseo`, `adataforseo_spend`, `adataforseo_manage` for non-admin roles | Only the administrator (role 1, all three permissions) was used. |
| Job Cancel / Retry | The Cancel button is visible on a queued job in `03` and `12`; Retry needs a failed job, which demo data does not produce. |
| Matrix "Assign page" and "Suggested title" (target sSeo dialog) | The buttons are visible in `06` and `07` (recorded without sSeo). |
| Scheduled jobs actually firing (`schedule` N days) | They need days to pass; the schedule fields are shown in `18`. |
| Cache hits ("cached" badge) | The column is shown in `13`; the demo run produced no repeated paid calls. |

## Observations (for the maintainer)

- The wizard's budget step reads "The first check (index coverage and a technical audit) costs about price unknown."
  The `ui_wiz_first_run` sentence wraps `ui_price_unknown`, which reads oddly when the estimate is unknown (as it is on a
  fresh demo project).
- Card titles don't handle the singular: "1 pages answer “not found”", "1 of your pages are not in Google",
  "1 pages have no description".
- Some "create a page" cards show a title volume that differs from the card's demand line, e.g. "Create a page
  for “houses atlantis” (480 searches a month)" next to "Searches per month: 0", where the 480 is counted as
  ambiguous demand.
- Demo findings and proposed URLs use the host without the port (`https://localhost/...`) even though the project
  domain is `localhost:8181`.
- A draft page's alias is only the last segment of the proposed URL (`/en/land-for-sale/atlantida` → `atlantida`,
  `Fixes/DraftDocument.php:149`). Several drafts under the same parent would therefore get the same alias.
- The competitors job result JSON shows raw floats (`0.19999999999999998`) in the Details dialog.
- The 404 fix dialog shows the old address as `https://localhost/old-offers/flat-123` (port dropped, as above). The redirect stored in sSeo
  is the path `old-offers/flat-123`, so it works anyway.
- `SSeo::hasFieldsHook()` (`src/Integrations/SSeo.php:54-61`) checks only that sSeo's `FieldExtensions` class can be loaded. If the sSeo
  package is in `vendor` but not booted (provider not registered), the document form loses the plugin's "Search" tab and nothing replaces it.
- Not this plugin: sSeo's own Redirects admin page fails on SQLite with `no such function: regexp_replace`
  (sSeo `src/Models/sRedirect.php:45-49`, `scopeOrderByNatural`). The redirect itself is served correctly.

## Which clips run without vs with sSeo

| Without sSeo (3.5) | With sSeo (3.5) | Evolution 3.6 |
|---|---|---|
| 01-21 | 26-29 | 25 |
