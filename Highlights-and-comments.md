vimpdf writes standard PDF annotations, so your highlights, comments, notes
and text show up in Preview, Acrobat, Okular, Zotero and other viewers too.

## Highlight

1. Select text: `v` and move (`w`, `e`, `j`, `}`…), or `/words` then `v`, or
   `gv` and a label, or drag with the mouse.
2. Press `a` and a colour letter: `y` yellow, `g` green, `b` blue, `p` pink,
   `r` red, `o` orange. `aa` repeats the last colour.

With the mouse: right-click the selection → **Highlight** → colour.

The selection shows as one solid block, like Okular's: the lines touch, and
lines it runs through reach the edge of the column. A highlight covers the
full height of each line, so highlighted lines join up without stripes, but
it stays as wide as the text itself.

## Comment

Select text and press `c`. A box opens: type, **Enter** saves (Shift+Enter
for a new line), **Esc** cancels. The text is highlighted with the comment
attached.

A **speech bubble** in the highlight's colour, just before the line, shows
that a highlight has a comment. Hover the bubble (or the highlight) to read
it; click the bubble to edit it.

## Sticky notes

A note can go anywhere on the page, not only on text.

- **Keyboard:** `C` puts a note in the middle of the screen. Move it with
  `h` `j` `k` `l` (`10l` = ten steps), press **Enter**, type the note,
  **Enter** again to save. **Esc** cancels.
- **Mouse:** right-click where you want it → **Add note here**, type, Enter.

Hover a note to read it, click it to edit it, drag it to move it.

## Text on the page

A text box writes text directly on the page, like a typed margin note.

- **Keyboard:** `T` places a box: `h` `j` `k` `l` move it, `H` / `L` make it
  narrower / wider, `+` / `-` change the font size. **Enter**, type the text,
  **Enter** to save.
- **Mouse:** right-click → **Add text here**; or, after `T`, drag across the
  page to set where the box starts and how wide it is.

The text wraps at the box's width and the box grows to fit it. Click a text
box to edit it, drag it to move it. In the annotations panel `+` / `-`
change its size and `c` + letter its colour. New boxes use the size and
colour from the config:

```toml
[text]
size = 12
color = "#c92a2a"
```

## Review and edit

`<C-a>` opens the annotations panel: every highlight, comment, note, text box
and redaction mark in page order, with the text it covers.

- Enter jumps to it
- `e` edits the comment (or the note's / text box's text)
- `c` + letter changes the colour
- `m` moves a note, text box or redaction mark (`h` `j` `k` `l`, Enter)
- `+` / `-` change a text box's font size
- `d` deletes, `u` undoes (also in the document, repeatedly)

With the mouse: right-click an annotation → delete, delete comment, edit,
move, change colour or text size.

## Deleting

- **`D`** puts a label on every annotation on screen — type one to delete it.
- **Right-click** an annotation → **Delete** (the first entry).
- **Only the comment**, keeping the highlight: right-click → **Delete
  comment**, or the **Delete comment** button in the comment box.
- The box for a note or text box has a **Delete** button too.
- `d` in the annotations panel.

`u` brings back anything deleted.

## Saving

Changes stay in memory until you save — `[+]` after the file name means
there's something unsaved.

- `:w` saves into the PDF. It appends the changes to the file, leaving the
  original bytes untouched.
- `:saveas ~/Papers/name.pdf` saves a copy and continues there; `:w copy.pdf`
  saves a copy and stays, and won't replace an existing file (`:w! copy.pdf`
  does). `Tab` completes the folder names as you type. If
  the folder doesn't exist yet, vimpdf asks before creating it (`y` creates
  it and saves, any other key cancels), so a typo in the path is caught.
- `:q` won't close the tab with unsaved changes; `:wq` saves and closes it,
  `:q!` throws them away. Closing the window warns you once.

If the file is a temporary copy from your browser, `:w` won't save there
(it could be deleted): use `:saveas`. See [[PDFs from the browser]].

## Your own colours

```toml
# ~/.config/vimpdf/config.toml
[highlight]
colors = { y = "#ffe066", g = "#8ce99a", t = "#63e6be" }  # any letters but 'a'
default = "y"        # colour used by c, and by sticky notes
author = "Your Name" # stored in each annotation
```
