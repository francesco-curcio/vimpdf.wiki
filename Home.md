**vimpdf** is a keyboard-driven, vim-style PDF viewer for reading papers,
written in Rust on top of [MuPDF](https://mupdf.com/). Everything works from
the keyboard; the mouse works too when you want it.

- Continuous scrolling with vim motions and counts (`j`, `<C-d>`, `5J`, `12G`)
- Sharp rendering at any zoom, fit width / fit page, dark mode that keeps colours
- Fast search, link hints (`f`) and a jump list to come back from citations
- Select and copy text with a vim visual mode, or the mouse
- Highlights, comments, sticky notes and text written on the page, saved
  into the PDF
- Redaction (censoring) into a new file
- Tabs (`gt` / `gT`), and a start page with your recent files
- File / Edit / View menus that you can drive from the keyboard too
- Remembers where you were in every paper
- Reloads by itself when the file changes (e.g. LaTeX recompiles it),
  keeping your place

## Pages

- [[Installation]] — build it, install the app, use it from Firefox
- [[Getting started]] — a five-minute tour
- [[Keys]] — cheat sheet of every key
- [[Highlights and comments]] — also sticky notes, text boxes, deleting
- [[Redaction]] — censoring a document safely
- [[PDFs from the browser]] — downloads, temporary copies, your place
- [[Configuration]] — the config file in practice
- [[Troubleshooting]]

The reference documentation lives in the repository:
[README](https://github.com/francesco-curcio/vimpdf#readme),
[configuration reference](https://github.com/francesco-curcio/vimpdf/blob/main/docs/configuration.md),
[architecture](https://github.com/francesco-curcio/vimpdf/blob/main/docs/architecture.md).

vimpdf runs on macOS (Apple Silicon) and Linux (Wayland and X11, tested on
Arch Linux with KDE Plasma) — see [[Installation]].
