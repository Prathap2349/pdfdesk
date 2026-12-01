# PDFDesk — PDF Workspace Pro

A fast, private, **100% client-side** PDF toolkit in a single standalone HTML file. All PDF processing happens directly in your browser — **your files never leave your device**.

## Live Deployment
- **GitHub Pages:** `https://prathap2349.github.io/pdfdesk/`
- **Local Usage:** Double-click `index.html` (or `pdf-merge-desk.html`) in any modern browser.

---

## Features
- **Merge PDF:** Combine PDFs and images in any order with drag-and-drop (Grid & Virtual List views for 700+ files), lazy thumbnails, rotation, page numbering, watermarks, URL/paste ordering, and folder-based ZIP merging.
- **Split PDF:** Split into individual pages, every *N* pages, odd/even, halves, or custom ranges with a visual page picker.
- **Organize PDF:** Reorder, rotate, duplicate, delete, crop, resize, or insert blank pages.
- **Smart Target-Size Compress:** Multi-pass adaptive compression toward custom MB/KB targets (`500 MB` down to `25 MB` or custom), lossless structure optimization, and before/after sample preview.
- **Convert PDF:** PDF to PNG/JPG (with page range support), PDF to Text, Images to PDF, and Text to PDF.
- **PDF Editor & Viewer:** Stamp text, draw signatures, place image overlays, add shapes/watermarks, search text, and inspect documents.
- **Metadata Editor:** Inspect file info and edit or clear Title, Author, Subject, Keywords, Creator, and Producer.
- **Smart Crop:** Visual draggable/resizable crop box with 8 corner/edge handles, zoom, undo, and non-destructive PDF `/CropBox` export across single, range, or all pages.
- **Security & Batch Tools:** AES-256 PDF protection, unlock, batch rename, batch compression (ZIP), visual compare, duplicate detector, and best-effort repair.
- **Workspace Usability:** Searchable All Tools menu (`/`), Command Palette (`Cmd/Ctrl+K`), right-click context menu, drag-anywhere importing, workspace auto-recovery, dark/light/system themes, and compact sidebar mode.

---

## Tech Stack
- Pure HTML5, CSS3, and Vanilla JavaScript (zero build step, zero backend)
- [pdf-lib](https://pdf-lib.js.org/), [PDF.js](https://mozilla.github.io/pdf.js/), [JSZip](https://stuk.github.io/jszip/)

---

## Deploy

### GitHub Pages
1. Open **Repository → Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select `main` and `/ (root)`, then click **Save**.

### Vercel
```bash
npx vercel --prod
```
