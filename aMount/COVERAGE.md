# aMount: coverage of the demo clips

Every feature listed in aMount's `README.md`, its manager page and its artisan commands, mapped to the
clip that shows it, or to the reason it is not recorded.

Recorded in Evolution CMS 3.5.11 (Docker, PHP 8.4, sqlite) with the plugin's own demo stack
(`ci/compose.demo.yaml`: the CMS plus Adobe S3Mock as a local S3 server) and its seeder
`php artisan amount:demo --s3`. "S3" in the clips is that local S3Mock bucket, reached with real signed S3
requests by the real S3 driver. The access keys typed in the clips are made up (S3Mock accepts any).

| Feature / usage | Shown in | Notes |
|---|---|---|
| Module in the manager menu (Modules > aMount), the four tabs | 01-open-module | |
| Mounts list: driver, scope, status, last check, folders using it | 01-open-module, 04, 05, 06 | |
| Header summary: files offloaded, active runs, active queue | 01-open-module, 02-queue-health | |
| Queue health: "CMS task queue is not running" with the worker command and cron line, gone once the worker runs | 02-queue-health | worker loop stopped off camera for > 3 min, then started during the clip |
| Driver list grouped by kind (computers, object storage, cloud drives, servers, other) | 03-driver-list | |
| Missing driver: which package, exact `amount:drivers --install=` command, Copy | 03-driver-list | |
| Install a missing driver from the page (administrators; CMS task worker runs Composer) | 18-driver-install | ZIP archive driver, installed for real in the container |
| Create a local / network folder mount (administrators only), site-wide scope | 04-add-local-mount | |
| Create an S3 mount: provider presets, endpoint, path style, keys, remote root | 05-add-s3-mount | local S3Mock |
| Personal vs site-wide mounts | 04 (site-wide), 05 (personal), 20 (the editor sees the site-wide mounts but not the administrator's personal one) | |
| Test a draft before saving (Save appears only after a passing test) | 04, 05, 06 | |
| Test a saved mount; a failing test explained in plain words | 06-test-mount | |
| Credentials encrypted in the database, never sent back to the browser | 05 (caption) | stated in a caption (per the plugin README); not separately demonstrated |
| Browse a store (folder picker) | 12-browse-mount, 07 (site-side picker), 20 | |
| Folder rule: local folder picker limited to what the file manager shows | 07-offload-copy | |
| Copy rule with live progress (percent, bytes, files, speed, time left, current file) | 07-offload-copy, 09-cancel-run | 07's 120 MB finish in seconds; the speed and time left are visible in 09 |
| Move rule: local file deleted after verified upload ("Local copy removed") | 08-offload-move | |
| Cancel a running transfer | 09-cancel-run | 6 of 30 files were on the store when the run stopped; the rest stay waiting |
| Scheduled rule, started by the scheduler (`amount:tick` via `schedule:run`) | 10-scheduled-rule | worker + scheduler loop as in `ci/demo.sh` |
| Suggestions (presets) in the rule dialog | 10-scheduled-rule ("Database backups") | |
| Retention ("Keep on the store (days)") | 10 (pointed at) | expiry itself needs days to pass |
| "How much space": Calculate for a mount and for a rule, per-folder rows | 11-how-much-space | |
| Files list: filter by folder, status badges, sizes | 08, 09, 13, 17 | |
| Download back (original place / another folder, overwrite, delete remote after) | 13-download-back | |
| Public offloaded file keeps its URL: streamed through the site | 14-serve-public-file | |
| Public offloaded file: redirect to the store's public URL | 15-serve-redirect | the public base URL is S3Mock's bucket address; aMount adds the mount root |
| Server tab: detected server, public folders, nginx / Apache / FrankenPHP snippets | 16-server-tab | |
| Server tab: Check (probe) | 16-server-tab | passes; see "Environment notes" |
| Server tab: Write file | 16-server-tab (button shown) | disabled: PHP's built-in demo server is detected as "unknown", so aMount offers copy-by-hand |
| Private file: download only through the manager | 17-private-download | |
| Private file: never served by URL | 17-private-download | |
| Permissions `amount` / `amount_manage` on roles | 19-permissions-roles | |
| Non-admin manager: no Server tab, no local/ZIP drivers, confined to `u<id>/` on site mounts | 20-editor-confined, 12-browse-mount | editor account ("Erin", role Editor + `amount`) created for the demo; signed in off camera |
| `amount:drivers`, `amount:server [nginx|apache] [--probe]` | 21-artisan-commands | real output, captured while recording, shown in a terminal-styled page |
| `amount:drivers --install=`, `amount:demo`, `amount:tick` | 18 (same install flow from the page), 21 (named), 10 (`amount:tick` via the scheduler) | `amount:demo --s3` seeded the demo; not run on camera |
| My computers box, this site's code | 22-my-computers | |
| "My computer (LendSpare)" mount form, Connect LendSpare | 22-my-computers | up to the boundary, see below |

## Not recorded, and why

| Feature | Why |
|---|---|
| Listing computers, mounting a computer's shared folder, transfers to/from a computer, "Trust its new key", conflicts and quotas on computers | Needs a LendSpare account with a computer running the LendSpare app, and this site reachable from it. Clip 22 stops at the "no LendSpare key" message and at LendSpare's sign-in page. |
| Connect LendSpare OAuth round trip (`/amount/lendspare-return`) | Needs a LendSpare account to sign in to. |
| eMCP tools for AI agents (`amount.mounts`, `browse`, `deliver`, `fetch`, `status`, `computers`) and the `amount` skill | eMCP is not part of this build and needs an MCP client with an eMCP token; there is no manager UI for it. |
| Google Drive, Dropbox, OneDrive, GCS, Azure, Bunny, Alibaba, Tencent, Qiniu, GridFS, SFTP, FTP, WebDAV mounts | Need real accounts / servers; their forms work like the S3 one. Their presence and install commands are in clip 03. |
| sTask queue | sTask is not installed in the demo; the CMS task queue is shown. |
| Mirror deletions, min age / size filters, include/exclude patterns | Options in the rule dialog; not separately demonstrated. |
| Config-defined mounts (`mounts` in `aMount.php`, read-only in the manager) | Would need editing the site's config file. |
| Delete a mount / a rule / a file from the store | Buttons visible in several clips; deleting was not recorded. |

## Plugin behaviour noticed while recording

- A mount saved straight after a passing draft test still shows "NOT TESTED" (and "Last checked: never") until Test is
  pressed on its card (visible on "Media bucket" in clips 06, 11 and 22).
- In this demo setup the browser's requests to the CMS sometimes stall for many seconds during large uploads, while
  the worker keeps going. The PHP access log shows no requests in that window, so the stall is in Docker Desktop's port
  forwarding, not in aMount. That is why more files are on the store in 09 than the page showed when Cancel was
  pressed. The worker honours a cancel between files and between chunks.

## Environment notes

- PHP's built-in server answers one request at a time, so the demo container serves the manager with
  `PHP_CLI_SERVER_WORKERS=6` (compose override in the recording scripts, not in the plugin).
- The Server tab's Check requests the site's own URL (`http://localhost:8185`) from inside the container. For that
  request to reach the CMS, a second `php -S` with the plugin's own `ci/router.php` listens on port 8185 inside the
  container. Nothing in the plugin or the CMS was changed.
- The demo files (photos, PDFs, random-byte "dumps", "videos" and "footage") are generated by the recording scripts.
  `palanok-castle.jpg` is Evolution's own login background.
