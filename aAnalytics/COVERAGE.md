# aAnalytics: coverage of the recorded clips

Every aAnalytics scenario of the video audit (card E1 to E3) is mapped to a clip or to the reason it is not
recorded. Stand: `ci/demo.sh` (Evolution CMS 3.6.0, sqlite, `aa:demo --run --fresh`). Every row is mapped.

| # | Scenario | Clip / reason |
|---|---|---|
| 01 | Overview: period vs previous, chart, top pages, sources, channels, UTM, devices, countries | **01** (the 30 day view has no earlier data: the seed holds 30 days, so the comparison is shown on the 7 day view) |
| 02 | Cookieless live count, no cookie set | **02** (cookie and localStorage counts are read from the visitor's browser and shown in the caption) |
| 03 | Content tab: document/template/TV, tree totals, renamed alias keeps history | **03** (TV value tab is not opened) |
| 04 | Goals and funnels: conversions, value, drop-off; add a goal and the recount | **04** |
| 05 | Auto events: download, outbound, mailto, `data-aa-form` | **05** |
| 06 | Annotations on the chart | **06** |
| 07 | Web vitals: p75, worst pages, LCP resource hint | **07** (device and metric switch; the fix hint says to install aCloudflare cfImage or aIMage, neither is on the stand, so no fix is applied) |
| 08 | Bots: classes, AI crawlers, DNS verification, no-JS, most scraped pages | **08** (DNS check results are seeded, not looked up live) |
| 09 | Security: signals to scores with evidence | **09** |
| 10 | Sensors: probes, failed manager logins become signals | **10** (burst sent off camera from a documentation address through a trusted-proxy `X-Forwarded-For`, then `aa:score`; the evidence view shows counts and paths, the username hash is not displayed) |
| 11 | Safety: `observe` never blocks, even a manual block | **11** (`suggest` and `auto` modes are not shown here; the joint stand covers an enforced block) |
| 12 | Permission gate `aanalytics_security` | **12** shows the gates that work: a role with only `aanalytics` has no Doctor tab and no add forms, a role without it gets "You do not have permission". **Not recorded: the `aanalytics_security` gate itself.** The manager Security tab only checks `aanalytics`, so a view-only manager sees raw IPs there (plugin gap, reported; the README says the key hides them) |
| 13 | Doctor tab and `aa:doctor` | **13** (all checks green on this stand; the stand needed a second listener on :8082 off camera so the plugin can ask its own public URL, as it would on a real host; `aa:doctor` in a shell is named in the caption, not shown) |
| 14 | Exports CSV / JSONL | **14** (pages report as CSV and JSON lines; the downloaded files are shown in a plain page; raw hits/events/vitals exports are listed in the Export line but not opened; security signals are never exported raw) |
| 15 | Document form "Analytics" tab and manager home widget | **15** (widget on the manager home and the document form tab; on this stand a tree click opens the tab frame as a second manager shell, so the document form is loaded by its direct URL) |
| 16 | Do Not Track / Global Privacy Control | **16** (headers `DNT: 1` and `Sec-GPC: 1`; counted as pageviews with 0 visitors; `drop` and `ignore` modes are not shown) |
| 17 | Form honeypot `FormGuard` | Not recorded: no demo form page calls FormGuard; the seed would need one |
| 18 | Cookie opt-in mode and `aa:erase` | Not recorded: opt-in is configuration, `aa:erase` is CLI only |
| 19 | `beacon.spa` history API pageviews | Not recorded: needs an SPA demo page |
| 20 | eMCP tools and agent skill | Not recordable: eMCP is not on the stand |
| 21 | sApi endpoints | Not recordable: sApi is not installed and needs a JWT |
| 22 | sCommerce order goals, aSocial logins, aFina/aVoucher signals | Not recordable here: those packages are not on the stand |
| 23 | Light/dark theme | Not recorded: cosmetic (the module is unreadable on the dark manager theme, so the clips use the light one) |
