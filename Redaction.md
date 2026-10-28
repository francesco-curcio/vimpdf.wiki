Redaction removes content from a PDF for good — not just covering it with a
black box. vimpdf never redacts the original: it always writes a new file.

## 1. Mark what to remove

Marks are red boxes. They're annotations like highlights: listed in `<C-a>`,
removable with `D` or `d`, undoable with `u`.

- **Some text:** select it (`v` + motions, or the mouse) and press `x`.
- **Every occurrence of a word or name:** search it (`/Name`), then
  `:redact-matches`.
- **An area** (a figure, an image, a signature): press `X`. A rectangle
  appears in the middle of the screen: `h` `j` `k` `l` move it, `H` `J` `K` `L`
  resize it (`10L` = ten steps wider), Enter marks it, Esc cancels. With the
  mouse, drag a new rectangle or drag the box to move it; double-click marks
  it. A mark can be moved later with `m` in the annotations panel.

## 2. Apply

`:redact` (or File → Apply redactions) writes `name-redacted.pdf` next to the
original — `:redact other-name.pdf` picks the name. Existing files are never
overwritten.

Under every mark, vimpdf removes the text, blanks image pixels, removes
vector drawings that are fully covered, and draws a black box. The file is
rewritten from scratch, so nothing removed stays hidden inside it.

## 3. Check

vimpdf reads the new file back and checks that no text is left under any
mark, then tells you the result and opens the redacted file.

**Then look through it yourself before sharing.** Search can only find real
text. These are invisible to it and need an area mark (`X`):

- labels inside figures (often drawn as shapes, not text),
- text inside images, and scanned pages.

The document's properties (title, author, keywords — see `:info`) are not
changed.
