# aIMage feature coverage

Each feature from the plugin's README / AGENTS.md and its manager UI is mapped to the clip that shows it, or to the reason it isn't shown.

"Mock" means the clip uses the local mock gateway, which speaks the ai.artur.work API, draws images with GD and stamps them "local mock gateway". "Real" means the clip uses the live ai.artur.work gateway (paid; the whole recording cost about €0.11).

## Module and keys

| Feature | Clip |
|---|---|
| Module under Modules, choice of AI workbench / Image editor, remembers the last tab | 01 |
| Key panel when no key is set; Connect with ai.artur.work (user + site-wide); paste a key; site-wide key field for admins | 02 (buttons shown; the OAuth round trip isn't performed, see below) |
| Key tiers: own key → site-wide key (`AIMAGE_API_KEY`, config wins) → ask | 02 (no key), 12 (own key, masked `mock-••••-key`), 20–22 ("Using the site-wide key." from the environment, value never shown) |
| Balance display | 12 (mock balance; hidden in the real clips because it belongs to the key owner) |

## Files and folders

| Feature | Clip |
|---|---|
| Scoped file browser: folders, thumbnails, URL / resolution / size / date, Up to the `assets/` ceiling, CMS folders never listed | 03 |
| Results folder: typed or picked with "Put results here"; missing folders created on first write | 04, 08 (`uploads/2026` created), 14 (`heroes`), 21 (`spring`) |
| Clicking a result opens the browser where it landed (no "Put results here" there) | 14, 21, 24 |

## Image editor (Painterro, no key)

| Feature | Clip |
|---|---|
| Open from the site / from your computer / blank canvas | 05 / 08 / 09 |
| Crop, rotate, undo | 05 |
| Rectangle, ellipse, arrow, line, brush, text, undo / redo | 06 |
| Pixelate (blur), fill, resize | 07 |
| Opens full screen, corner toggle, closing leaves full screen | 10 |
| Save writes a copy next to the original (`-edited`), in the original format; PNG for a blank canvas | 05, 06, 07, 09, 11 |
| New/uploaded images go to the editor folder | 08 |
| Edit image button in the file preview and on every before/after image | 11, 15 |
| "Last edited" row (Edit again / Show where this file is) | 06 (end) |
| Zoom, erase | Not shown separately (visible in the toolbar in 05–07) |
| **Save over the original** | **Not recordable on defaults**: it appears only with `files.allow_overwrite` on, which is off by default. The demo keeps the defaults. |

## AI workbench

| Feature | Clip |
|---|---|
| Model catalogue from the gateway; price and time per model with provenance ("Approximate", p90, seeded/observed) | 12 |
| Per-model controls (size / quality / background); per-variant pricing | 12 |
| Planner estimate from token rates | 12 |
| Plain-language request → question instead of a guess | 13, 19 |
| Plan priced before anything is spent; approval above the threshold (€5 by default) | 13, 14; real clips with threshold 0: 20, 22 |
| Background worker, progress bar, results arriving per step | 14, 15, 16, 24 |
| Generate | 13–14 (mock), 20–21 (real FLUX.1 schnell) |
| Edit (originals never overwritten, before/after) | 15 |
| Variations (only offered by models that support them) | 24 |
| Upscale on the configured upscaler; async providers polled on later slices | 16 |
| Analyze: alt text, dominant colours, focal point; token-billed → always asks | 17 (mock), 22 (real) |
| Cancel a running task, keep saved images | 18 |
| Task list / switching between tasks | 14, 21 |
| Private uploads, Idempotency-Key, provenance in `result_json` | Internal. The mock records provenance ("local mock gateway"), but nothing visible in the UI shows these |

## sGallery integration

| Feature | Clip |
|---|---|
| Gallery tools (gallery params on plan_* tools, `plan_gallery_alt`) offered only when sGallery's tables exist | 19 (without: the planner gets no gallery tool and asks). "Without sGallery" is simulated by renaming `s_galleries` / `s_gallery_fields` for that clip; sGallery itself is installed |
| Generate into a document's gallery; job card line "Added to the gallery of document N" | 20–21 (real) |
| `plan_gallery_alt`: one analysis per gallery image, alt saved / kept / none on the card | 22 (real: all three "Alt text saved to the gallery") |
| The image and its alt text in sGallery's own Gallery tab and "Texts for file" dialog | 23 |
| "kept" (an existing alt text is not overwritten) | Mentioned in a caption in 22. All alts were cleared first, so only "saved" appears on screen |

## Not recorded, and why

| Feature | Reason |
|---|---|
| **Connect with ai.artur.work (OAuth2 + PKCE)** | Needs a live sign-in on ai.artur.work and the site's public host; the gateway only returns a key to that host (plugin README, "Known limits"). The buttons are shown in 02. |
| **Voice** (dictation `#ai-mic`, read-aloud `#ai-speak`) | Off by default (`features.voice` / `AIMAGE_VOICE`), and every use is paid audio. The buttons aren't rendered on a default install. |
| **AI agents (MCP, `aimage.*` tools on eMCP)** | Needs evolution-cms/emcp plus an external agent (Claude Code / Codex) holding an eMCP token. The tools proxy the same endpoints that the page uses in clips 12–24. This includes `aimage.job.models`, which switches models on an existing job. |
| **Delivery to aMount mounts / your own computer** | Needs aMount and an ai.artur.work profile with computer mounts. That is outside this demo site. |
| **Permissions** (`aimage` permission, file groups, `filemanager_path` confinement) | Needs a second, confined manager account. The admin-only demo shows the ceiling and the hidden CMS folders (03) but no confinement. |
| **Key encryption internals / lost secret** (AES-256-GCM, `AIMAGE_SECRET`, rotation, "key unreadable" state) | Server-side behaviour. The unreadable-key notice would mean destroying the secret file, which was left out. |
| **Balance alert / top-up** (`#ai-balance-alert`, `#ai-topup`) | Only appears when the real account balance is low. Not reproducible without a nearly empty account. |
| **Scheduler missing warning** | The demo runs a worker loop throughout, by design. |

## Notes from recording

- Every AI clip except 20–22 uses the mock gateway, and its images are labelled as such. The real clips used FLUX.1 schnell images with Claude Haiku planning (20), Claude Sonnet planning plus vision analysis (22), approval for every plan, at most 2 images per job, and a spend guard. Total real spend was about €0.11 of the €0.50 allowed.
- A step that makes several images (generation with n=4, variations with count=2) writes all the files but shows only the first one on its card (`views/partials/script.blade.php` ~1065, `src/Services/Jobs.php` ~340). Clips 14 and 24 therefore open the folder to show every file.
