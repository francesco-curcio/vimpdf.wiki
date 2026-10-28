A five-minute tour. Open a paper:

```sh
vimpdf paper.pdf
```

## Moving around

- `j` / `k` scroll a little, `<C-d>` / `<C-u>` half a screen, `Space` /
  `<S-Space>` a whole screen. The trackpad works too.
- `J` / `K` jump to the next / previous page, `gg` / `G` to the start / end.
- Counts work like in vim: `5j`, `3J`, `12G` (page 12).
- `+` / `-` zoom, `=` is 100 %, `s` fits the width, `a` fits the page. Pinch
  or `Cmd`+scroll (`Ctrl`+scroll on Linux) zoom where the pointer is.
- `<Tab>` opens the table of contents; `j`/`k` and Enter jump.

## Searching and following references

- `/` searches (case-insensitive unless you type a capital); `n` / `N` go to
  the next / previous match.
- `f` puts a short label on every link on screen — type it to follow the link
  (a citation, a figure reference…).
- `<C-o>` jumps back to where you were before; `<C-i>` forward again. Read a
  reference, `<C-o>`, and you're back mid-sentence.
- `ma` marks a spot as `a`; `'a` comes back to it.

## Selecting and copying

- `v` starts selecting at the current search match (so `/some words` then `v`)
  or at the top of the screen; move with `w`, `e`, `j`, `}` (end of paragraph)…
- `y` copies. Paragraphs come out clean: lines joined, hyphenated words
  repaired.
- Or just drag with the mouse; double-click a word, triple-click a line.

## Annotating

- With a selection, `ay` highlights it yellow (`ag` green, `ab` blue, …); `c`
  adds a comment. A speech bubble next to the line shows there's a comment.
- `C` adds a sticky note anywhere, `T` writes text on the page: move the box
  with `h` `j` `k` `l`, Enter, type, Enter. Or right-click → Add note here.
- `D` deletes: type the label that appears on the annotation.
- `:w` saves everything into the PDF. See [[Highlights and comments]].

## Finding your way

- `?` lists every key, including your own bindings.
- `gm` opens the menus (File / Edit / View) — each entry shows its key, so
  they double as a cheat sheet.
- `:` is the command line: `:12`, `:open other.pdf`, `:set toolbar`, `:q`.

Next: the [[Keys]] cheat sheet, or [[Configuration]] to make it yours.
