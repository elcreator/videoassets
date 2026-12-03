# aIMage in action

These clips were recorded in a real Evolution CMS 3.5.12 (Docker, PHP 8.4, sqlite) with aIMage installed, plus [sGallery](https://github.com/Seiger/sGallery) for the gallery clips. The demo site has generated sample images in `assets/images` (products, team portraits, blog, banners) and a document "Spring collection" with an sGallery gallery.

The AI clips come in two kinds:

- **Clips 12–19 and 24** use a **local mock gateway**. It speaks the ai.artur.work API, serves the plugin's own captured model catalogue, scripts the planner, and draws the images with GD, so every mock image is stamped "local mock gateway". aIMage itself, its background worker and its file handling are real.
- **Clips 20–22** run against the **real ai.artur.work gateway** with a site-wide key, using FLUX.1 schnell for images, Claude Haiku planning in 20 and Claude Sonnet planning in 22 (with Haiku the alt-text plan was queued twice). The key is never shown. The account balance is hidden.

### 1. Open the module
aIMage lives under Modules and opens on a choice: the AI workbench, which needs a key, or the image editor, which needs none.

[![Open the module](01-open-module.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/01-open-module.mp4)

### 2. The key panel
Without a key, the workbench shows the key panel. From there you can Connect with ai.artur.work (OAuth2 + PKCE), connect a site-wide key, or paste a key, which is stored encrypted.

[![The key panel](02-key-panel.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/02-key-panel.mp4)

### 3. The scoped file browser
Browse… shows only what this manager may see: folders, thumbnails and file details, up to the `assets/` ceiling. The CMS's own folders are never listed.

[![The scoped file browser](03-file-browser.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/03-file-browser.mp4)

### 4. Pick a results folder
You can type the results folder or pick it in the browser with "Put results here". A folder that doesn't exist yet is created on the first save.

[![Pick a results folder](04-results-folder-picker.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/04-results-folder-picker.mp4)

### 5. Image editor: crop, rotate, save a copy
This clip opens a site image in Painterro full screen, selects an area, crops it, rotates, undoes the rotation and saves `photo-edited.jpg` next to the original.

[![Image editor: crop, rotate, save a copy](05-editor-open-from-site-crop-rotate-save.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/05-editor-open-from-site-crop-rotate-save.mp4)

### 6. Image editor: shapes, arrows, brush, text, undo/redo
This clip draws rectangles, ellipses, arrows, lines, a free brush stroke and text on a product photo, uses undo and redo, and saves a copy.

[![Image editor: shapes, arrows, brush, text, undo/redo](06-editor-draw-shapes-text-undo.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/06-editor-draw-shapes-text-undo.mp4)

### 7. Image editor: pixelate, fill, resize
This clip pixelates a face, fills the background with a colour and resizes the image to 320 px wide while keeping the ratio.

[![Image editor: pixelate, fill, resize](07-editor-blur-fill-resize.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/07-editor-blur-fill-resize.mp4)

### 8. Upload a file from your computer
A file from your computer opens in the editor and is saved into the editor's upload folder, which is created if it is missing.

[![Upload a file from your computer](08-editor-upload-from-computer.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/08-editor-upload-from-computer.mp4)

### 9. A blank canvas
This clip sketches on an empty page and saves it as a PNG in `assets/images/sketches`.

[![A blank canvas](09-editor-blank-canvas.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/09-editor-blank-canvas.mp4)

### 10. Full screen on and off
The editor opens full screen. The corner button toggles it, and closing the editor also leaves full screen.

[![Full screen on and off](10-editor-fullscreen-toggle.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/10-editor-fullscreen-toggle.mp4)

### 11. Edit straight from the file preview
Every image in the file preview has an Edit image button. The edited copy is saved next to the original.

[![Edit straight from the file preview](11-edit-from-file-preview.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/11-edit-from-file-preview.mp4)

### 12. Model picker with cost and time estimates (mock)
For each image or text model the workbench shows the price and the expected time, says where each figure comes from, offers per-model controls and prices each variant.

[![Model picker with cost and time estimates](12-ai-model-picker-estimate.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/12-ai-model-picker-estimate.mp4)

### 13. A question, then a priced plan (mock)
A plain-language request gets a question back where it is ambiguous. The result is then a plan of 6 steps and 24 images, priced up front, which waits for approval because it costs more than €5.

[![A question, then a priced plan](13-ai-question-and-plan.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/13-ai-question-and-plan.mp4)

### 14. Approve, watch progress, open the results (mock)
After approval, the background worker runs the plan a slice at a time and the result cards fill in. Clicking a result opens the browser where the file landed.

[![Approve, watch progress, open the results](14-ai-approve-progress-results.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/14-ai-approve-progress-results.mp4)

### 15. Edit existing images: before and after (mock)
The planner lists the real files and queues one edit per photo. The results appear next to the originals, which are never overwritten, and each result opens in the editor for a final touch.

[![Edit existing images: before and after](15-ai-edit-before-after.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/15-ai-edit-before-after.mp4)

### 16. Upscale with an asynchronous provider (mock)
The upscaler is chosen in configuration. Each step is parked while the provider works and is checked once on a later worker slice. The results are written as new `-x2` files.

[![Upscale with an asynchronous provider](16-ai-upscale-polling.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/16-ai-upscale-polling.mp4)

### 17. Alt text, colours and focal point (mock)
Image analysis is token-billed, so the workbench asks for approval first. The clip shows alt text ready to copy, the dominant colours and a focal point marked on each image, and no file is changed.

[![Alt text, colours and focal point](17-ai-alt-text-analysis.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/17-ai-alt-text-analysis.mp4)

### 18. Cancel a running task (mock)
Cancel stops a running task: no further steps are sent, and images already saved are kept.

[![Cancel a running task](18-ai-cancel-job.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/18-ai-cancel-job.mp4)

### 19. Without sGallery, no gallery tools (mock)
On a site without sGallery's tables, aIMage doesn't offer the planner its gallery tools. When asked for gallery alt text, the planner says so and asks what to do instead of guessing.

[![Without sGallery, no gallery tools](19-ai-gallery-tools-need-sgallery.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/19-ai-gallery-tools-need-sgallery.mp4)

### 20. Real gateway: generate an image for a document's gallery
A real planner turns "generate 1 image … and add it to the gallery of document 2" into a one-step plan. The plan is priced at €0.00 (FLUX.1 schnell) and approved by hand, and then the worker sends the step to the provider.

[![Real gateway: generate an image for a document's gallery](20-real-generate-plan-and-approve.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/20-real-generate-plan-and-approve.mp4)

### 21. Real gateway: the result, added to the sGallery gallery
A minute later the task is done. The real FLUX image is in `assets/images/spring`, and the job card's gallery line reads "Added to the gallery of document 2".

[![Real gateway: the result, added to the sGallery gallery](21-real-generate-result-in-gallery.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/21-real-generate-result-in-gallery.mp4)

### 22. Real gateway: alt text for a whole sGallery gallery
"Write alt text for every image in the gallery of document 2" becomes one analysis per gallery image. A real vision model writes the alt texts and saves them into sGallery, and each card reads "Alt text saved to the gallery".

[![Real gateway: alt text for a whole sGallery gallery](22-real-sgallery-alt-text.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/22-real-sgallery-alt-text.mp4)

### 23. The result in sGallery's own Gallery tab
This clip opens document 2 in the manager. sGallery's Gallery tab shows the generated image, and sGallery's own "Texts for file" dialog shows the alt text aIMage wrote.

[![The result in sGallery's own Gallery tab](23-sgallery-tab-shows-results.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/23-sgallery-tab-shows-results.mp4)

### 24. Variations of existing images (mock)
With a model that supports variations (FLUX.1 Depth Pro), each portrait gets its own step with two variations. Both files are written to the results folder, and the card shows the first one.

[![Variations of existing images](24-ai-variations.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aIMage/24-ai-variations.mp4)

## Screenshots

![The key panel](screenshots/01-key-panel.png)
![The scoped file browser with file details](screenshots/02-file-browser.png)
![Annotating an image in the editor](screenshots/03-editor-annotate.png)
![Model picker with cost and time estimates](screenshots/04-model-picker.png)
![A priced plan waiting for approval](screenshots/05-awaiting-approval.png)
![A finished generation job](screenshots/06-job-results.png)
![Edits shown before and after](screenshots/07-before-after.png)
![Real gateway: the result added to an sGallery gallery](screenshots/08-real-gallery-job.png)
![sGallery's Texts for file dialog with the alt text aIMage wrote](screenshots/09-sgallery-alt.png)
![Variations of the team portraits](screenshots/10-variations.png)
