Every key below can be changed in the config (see [[Configuration]]); press
`?` in vimpdf to see the keys that are actually active. Notation: `<C-d>` is
Ctrl+d, `<C-F>` is Ctrl+Shift+f, `<S-Space>` is Shift+Space. A number before
a key repeats it (`5j`, `3J`, `12G`).

## Normal mode

| Keys | Action |
| --- | --- |
| `j` `k` / `h` `l` | Scroll down / up / left / right |
| `<C-d>` `<C-u>` | Half a screen down / up |
| `<C-f>` `<C-b>`, `Space` `<S-Space>` | A screen down / up |
| `J` `K` | Next / previous page |
| `gg` `G` | First page / end; `12G` = page 12 |
| `+` `-` `=` | Zoom in / out / 100 % |
| `s` `a` | Fit width / fit page |
| `/` `n` `N` | Search, next / previous match |
| `f` / `yf` | Follow a link / copy its address (type the label) |
| `gp` | Preview a link in a popup: scroll keys scroll it, `<Tab>` picks a link in it, Enter follows, `Esc` closes |
| `<C-o>` `<C-i>` | Back / forward through jumps |
| `m`*x* / `'`*x* | Set mark *x* / go to it; `''` back to the last jump |
| `v` `V` `gv` | Select text: from the match or screen top, whole lines, from a labelled word |
| `u` | Undo the last annotation change |
| `X` | Mark an area for redaction |
| `Y` | Copy an area as an image (300 dpi): draw the box, Enter |
| `C` | Add a sticky note |
| `T` | Add a text box (text written on the page) |
| `D` | Delete an annotation (type its label) |
| `<C-a>` | Annotations panel |
| `<Tab>` | Table of contents |
| `<C-r>` | Dark mode (recolor; colours keep their hue) |
| `gm` | Menus |
| `<C-t>` | Toolbar (zoom %, fit, page number: the zoom and page fields take a value + Enter) |
| `<C-F>` | Fullscreen: hides the menu bar, tab bar and toolbar, keeps the status bar |
| `r` | Reload the file (it also reloads by itself when the file changes) |
| `:` | Command line |
| `?` | Help |
| `Esc` | Cancel / clear |
| `q`, `Cmd+W` (macOS) | Close the tab (the last one quits) |
| `Cmd+T` (macOS), `:tabnew` | New tab with the start page and recent files |
| `gt` / `gT` | Next / previous tab; `3gt` = tab 3 |
| `Cmd+1`…`Cmd+9` (Linux: `Alt+1`…) | Tab 1…9 |
| `<C-PageDown>` / `<C-PageUp>` | Next / previous tab |

## Selecting text (visual mode)

| Keys | Action |
| --- | --- |
| `h` `l` `j` `k` | Move by character / line |
| `w` `b` `e` | Next word / previous word / end of word |
| `0` `$` | Start / end of line |
| `{` `}` | Start / end of paragraph |
| `o` | Jump to the other end of the selection |
| `v` `V` | Character / line selection (again to leave) |
| `y` | Copy |
| `a`*letter* | Highlight in that colour (`aa`: last colour) |
| `c` | Highlight and comment |
| `x` | Mark for redaction |
| `*` | Search for the selection |
| `Esc` | Leave |

## Panels and menus

| Where | Keys |
| --- | --- |
| Table of contents (`<Tab>`) | `j` `k`, `g` `G`, `<C-d>` `<C-u>`, Enter jumps, `p` keeps it open beside the pages, `<` `>` width, `Esc` closes |
| Start page (no document, `:tabnew`) | `j` `k` and Enter, or `1`…`9`, open a recent file; `:open`, `?`, `q` as usual |
| Annotations (`<C-a>`) | `j` `k`, Enter jumps, `e` edit, `c`*letter* recolour, `m` move, `+` `-` text size, `d` delete, `u` undo, `Esc` |
| Menus (`gm`) | `h` `l` switch menu, `j` `k` move, Enter / `l` open, `Esc` close, underlined letter runs an entry |
| Link / word / delete labels (`f`, `gv`, `D`) | type the label; `Esc` cancels |
| Placing a box (`X`, `C`, `T`, `m`) | `h` `j` `k` `l` move, `H` `J` `K` `L` resize (text box: `H` `L` width, `+` `-` size), Enter confirms, `Esc` cancels; drag with the mouse, double-click confirms |
| Comment / note / text box | Enter saves, Shift+Enter new line, `Esc` cancels; Delete button when editing |

## Command line

`Tab` completes command names, option names after `:set`, and file paths
after `:open`, `:e`, `:tabe`, `:w`, `:saveas` and `:redact` (folders and PDFs;
relative to the open document's folder; `~` works). The first `Tab`
completes as far as the matches agree and lists them; more `Tab`s step
through them, `Shift+Tab` back. Up / Down browse the history.

`:12` go to page · `:zoom 150` zoom to 150 % · `:open file` new tab · `:e file` replace this one ·
`:tabnew` start page · `:tabn [n]` · `:tabp` · `:detach` tab to a new
window · `:attach` tab to the main window · `:w` save annotations ·
`:saveas file` · `:w file` save a copy · `:wq` · `:q` close tab · `:q!` ·
`:qa` quit · `:qa!` · `:e!` discard changes ·
`:set option value` · `:settings` settings window · `:keys` key bindings · `:source` reload
config · `:config` edit it ·
`:annotations` · `:annotated` · `:redact-matches` · `:redact` · `:info` ·
`:help`

## Mouse

Scroll, pinch or `Cmd`+scroll to zoom (`Ctrl`+scroll on Linux), click
links, drag to select, double/triple-click for word/line, `Shift`+click to
extend, `Alt`+drag to pan. Rest the pointer on an internal link to preview
where it leads. Drag the scrollbar on the right (it shows the
page number) or click its track to jump; View → Scrollbar hides it. Click a comment bubble, note or text box to edit
it; drag a note or text box to move it. Right-click for a menu: delete,
copy, highlight, comment, add a note or text here, move, colour, links.
