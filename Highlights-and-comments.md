vimpdf writes standard PDF annotations, so your highlights and comments show
up in Preview, Acrobat, Zotero and other viewers too.

## Highlight

1. Select text: `v` and move (`w`, `e`, `j`, `}`…), or `/words` then `v`, or
   `gv` and a label, or drag with the mouse.
2. Press `a` and a colour letter: `y` yellow, `g` green, `b` blue, `p` pink,
   `r` red, `o` orange. `aa` repeats the last colour.

With the mouse: right-click the selection → **Highlight** → colour.

## Comment

Select text and press `c`. A box opens: type, **Enter** saves (Shift+Enter
for a new line), **Esc** cancels. The text is highlighted with the comment
attached; a dot marks it, and hovering it shows the comment.

## Review and edit

`<C-a>` opens the annotations panel: every highlight, comment and redaction
mark in page order, with the text it covers.

- Enter jumps to it
- `e` edits the comment, `c` + letter changes the colour, `d` deletes
- `u` undoes (also in the document, repeatedly)

With the mouse: right-click an annotation → edit comment, change colour,
delete.

## Saving

Changes stay in memory until you save — `[+]` after the file name means
there's something unsaved.

- `:w` saves into the PDF. It appends the changes to the file, leaving the
  original bytes untouched.
- `:saveas ~/Papers/name.pdf` saves a copy and continues there; `:w copy.pdf`
  saves a copy and stays.
- `:q` won't quit with unsaved changes; `:wq` saves and quits, `:q!` throws
  them away. Closing the window warns you once.

If the file is a temporary copy from your browser, `:w` won't save there
(it could be deleted): use `:saveas`. See [[PDFs from the browser]].

## Your own colours

```toml
# ~/.config/vimpdf/config.toml
[highlight]
colors = { y = "#ffe066", g = "#8ce99a", t = "#63e6be" }  # any letters but 'a'
default = "y"        # colour used by c
author = "Your Name" # stored in each annotation
```
