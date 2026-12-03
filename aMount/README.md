# aMount in action

These short clips cover the aMount features you can record without an outside account. They were recorded in
Evolution CMS 3.5.11 using the plugin's demo stack: the CMS plus a local S3Mock server that stands in for Amazon S3.
Every "S3" bucket in the clips is that local S3Mock server, reached through the real S3 driver. Click a clip to open
the MP4. [COVERAGE.md](COVERAGE.md) shows which clip covers which feature.

### 1. The module in the manager

[![Opening aMount from the Modules menu](01-open-module.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/01-open-module.mp4)

Modules > aMount opens the page with its tabs (Mounts, Folders, Files & activity, Server) and the demo mounts.

### 2. Queue health

[![Queue warning, then a healthy queue](02-queue-health.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/02-queue-health.mp4)

While the CMS task worker is stopped, aMount shows a warning with the worker command and the cron line. Once the
worker and the scheduler run, the warning goes away.

### 3. The driver list and missing drivers

[![Driver list grouped by kind](03-driver-list.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/03-driver-list.mp4)

Add mount lists every storage driver by kind. For a driver whose package is missing, it shows the exact
`amount:drivers --install=` command.

### 4. Adding a local folder mount

[![Adding a site-wide local folder mount](04-add-local-mount.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/04-add-local-mount.mp4)

An administrator mounts a server folder ("NAS archive") for the whole site. The connection is tested before Save
appears.

### 5. Adding an S3 mount

[![Adding a personal S3 mount against local S3Mock](05-add-s3-mount.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/05-add-s3-mount.mp4)

A personal S3 mount ("Media bucket", local S3Mock): provider preset, endpoint, keys and a root folder, tested before
it is saved.

### 6. Testing a mount

[![Testing a saved mount and a failing draft](06-test-mount.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/06-test-mount.mp4)

Test checks a saved mount again. A draft that points at a missing bucket shows the store's own error and offers no
Save button.

### 7. Copying a folder to the store

[![Copy rule with live progress](07-offload-copy.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/07-offload-copy.mp4)

A copy rule sends 120 MB of database dumps to the bucket through the CMS queue worker, while the local copies stay.
Clip 9 shows a longer run with its speed and time left.

### 8. Moving a folder to the store

[![Move rule removing local copies](08-offload-move.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/08-offload-move.mp4)

A move rule offloads a video library. Each local file is deleted only after its upload is verified ("Local copy
removed").

### 9. Cancelling a transfer

[![Cancelling a running transfer](09-cancel-run.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/09-cancel-run.mp4)

A 1.5 GB transfer is cancelled partway through. Files already uploaded stay on the store, and the rest wait for the
next run.

### 10. A scheduled rule

[![Scheduled rule started by the scheduler](10-scheduled-rule.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/10-scheduled-rule.mp4)

The "Database backups" suggestion sets up a daily rule. The CMS scheduler starts its first run by itself.

### 11. How much space

[![Calculating store usage](11-how-much-space.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/11-how-much-space.mp4)

Calculate counts what the store really holds, both for a mount and for one rule's folder, with the biggest folders
listed.

### 12. Browsing a mount

[![Browsing the bucket's folders](12-browse-mount.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/12-browse-mount.mp4)

The folder picker browses the bucket from the manager, including the `u2/` folder that belongs to a non-admin
editor.

### 13. Downloading files back into the site

[![Download back of two videos](13-download-back.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/13-download-back.mp4)

Two offloaded videos are downloaded back to their original place by a background run.

### 14. Serving offloaded public files

[![Old URL still shows a moved photo](14-serve-public-file.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/14-serve-public-file.mp4)

Photos are moved to the bucket as public files, and their old site URLs keep working because the site streams them
from the store.

### 15. Redirecting to the store

[![Old URL redirects to the bucket](15-serve-redirect.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/15-serve-redirect.mp4)

With a public base URL and "Redirect to the store", the old URL redirects to the bucket (local S3Mock).

### 16. The Server tab

[![Server tab with rules and a passing check](16-server-tab.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/16-server-tab.mp4)

The Server tab shows the detected server, the public folders and ready-made nginx/Apache rules. Its Check confirms
that missing files reach the CMS.

### 17. Private files

[![Private file downloaded through the manager](17-private-download.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/17-private-download.mp4)

Contracts are moved as private files. They can be downloaded only through the signed-in manager, and their old URL
returns 404.

### 18. Installing a driver from the page

[![Installing the ZIP archive driver](18-driver-install.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/18-driver-install.mp4)

Install queues a Composer task for the CMS task worker. A few seconds later the ZIP archive driver can be chosen.

### 19. Permissions

[![The aMount permissions on the Editor role](19-permissions-roles.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/19-permissions-roles.mp4)

Users > Roles has two aMount permissions: "Use aMount" and "Manage aMount". The Editor role gets only the first.

### 20. A non-admin manager

[![An editor confined to her own folder](20-editor-confined.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/20-editor-confined.mp4)

An editor with "Use aMount" only has no Server tab and cannot pick local or ZIP drivers. On shared mounts she is kept
inside her own `u2/` folder.

### 21. Artisan commands

[![amount:drivers and amount:server output](21-artisan-commands.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/21-artisan-commands.mp4)

This is the real output of `amount:drivers`, `amount:server nginx --probe` and `amount:server apache`. It was
captured in the demo container and shown in a terminal-styled page.

### 22. My computers (LendSpare)

[![My computers box and Connect LendSpare](22-my-computers.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aMount/22-my-computers.mp4)

This clip shows the "My computers" box, the computer mount form and Connect LendSpare. It stops at LendSpare's sign-in
page, because going further needs a LendSpare account.

## Screenshots

| | |
|---|---|
| ![Queue health warning](screenshots/01-queue-health.png) | ![Mounts](screenshots/02-mounts.png) |
| ![Driver list](screenshots/03-driver-list.png) | ![Transfer progress](screenshots/04-transfer-progress.png) |
| ![Scheduled rule](screenshots/05-scheduled-rule.png) | ![How much space](screenshots/06-how-much-space.png) |
| ![Server tab](screenshots/07-server-tab.png) | ![Permissions](screenshots/08-permissions.png) |
