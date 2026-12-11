# aCloudflare coverage

All scenarios of the edge audit (cards CV01 = clips 01-06, CV02 = clips 07-11). Cloudflare is simulated in every clip.

| Scenario | Clip / status |
|---|---|
| Connection: token check lists what the token can do; zone map | 01-connection |
| Saving a token | Not recorded: the field is a password input; typing a token on camera is avoided (masked value shown in 01) |
| Purge exactly the changed URLs on save | 02-purge-on-save |
| Manual purge in the module | 03-manual-purge |
| `cloudflare:purge` / `--all` on the command line | Not recorded: terminal output only (the same purge path is shown in 03) |
| HTML cache rule: preview, apply, exclusions | 04-cache-rule (custom exclusions form: not recorded) |
| Settings doctor: zone settings, one-click fix | 05-settings-doctor |
| Doctor: template scan, origin checks, server snippets | Not recorded in E4 (origin checks need the real server; `cloudflare:server` is terminal output) |
| Edge analytics tab and widget | 06-edge-analytics |
| WAF templates: probe blocking, login rate limit, apply and remove | 07-waf-templates (manager allowlist template: not recorded, it would lock the demo visitor out; it is only unticked on camera) |
| Panic button "I'm Under Attack" with automatic revert | 08-panic-revert (TTL shortened off camera, `cloudflare:expire` run off camera) |
| IP blocking: suggestions, accept, place by hand with expiry, lift | 09-ip-blocking (the automatic expiry itself is not shown: it takes hours) |
| Edge redirects: own list, moved document, weblink, apply | 10-edge-redirects |
| Edge redirects: 404 suggestions, sSeo rows, quota cut | Not recorded: 404 suggestions need aAnalytics (joint stand), sSeo is not installed, and the simulator has no Single Redirects quota |
| cfImage: srcset, width/height, local WebP fallback | 11-cfimage (the markup is shown fetched from the real page; with Transformations on the picture is hidden because localhost has no Cloudflare edge) |
| Turnstile keys form | Not recorded: the seed cannot set Turnstile test keys without a real Cloudflare call (test keys make the manager login load the widget and call siteverify at challenges.cloudflare.com), and the keys form is hidden while test keys are active; with no keys the card only says none are set |
| Real visitor IP toggle with spoof refusal | Not recordable on the solo stand (peer is not a Cloudflare address); joint-stand card |
| Origin hardening kit (`cloudflare:server`) | Not recorded: terminal output |
| Real edge cache HIT, real WAF block, real Cloudflare numbers | Not recordable: no Cloudflare account or zone may be used |
| eMCP tools; sMultisite, sSeo, sCommerce integrations | Not recordable: packages not installed on the stand |
