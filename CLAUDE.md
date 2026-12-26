# PDF Marker

A PDF reader and annotator built as an installable web app (PWA). The owner is a PhD student who uses it on an Android tablet and a laptop for reading and marking up research papers, course material and other PDFs. It is hosted on GitHub Pages from this repository; there is no backend and no build step.

## Working with the owner

- Check in and confirm the plan before doing a large amount of work. Small fixes can go straight ahead.
- Test changes before reporting them done, and say plainly what was and wasn't tested (especially anything only testable on the real Android tablet).
- When files change, bump `VERSION` in `sw.js` (e.g. `pdf-marker-v8` to `pdf-marker-v9`) so installed copies update.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript in one file (about 2,000 lines), organised in commented sections (`/* ---------- name ---------- */`). |
| `sw.js` | Service worker: offline cache (network-first for the page, cache-first for the rest) and the Android share target (`POST ./share` stores the file in IndexedDB key `shared`, then redirects to `./?shared=1`). |
| `manifest.webmanifest` | Install manifest: name, icons, standalone display, share target for PDFs. |
| `pdf.min.js`, `pdf.worker.min.js` | pdf.js 3.11.174 (rendering, text, outline, links). |
| `pdf-lib.min.js` | pdf-lib 1.17.1 (writing marks into PDFs). |
| `icon-192.png`, `icon-512.png`, `icon-maskable.png` | App icons. |

Libraries are local copies so the app works offline. Keep them pinned.

## How the app is built (index.html)

- **Tabs.** Each open PDF is a tab object (`makeTab`) with its own pdf.js document, `pages`, `ink` (strokes by page), `objs` (pasted pictures, text boxes, sticky notes by page), undo/redo stacks, zoom, position (`pos`), back stack, text cache and group id (`gid`). `T` is the active tab. Tabs can be reordered by hold-and-drag and grouped (Chrome-style groups with name, colour, fold).
- **Rendering.** Pages are laid out with sizes remembered per tab (`tabsizes:` key), else assumed from page 1 and corrected in the background (`fixSizes`). A render queue draws the nearest pages first, two at a time, with a quick low-resolution pass and then a sharp one. Far-away pages free their canvases. Zooming out flows pages into a grid with as many per row as fit.
- **Layers per page:** pdf canvas, search hits, links, pasted objects, ink canvas (multiply blend). The ink canvas only takes pointer events while marking.
- **Marks.** Stroke types: `pen`, `hl` (freehand highlighter), `th` (text-snapping highlight with `rects` and `text`), plus `shape` (`line` with optional `arrow`, or `poly` for box or ellipse). All coordinates are normalised to page width and height.
- **Saving.** Every change saves at once to IndexedDB (`tabink:<id>`), then about 1.2 s later is written into the original file via the File System Access API when the tab has a file handle and write permission.
- **Inside the PDF**, each marked page gets content streams (wrapped in `q`/`Q`) that draw the marks as vectors (highlights use an ExtGState with 40% opacity and Multiply), images for pasted pictures and text boxes, and real PDF Text annotations for sticky notes. A page dictionary entry `/PDFMarkerInk` lists what was added (`Streams`, `Imgs`, `Annots`, `XNames`) and holds the editable data as JSON in `Data`. `strip()` removes all of that on open, so marks come back editable and never double up; `embed()` writes it.
- **Storage (IndexedDB database `pdf-marker`, store `kv`):** `session` (open tabs in order, groups, active tab, positions), `tabpdf:<id>` (clean PDF bytes, name, file handle), `tabink:<id>`, `tabsizes:<id>`, `tablm:<id>` (file lastModified, to notice outside edits), `recents`, `folders` (directory handles), `ink:<name>` (fallback lookup by file name), `shared`. Preferences (tool sizes and colours, colour meanings, reading mode, page layout) are in localStorage `pdfann:prefs`.

## Gestures and controls

- Double-tap a page: marker on or off. While marking, two fingers scroll and pinch; a quick two-finger tap toggles the eraser.
- Hold still at the end of a pen or highlighter stroke: it straightens into a line, box or circle; a line can become an arrow.
- Long-press one finger, then drag: copy that area as a screenshot. The camera button copies the whole screen. (Three-finger and two-finger-hold screenshots were removed on purpose: they clashed with Android's own screenshot gesture and with pinch-zoom.)
- Fast-scroll handle on the right edge while scrolling.
- Tools in the dock: text highlighter, freehand highlighter, pen, eraser, colours, size, undo, redo, sticky note, screenshot, crop screenshot, paste (pictures or text from the clipboard).
- Header: Home (recent files and folders), Open, Search, side panel (Contents, Pages, Notes with filters, colour meanings and summary export), zoom, menu (Light, Sepia, Dark reading; Auto, One, Two pages; copy page text; save an annotated copy).

## Testing

Tests so far have been Playwright scripts against a local `python3 -m http.server`, with Chrome in mobile and touch emulation (CDP `Input.dispatchTouchEvent` for gestures), a fake `showOpenFilePicker` to check writes into files, clipboard permissions granted, and `pdftoppm` or pypdf to check saved PDFs in another reader. Folder access and real Android behaviour cannot be fully tested this way.

## Roadmap (owner's choice of order still to be confirmed)

1. Sync across laptop, tablet and phone. Suggested: Google Drive (the owner's own storage) for PDFs and app data.
2. Library view: covers, collections, tags, stars, reading status, library-wide search.
3. Research tools: metadata from DOI, citations (APA, ACS, Nature, BibTeX), a summary card per paper, a linked notebook, a figure board, two papers side by side.
4. Laptop extras: keyboard shortcuts, right-click menus.
5. Annotation power: lasso select, blank note pages, stylus pressure, OCR for scanned PDFs.
6. Study and fun: flashcards from highlights, read aloud, EPUB, page merge and reorder, reading streaks.

As the app grows, consider splitting `index.html` into modules (still no build step needed, or a small one if the owner agrees).
