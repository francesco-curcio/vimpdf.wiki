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
  `:zoom 150` sets an exact zoom; so does the zoom % field in the toolbar
  (`<C-t>`): type a percentage and Enter.
- `<Tab>` opens the table of contents; `j`/`k` and Enter jump. Long
  titles wrap; `p` keeps it open beside the pages, `<` / `>` resize it.

## Tabs

- Every file opens in a tab: `:open other.pdf`, a double-click in Finder,
  a browser download, or `vimpdf other.pdf` in a terminal while vimpdf is
  running all add a tab to the window that's already open.
- `gt` / `gT` switch (`3gt` = tab 3, or `Cmd+3`; `Alt+3` on Linux), `q`
  (or `Cmd+W` on macOS) closes the tab, `Cmd+T` (or `:tabnew`) opens a new
  one, `:qa` quits.
- Want a document side by side with another? Right-click its tab → Move to
  new window (or `:detach`). It opens at the same page; Move to main window
  (`:attach`) puts it back. Save annotations first (`:w`): a tab with unsaved
  ones stays put.
- Rather have every file in its own window? See
  [Configuration](Configuration#windows).
- Quit with tabs open and they come back at the next launch, each where you
  left it (`ui.restore_tabs = false` turns that off). Only the tab on show
  opens right away, so a long session starts quickly; the others open when
  you first go to them.
- Started without a file, vimpdf shows your recent files: `j`/`k` and
  Enter, or the file's number.

## Searching and following references

- `/` searches (case-insensitive unless you type a capital); `n` / `N` go to
  the next / previous match.
- Rest the pointer on a citation, a figure or an equation reference: a
  popup shows where it leads, without leaving the page.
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
- `Y` copies a figure (or any area) as an image: draw the box (or adjust it
  with `h j k l` / `H J K L`), Enter, then paste it into your slides. It's
  300 dpi and in the original colours, even in dark mode.

## Annotating

- With a selection, `ay` highlights it yellow (`ag` green, `ab` blue, …); `c`
  adds a comment. A speech bubble next to the line shows there's a comment.
- `C` adds a sticky note anywhere, `T` writes text on the page: move the box
  with `h` `j` `k` `l`, Enter, type, Enter. Or right-click → Add note here.
- `D` deletes: type the label that appears on the annotation.
- `:w` saves everything into the PDF. See [[Highlights and comments]].

## Writing LaTeX

Keep your PDF open in vimpdf while you write: every time LaTeX recompiles
it, vimpdf reloads it in place and stays on the same page, at the same
zoom. It waits until the file has stopped changing (300 ms), so it never
shows a half-written PDF.

- `r` reloads by hand, also keeping your place.
- With unsaved annotations vimpdf doesn't reload, it tells you instead:
  `:w` saves them, `:e!` discards them and reloads.
- Its own `:w` doesn't trigger a reload.
- To turn it off: `auto_reload = false` under `[ui]` in the config.

## Finding your way

- `?` lists every key, including your own bindings.
- `gm` opens the menus (File / Edit / View) — each entry shows its key, so
  they double as a cheat sheet.
- `:` is the command line: `:12`, `:open other.pdf`, `:set toolbar`, `:q`.
  `Tab` completes commands and file paths (`:open ~/Pa` + `Tab`).

Next: the [[Keys]] cheat sheet, or [[Configuration]] to make it yours.
