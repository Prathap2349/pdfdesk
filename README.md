# PDFDesk — Private Client-Side PDF Suite

**PDFDesk** is a fast, private, **100% client-side** PDF workspace delivered in a single standalone HTML file (`index.html`). Every operation—merging, splitting, compressing, editing, OCR, form filling, cropping, and Bates numbering—runs locally in your browser. **Your files never leave your device.**

---

## Key Highlights

- **Zero Server Uploads:** No backend, no accounts, no telemetry, and no file transfers.
- **Single-File Architecture:** Pure HTML5, CSS3, and Vanilla JavaScript with zero build step.
- **High-DPI & Unified Editor:** Built on `PDF.js 3.11.174`, `pdf-lib 1.17.1`, and `JSZip 3.10.1` with crisp `devicePixelRatio` rendering.
- **Dark & Light Themes:** Black-and-gold dark workspace and warm ivory light theme, plus system theme sync and accessibility controls.
- **Shareable & Embeddable:** Direct `#tool` URL hashes (e.g., `#merge`, `#editor`, `#forms`) and `?simple=1` embed mode.

---

## Features

### Organize
- **Merge PDF (`#merge`):** Combine PDFs and images with drag-and-drop Grid and Virtual List views (built for 700+ files), lazy thumbnails, per-file rotation, page numbering, watermarks, sort/deduplicate/reverse, paste-order, and folder ZIP import.
- **Split PDF (`#split`):** Extract custom page ranges, split every *N* pages, split odd/even, or pick pages visually.
- **Organize PDF (`#organize`):** Reorder pages, tap-to-rotate, auto-fix upside-down pages, insert blank pages, resize pages, and crop margins with **visual drag handles + one-click Auto-trim**.

### Optimize
- **Smart Target-Size Compress (`#compress`):** Adaptive multi-pass compression toward custom MB/KB targets (`500 MB` down to `25 MB` or custom), lossless structure optimization, cancel support, and before/after sample page verification.

### Convert & Scan
- **Convert PDF (`#convert`):**
  - **PDF to Images:** Export PNG/JPG across all pages or custom ranges (`1-3, 5`) as a ZIP archive.
  - **PDF to Text / Markdown / Word:** Extract searchable text and download as `.txt`, `.md`, or best-effort `.docx` (generated client-side via `JSZip`).
  - **Images to PDF & Text to PDF:** Combine photos or plain text into formatted PDFs.
- **Scan to PDF:** Capture or upload page photos with automatic crop/contrast cleanup.

### Edit, Read, OCR & Forms
- **PDF Editor (`#editor`):**
  - **Unified Select & Edit Mode:** Always-on transparent `pdf.js` text layer for native drag/double-click/triple-click selection alongside draggable annotations.
  - **Word-Level & Line-Level Editing:** Single-click a word for the floating action bar (**Edit**, **Copy**, **Highlight**, **Underline**, **Strike**, **Delete**); double-click to edit one word (`Shift + double-click` for the whole run).
  - **Smart Background Cover & Before/After:** Samples a ring of pixels outside the word box, warns on non-flat backgrounds, includes a manual colour picker + eyedropper, a **Before / After** toggle, and an optional **Remove original text permanently** flatten mode.
  - **Unicode & Font Support:** Lazy-loads `@pdf-lib/fontkit` and Noto Sans subsets for Latin, Tamil, Devanagari, Arabic, and CJK scripts on export (with crisp image fallback when offline).
  - **Rich Annotations:** Properties panel (font, size, colour, B/I/U, L/C/R align, opacity, rotation, forward/back, lock), drawn/typed/saved signatures, image overlays, URL & internal-page Link annotations, Bookmarks/Outline editor, and `Ctrl/Cmd+V` clipboard paste for text and screenshots.
- **Client-Side OCR:** Lazy-loads `Tesseract.js 5.1.1` on demand for scanned/image-only PDFs, adding an invisible selectable text layer.
- **Fill PDF Forms (`#forms`):** Detects AcroForm text fields, checkboxes, and dropdowns, with optional form flattening on export.
- **PDF Viewer (`#view`):** High-DPI page canvas with selectable text layer, `Ctrl/Cmd+F` multi-page Find with highlights, **Copy text / Copy page / Copy all**, and **Read aloud** (`speechSynthesis`).
- **Metadata Editor (`#metadata`):** Inspect file info and edit or clear Title, Author, Subject, Keywords, Creator, and Producer.
- **Smart Crop (`#crop`):** Interactive 8-handle visual crop box with zoom, undo, and non-destructive `/CropBox` export.

### Security & Batch Utilities (`#batch`)
- **Bates Numbering:** Sequential legal/archival numbering with custom prefix, start number, zero-padding, position, font, and size.
- **Batch Rename & Batch Compress:** Process multiple PDFs locally and download as a ZIP.
- **Visual Compare, Repair, Duplicate Detector & Auto-Rotation:** Side-by-side pixel diff, tolerant PDF structure repair, perceptual duplicate-page detection, and orientation alignment.

### Workflow & Productivity
- **Tool Chaining:** Pass the output of any tool directly into **Compress**, **Edit & sign**, **Fill Forms**, **Split**, **Organize**, **Metadata**, or **Crop** with step history and per-step undo.
- **Command Palette (`Ctrl/Cmd+K`) & All Tools (`/`):** Instant keyboard-driven navigation across all tools and actions.
- **Workspace Auto-Recovery:** Restores merge order and tool settings safely via `localStorage`.

---

## Tech Stack

| Library | Version | Purpose |
| --- | --- | --- |
| [pdf-lib](https://pdf-lib.js.org/) | `1.17.1` | PDF creation, modification, forms, links, and metadata |
| [PDF.js](https://mozilla.github.io/pdf.js/) | `3.11.174` | High-DPI page rendering, text layer, and outline extraction |
| [JSZip](https://stuk.github.io/jszip/) | `3.10.1` | Batch ZIP archives and client-side `.docx` generation |
| [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) | `1.1.1` | Custom/Unicode TTF/WOFF font embedding (with Noto Sans) |
| [Tesseract.js](https://tesseract.projectnaptha.com/) | `5.1.1` | Lazy-loaded client-side OCR for scanned PDFs |

---

## Quick Start & Deployment

### Run Locally
Open `index.html` directly in Safari, Chrome, Edge, or Firefox, or serve it with any static HTTP server:
```bash
npx serve .
```

### Deploy to GitHub Pages
1. Push this repository to GitHub (`main` branch).
2. Open **Repository → Settings → Pages**.
3. Set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.

### Deploy to Vercel
```bash
npx vercel --prod
```

---

## Known Limitations
- **PDF/A Conformance:** Strict PDF/A-1b/2b archival export (embedded ICC output intents and validated XMP schemas) is intentionally not included because `pdf-lib` cannot guarantee compliant PDF/A streams client-side.
- **DOCX / Markdown Export:** Best-effort text extraction; complex multi-column layouts and tables may differ from the original PDF.
- **External Libraries:** Requires network access on first load to fetch pinned CDN libraries (`cdnjs.cloudflare.com` / `cdn.jsdelivr.net`).
