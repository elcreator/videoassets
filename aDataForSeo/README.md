# aDataForSeo: demo videos

Recorded in Evolution CMS 3.5 (Docker, sqlite, PHP 8.4), mostly with the plugin's offline **demo data**: no
DataForSEO account, nothing charged (clips 22-24 use real accounts, see below). The demo project was seeded with `php core/artisan adfs:demo --documents --run`.
Each animation links to its MP4.

- **Clips 1-21: without sSeo.** Fixes that write through sSeo show their instructions instead of an Apply button,
  and the document form gets a "Search" tab of its own.
- **Clips 26-29: with [sSeo](https://github.com/Seiger/sSeo) installed** (a version with the `sSeoFieldsRender` event).
  Fixes apply with one click and can be undone, 404s become redirects, and the "Search" block sits under sSeo's fields.
- **Clip 25: Evolution 3.6**, the new manager shell and its theme modes.
- **Clips 22-24 and 30: real accounts and the sandbox**, run against [evo.im](https://evo.im). Logins, keys and
  balances are blurred. Waiting for DataForSEO's queue is cut out, and a caption says how long it took.

### 1. The first-run wizard on demo data
Data source, then where the customers are, then a budget. "Check my site" runs index coverage and a technical audit in the background.

[![The first-run wizard on demo data](01-wizard-demo-data.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/01-wizard-demo-data.mp4)

### 2. "Do this now" cards
One card per finding, in order of expected effect. Each card says what is wrong, why it matters, how hard it is to fix, and has a button.

[![Do this now cards](02-do-this-now-cards.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/02-do-this-now-cards.mp4)

### 3. Index coverage
The price is shown before the check starts. The check compares the sitemap with Google's `site:` results and lists pages Google does not show, plus search pages it shows instead.

[![Index coverage](03-index-coverage.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/03-index-coverage.mp4)

### 4. Technical audit: title and description fixes
A missing description gets a suggested text you can edit. Without sSeo the dialog shows instructions; the audit job's steps show the estimate and cost of each one.

[![Technical audit: title and description fix](04-audit-title-description-fix.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/04-audit-title-description-fix.mp4)

### 5. 404 → redirect
An old address that answers "not found" gets a suggested 301 redirect to the closest live page, and the broken links that point at it are listed.

[![404 to redirect](05-404-redirect-fix.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/05-404-redirect-fix.mp4)

### 6. Keyword demand and the page matrix
One row for each page worth having. Real demand is shown next to the naive sum, because close variants are counted once. Filter by priority, then open the keywords behind a page.

[![Keyword demand and the page matrix](06-keyword-demand-page-matrix.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/06-keyword-demand-page-matrix.mp4)

### 7. Difficulty from the real top 10
Google's top 10 for a page's search, with each site's strength, groups and social posts (UGC), and the share of results in the page's language.

[![Difficulty](07-difficulty-serp-top10.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/07-difficulty-serp-top10.mp4)

### 8. Rank tracking
Positions for each tracking run, with up/down movement and AI Overview markers.

[![Rank tracking](08-rank-tracking.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/08-rank-tracking.mp4)

### 9. The dashboard widget
A "Search" widget on the manager's welcome page: pages in Google, important findings, pages to create, searches in the top 10, and this month's spend.

[![Dashboard widget](09-dashboard-widget.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/09-dashboard-widget.mp4)

### 10. Competitors
Competitor sites (picked automatically or typed in), "pages they have that you don't", and the job behind them.

[![Competitors](10-competitors.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/10-competitors.mp4)

### 11. API explorer with a price preview
Any DataForSEO endpoint and payload. Estimate first, then run and see the raw answer with its real cost.

[![API explorer](11-api-explorer-price-preview.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/11-api-explorer-price-preview.mp4)

### 12. Approval gate
With "Ask me above" set to $0, a technical audit stops at "waiting for approval" until a manager clicks Approve.

[![Approval gate](12-approval-gate.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/12-approval-gate.mp4)

### 13. Budgets and the ledger
Monthly cap, cap per job, and the approval limit. Spending by month and every API call, with the estimate before and the cost after.

[![Budgets and ledger](13-budgets-and-ledger.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/13-budgets-and-ledger.mp4)

### 14. CSV and XLSX export
The matrix as XLSX, the keywords as CSV, and the first rows of the downloaded matrix CSV.

[![Export](14-export-csv-xlsx.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/14-export-csv-xlsx.mp4)

### 15. Create a draft page
A "create a page" card becomes an unpublished document with its titles, description and alias filled in.

[![Create a draft page](15-create-draft-page.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/15-create-draft-page.mp4)

### 16. Undo a change
"Changes made by aDataForSeo" lists the draft with its before and after values. Undo removes it.

[![Undo a change](16-undo-a-change.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/16-undo-a-change.mp4)

### 17. The "Search" tab on the document form
For one page: its target searches, demand and priority, Google's top 10, tracked positions and open findings.

[![Document Search tab](17-document-search-block.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/17-document-search-block.mp4)

### 18. Settings: AI suggestions, schedules, weights, mode
Templates or AI (ai.artur.work) for title and description suggestions, schedules, priority weights, the queue, and the Simple / Professional switch.

[![Settings](18-settings-ai-suggestions-mode.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/18-settings-ai-suggestions-mode.mp4)

### 19. "Try DataForSeo for free"
The sign-up button for people without an account: an affiliate link marked "Ad", with the disclosure under it. The link is shown here but not followed.

[![Try DataForSeo](19-try-dataforseo-signup.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/19-try-dataforseo-signup.mp4)

### 20. Ignore a finding and restore it
An ignored card leaves "To do" and waits under Issues → ignored until it is restored.

[![Ignore and restore](20-ignore-and-restore.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/20-ignore-and-restore.mp4)

### 21. Account: data source and billing
Pay with your own DataForSEO account or an ai.artur.work balance. The data source can be a real account, the free sandbox or demo data; logins go into password fields and are stored encrypted.

[![Account](21-account-keys-and-billing.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/21-account-keys-and-billing.mp4)

## Real accounts and the sandbox

### 22. Your own DataForSEO account, on a real site
A real `site:` search for evo.im: connect the API login, price preview, approval, the job in the background,
the findings, and the ledger row with what DataForSEO really charged ($0.003).

[![Own DataForSEO account](22-own-dataforseo-account-real-run.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/22-own-dataforseo-account-real-run.mp4)

### 23. No DataForSEO account: pay from an ai.artur.work balance
Paste an ai.artur.work key, switch "How this site pays", see which checks need your own DataForSEO account,
then index coverage with a euro quote and the charge booked in the ledger.

[![ai.artur.work balance](23-ai-artur-work-balance-real-run.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/23-ai-artur-work-balance-real-run.mp4)

### 24. Suggest with AI (with sSeo)
In a title fix: the price on the first click, three variants and the facts they use, "Use this", Apply into
sSeo, the change with Undo, and the charge in the ledger.

[![Suggest with AI](24-suggest-with-ai.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/24-suggest-with-ai.mp4)

### 30. DataForSEO's free sandbox
The wizard's sandbox choice with a real API login, checked against sandbox.dataforseo.com, then index
coverage with the same price preview and approval as a paid run, at no cost.

[![DataForSEO sandbox](30-dataforseo-sandbox.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/30-dataforseo-sandbox.mp4)

## With Evolution 3.6

### 25. The module in the 3.6 manager shell
The module follows the evo-ui theme switch: dark (the default), lightness, light and darkness, without reloading.

[![Evolution 3.6 theme modes](25-evo-3-6-light-dark-theme.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/25-evo-3-6-light-dark-theme.mp4)

## With sSeo installed

### 26. One-click title fix through sSeo
"Apply" writes the suggested title through `sSeo::updateSeoFields()` and keeps the old value for undo. The page's sSeo tab shows the new Meta Title.

[![Apply a title fix through sSeo](26-sseo-apply-title-fix.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/26-sseo-apply-title-fix.mp4)

### 27. Undo puts the previous sSeo value back
Undo marks the change as undone in the history, and sSeo's Meta Title is empty again.

[![Undo an sSeo change](27-sseo-undo-restores-value.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/27-sseo-undo-restores-value.mp4)

### 28. A 404 becomes a 301 in sSeo's redirect table
After Apply, the old address answers 301 to the closest live page, and sSeo serves the redirect. The change history lists it with Undo.
sSeo's own Redirects page fails on SQLite, so the clip shows the row in `evo_s_redirects` and the site's live answers (404 before,
301 after) on a plain page the recorder builds from a live database read.

[![404 to an sSeo redirect](28-sseo-404-redirect-written.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/28-sseo-404-redirect-written.mp4)

### 29. "Use this" under sSeo's fields on the document form
The "Search" block sits under sSeo's Meta Title and Description. "Use this" fills a field, and the document's own Save stores it. Saving also records the change in the history and closes the finding it answered.

[![Use this on the document form](29-sseo-use-this-on-document.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aDataForSeo/29-sseo-use-this-on-document.mp4)

## Screenshots

![Do this now cards](screenshots/01-do-this-now-cards.png)
![Fix dialog without sSeo](screenshots/02-fix-dialog-without-sseo.png)
![Page matrix](screenshots/03-page-matrix.png)
![Difficulty: Google's top 10](screenshots/04-difficulty-serp-top10.png)
![Rank tracking](screenshots/05-rank-tracking.png)
![Dashboard widget](screenshots/06-dashboard-widget.png)
![Approval gate](screenshots/07-approval-gate.png)
![Ledger](screenshots/08-ledger.png)
![Document Search tab (without sSeo)](screenshots/09-document-search-tab.png)
![Title applied, shown in sSeo's tab](screenshots/10-sseo-title-applied.png)
![Search block and "Use this" under sSeo's fields](screenshots/11-sseo-search-block-use-this.png)
![Real index coverage for evo.im (own DataForSEO account)](screenshots/12-own-account-real-coverage.png)
![Euro quote from ai.artur.work](screenshots/13-gateway-euro-quote.png)
![Suggest with AI: three title variants](screenshots/14-ai-suggest-variants.png)
