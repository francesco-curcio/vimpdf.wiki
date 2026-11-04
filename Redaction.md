Redaction removes content from a PDF for good — not just covering it with a
black box. vimpdf never redacts the original: it always writes a new file.

## 1. Mark what to remove

Marks are red boxes. They're annotations like highlights: listed in `<C-a>`,
removable with `D` or `d`, undoable with `u`.

- **Some text:** select it (`v` + motions, or the mouse) and press `x`. The
  mark fits the text tightly, smaller than the selection, so it covers
  nothing more.
- **Every occurrence of a word or name:** search it (`/Name`), then
  `:redact-matches`.
- **An area** (a figure, an image, a signature): press `X`. A rectangle
  appears in the middle of the screen: `h` `j` `k` `l` move it, `H` `J` `K` `L`
  resize it (`10L` = ten steps wider), Enter marks it, Esc cancels. With the
  mouse, drag a new rectangle or drag the box to move it; double-click marks
  it. A mark can be moved later with `m` in the annotations panel.

**A mark on its own removes nothing.** It's a red box on top of the text: if
you save with `:w`, the text is still in the file, and anyone can copy it or
delete the box. vimpdf reminds you:

- after marking: *Marked for redaction — nothing is removed until :redact
  writes the redacted copy*;
- after every save while marks are left, in red: *Saved, but 2 redaction
  marks not applied: text still in the file. :redact removes it*;
- `:wq` refuses to quit while there are unsaved marks, so that warning isn't
  lost when the window closes. `:redact` first, or `:w` then `:q` to keep
  just the marks for later.

Saving the marks with `:w` is fine to continue later: only the
`-redacted.pdf` file from step 2 is safe to share.

## 2. Apply

`:redact` (or File → Apply redactions) writes `name-redacted.pdf` next to the
original — `:redact other-name.pdf` picks the name. Existing files are never
overwritten.

Under every mark, vimpdf removes the text, blanks image pixels, removes
vector drawings that are fully covered, and draws a black box.

Then vimpdf looks for the marked text in the rest of the file, ignoring case
and spaces (marks under three characters are skipped, as they'd match too
much):

- notes and other annotations that quote it are removed;
- outline titles that quote it become `[redacted]`, so the outline keeps its
  shape;
- document properties that quote it (title, author, keywords — see `:info`)
  are blanked, along with their XMP copy, a second XML version some PDFs
  carry.

The file is rewritten from scratch, so nothing removed stays hidden inside it.

## 3. Check

vimpdf reads the new file back and checks that no text is left under any
mark, then tells you the result, including what it removed, and opens the
redacted file.

**Then look through it yourself before sharing.** Search can only find real
text. These are invisible to it and need an area mark (`X`):

- labels inside figures (often drawn as shapes, not text),
- text inside images, and scanned pages.

Notes and properties that mention the content without quoting a mark word
for word stay. Form fields and attached files aren't looked at.
