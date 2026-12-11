# aCloudflare demo clips

Recorded in Evolution CMS 3.6.0 with the plugin's demo stand. Cloudflare is **simulated** (`api.fake_api`): no real zone, token or edge traffic is involved. Demo data (a Blog folder, seeded journal) was prepared off camera.

## 01 Connection
![Connection](01-connection.webp)

Manager menu, masked API token, "Check the token now" lists what the token can do, and the zone map. [MP4](01-connection.mp4)

## 02 Purge on document save
![Purge on save](02-purge-on-save.webp)

Saving a document purges exactly its changed URLs (document, parent, home page, sitemap), shown in the purge journal. [MP4](02-purge-on-save.mp4)

## 03 Manual purge
![Manual purge](03-manual-purge.webp)

Purge chosen URLs, then "Purge everything" (with confirmation); both are journaled. [MP4](03-manual-purge.mp4)

## 04 HTML cache rule
![Cache rule](04-cache-rule.webp)

Rule preview with its exclusions (manager, cookies, utm params, package endpoints), remove, apply. [MP4](04-cache-rule.mp4)

## 05 Settings doctor
![Settings doctor](05-settings-doctor.webp)

Zone settings against the recommendations, one-click fix, and the fix still shown after the module is reloaded. [MP4](05-settings-doctor.mp4)

## 06 Edge analytics
![Edge analytics](06-edge-analytics.webp)

Dashboard widget and the Analytics tab: totals, cache hit ratio by path group, daily traffic with purges (simulated figures). [MP4](06-edge-analytics.mp4)

## 07 WAF templates
![WAF templates](07-waf-templates.webp)

Tick the probe-blocking and login-rate-limit templates, save, apply them to the zone (simulated), then remove them with confirmation. [MP4](07-waf-templates.mp4)

## 08 Panic button and automatic revert
![Panic button](08-panic-revert.webp)

"I'm Under Attack" for a limited time, then the time runs out (shortened off camera), `cloudflare:expire` runs and the previous security level is back. [MP4](08-panic-revert.mp4)

## 09 IP blocking
![IP blocking](09-ip-blocking.webp)

Accept a suggestion from another package, place a block by hand with an expiry, lift a rule. Documentation IP addresses only. [MP4](09-ip-blocking.mp4)

## 10 Edge redirects
![Edge redirects](10-edge-redirects.webp)

Changing a document's alias remembers the old URL, an own redirect is added, a weblink counts too, and all are sent as Single Redirects (simulated). [MP4](10-edge-redirects.mp4)

## 11 cfImage
![cfImage](11-cfimage.webp)

One `[[cfImage]]` call: a local WebP thumbnail with width and height when Transformations are off, and a `srcset` of `/cdn-cgi/image` URLs when they are on. [MP4](11-cfimage.mp4)
