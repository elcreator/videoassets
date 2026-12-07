# evo-shop-demo: coverage of the recorded clips

Every scenario of the clip plan (62 scenarios in five groups) is mapped here, either to the clip that
shows it or to the reason it is not recorded. Recorded from the stand's Docker stack (Evolution CMS
3.5 with sCommerce, aFina, aFinaStripe, aDolibarr, aVoucher, eMCP and the open a* stack, Dolibarr 20,
MCP Inspector 2.17.0), branch `main`. Payments run against the stand's local Stripe Checkout mock;
aIMage runs against its local mock gateway and aDataForSeo in its demo mode. No clip uses a real
payment, a real model or a paid API.

Every clip shows the real stand. What a clip needs before it starts (a signed-in session, a cart, an
order paid through `bin/demo.sh order`, Dolibarr stopped) is prepared off camera and cut away; the
captions say when a state was prepared that way.

## A. The seller and admin: the EVO manager, sCommerce, aFina

| # | Scenario | Clip / reason |
|---|---|---|
| 01 | Payment visible in the order | **11** |
| 02 | Order paid with a card and a gift card | **12** (HOME-1003: gift card 50.00 and card 21.10) |
| 03 | Switch a payment method off without deleting it | **13** (switched off, checkout without it; switched back on after the clip) |
| 04 | Reorder, rename, icon | **14** (title and brand text). Reordering is the *Position* field on the same screen, not changed on camera; sCommerce has no icon picker (the icon comes from aFina's method code) |
| 05 | Add a payment method from an aFina connection | Not recorded: both methods of the Stripe connection are already added (the seed does it; `afina.scommerce.payment_methods` lists `added: card, sepa_debit` in **30**), and adding is idempotent, so the button would change nothing. The connection's methods are shown in **16** |
| 06 | Gateway down hides the method | Not recorded: it needs the Stripe connection taken out of service on the stand. The rule is visible in **53** (the partial skips a method with `available = false`) and **30** (`available: true` per method) |
| 07 | aFina connections without secrets | **16** |
| 08 | A failed delivery with a clear remedy | **17** |
| 09 | A mapping fixes the export | **20** (manager), **41** (agent). Both first enter the ref `VASE-STONE`: aDolibarr refuses it and suggests the id 8, which is then saved. The vase orders then reached Dolibarr |
| 10 | Retry or close a delivery | **18** (retry with a reason), **19** (close without delivery: reason and irreversible confirmation shown, not submitted) |
| 11 | Payments of an order | **21** |
| 12 | Shop manager without admin rights | **23** (the manager works in the aFina module: payments to read, mappings and retries to repair). The money permissions are in **24**; the module has no refund or capture buttons for anyone, so there is no button to see missing |
| 13 | aFina permissions on roles | **24** |
| 14 | Issued gift cards | **45** (console), **31** (agent). There is no manager screen for gift cards; both show only the last 4 characters |
| 15 | Resend without a new code | **45** (resend), **46** (Mailpit: two mails, one code) |
| 16 | Cancelling an order credits the gift card back | **55** (an order paid only with a gift card is cancelled in the manager; aVoucher books a `refund` row and the 12.90 EUR is back on the card), **56** (aDolibarr then cancels the exported sales order) |
| 17 | Promo campaign | **47** (create WINTER15, 100 single-use codes written to a file, none printed) |
| 18 | Promo stats and disabling | **48** (stats, then WINTER15 disabled). The storefront refusing the disabled code is not shown; **08** shows how a valid code applies |
| 19 | Test orders apart | **10** |
| 20 | Late capture of an abandoned attempt, overpaid | Not recorded: the Stripe mock cannot produce a second, late capture for an order that is already paid without hand-made webhooks, which would be staged rather than real |
| 21 | `afina:deliver` in the terminal | Not recorded as its own clip: the stand's worker runs it every few seconds, so a run by hand only prints `claimed 0`. Its heartbeat and counts are in **15** and **27** |
| 22 | Site without sCommerce | **25** (port 8623: `ORDER_SOURCE_MISSING` with the remedy) |
| — | aFina overview, consumers (not separate plan items) | **15**, **22** (history lane paused by hand with a reason; resumed after the clip) |

## B. An AI agent through eMCP (MCP Inspector)

| # | Scenario | Clip / reason |
|---|---|---|
| 23 | The stack's tools for an agent | **26** (78 tools with the shop manager's token) |
| 24 | Shop health | **27** |
| 25 | Agent finds and fixes an unmapped product | **40** (`adolibarr.unmapped`), **41** (`adolibarr.mapping.save` with the admin token: the ref is refused with `suggested_value: 8`, then the id is saved) |
| 26 | "Paid but not in Dolibarr" | **43** (during the outage: `state: paused`), **28** (an exported order) |
| 27 | Payments of an order | **29** |
| 28 | Payment methods and their availability | **30** |
| 29 | Agent adds a payment method | Not recorded: as in 05, both methods are already added and the tool is idempotent |
| 30 | History pause | **33** (resumed after the clip) |
| 31 | Mapping delete with a revision | **36**: the admin token lacks `mcp:destructive`, so eMCP refuses before the tool runs. A real delete needs a token with that scope, which the stand does not issue; the tool also wants `confirm: true` and `expected_revision` |
| 32 | Gift card by its last 4 characters | **31** |
| 33 | Agent resends the gift card mail | Not separately: the same operation as **45**; a third identical mail adds nothing |
| 34 | Agent creates a promo, stats | **34** (stats). Creating is shown in the console in **47** |
| 35 | Personal data off by default | Not a separate clip: the payments answer in **29** carries no customer data, and the personal data tools (`afina.subject.*`) are not among the 78 tools in **26** because `mcp.subject_tools` is off |
| 36 | Irreversible actions need a gate and a confirmation | **36** |
| 37 | The agent sees no secrets | **35** (`has_credentials: true`, no keys) |
| 38 | The agent sees exactly what the manager may | **32** (manager token, write tool: HTTP 403 `scope_denied`) |

## C. Dolibarr (ERP)

| # | Scenario | Clip / reason |
|---|---|---|
| 39 | The order appears in Dolibarr | **37** |
| 40 | VAT per line and the gift card | **37** (lines and delivery with VAT), **38** (gift card sold as a 0 % advance), **39** (promo before VAT, gift card as a payment method) |
| 41 | A replayed webhook creates no duplicate | Not recorded: the replay is a host script (`bin/demo.sh replay`) with nothing to see on screen. Exactly-once is shown after the outage in **44** |
| 42 | Dolibarr down, then back | **42** (export paused while Dolibarr is stopped), **43** (the agent's view), **44** (back: one sales order). Three honest states; the wait of about a minute between them is cut |
| 43 | Order paid only with a gift card | **54** (placed with `bin/demo.sh order --giftcard`, the stand's scenario 9; in Dolibarr the payment method is *Gift card*) |
| — | A cancelled, fully refunded order is cancelled in Dolibarr (stand scenario 14, not a plan item) | **56** (the order of **55**: its sales order is *Canceled* in Dolibarr) |

## D. The buyer (a little)

| # | Scenario | Clip / reason |
|---|---|---|
| 44 | Catalogue and cart | **01** |
| 45 | Choosing a payment method | **02** |
| 46 | Card payment | **03** |
| 47 | Abandoned one method, paid with another | Merged into **06** and **07**: the order left with an amount due is paid later on its *Pay your order* page. Abandoning a Checkout session on the mock first would add nothing visible |
| — | SEPA Direct Debit (owner decision: second method) | **04** |
| 48 | Buying a gift card | **05** |
| 49 | Gift card plus card | **06**, **07** |
| 50 | Promo code | **08** |

## E. The rest of the a* stack in the shop

| # | Scenario | Clip / reason |
|---|---|---|
| 51 | aIMage: product photo cutout | Not recorded: product photos are sGallery items of sCommerce products, while aIMage's gallery tools address documents; and the local mock has no cutout scenario. **50** shows aIMage on the mock instead |
| 52 | aIMage: batch of category photos | Not recorded, for the same reasons as 51 |
| 53 | aIMage: gift card artwork | Merged into **50** (an image job started on the mock gateway, ending where its planner asks a question). Changing the gift card mail's artwork is not part of aVoucher's mail on the stand |
| 54 | Product meta suggestions (aDataForSeo + sSeo) | Not recorded: suggestions call an AI model, which the stand does not have; demo mode answers only the research and audit checks |
| 55 | Audit finds pages without meta | **51** (demo mode: *1 pages have no title*, *7 of your pages are not in Google*, each with how to fix it) |
| 56 | Category keyword ranking | Not recorded: demo mode's *Rankings* tab shows a fixed sample of another site's keywords (Czech real-estate searches), so it says nothing about the shop's categories. The audit in **51** works on the shop's own pages |
| 57 | Nightly backup of the database to S3 | Not recorded: the stand's aMount rule copies product photos only; there is no backup rule |
| 58 | Product photos on S3, links unchanged | **52** (17 photos copied to S3Mock, mount tested: working) |
| 59 | The storefront in Latte | **53**, and every storefront clip (**01–09**) |
| 60 | The payment list as a Latte partial | **53** |
| 61 | Customer sign-in at checkout | **09** |
| 62 | The agent finds the shop's code | **49** (`ast:search` in the console, keyword mode). The stand's seed parses the index but does not merge it; `php artisan ast:merge` was run once off camera |

## Not recorded by design (from the plan)

| What | Why |
|---|---|
| Real Stripe | Needs the owner's sandbox keys; the stand uses its Checkout mock with signed webhooks |
| PayPal | aFina has no PayPal provider yet |
| Refund to a bank card | Finance has no refund events yet (the gift card credit-back in **55** is aVoucher's own) |
| Marketplace and seller payouts | Out of the current scope |
| Sync and aSync | Private; the shop runs in direct mode |
| aPhalcon | Excluded by the owner |
