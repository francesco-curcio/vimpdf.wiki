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
| `<C-o>` `<C-i>` | Back / forward through jumps |
| `m`*x* / `'`*x* | Set mark *x* / go to it; `''` back to the last jump |
| `v` `V` `gv` | Select text: from the match or screen top, whole lines, from a labelled word |
| `u` | Undo the last annotation change |
| `X` | Mark an area for redaction |
| `<C-a>` | Annotations panel |
| `<Tab>` | Table of contents |
| `<C-r>` | Dark mode (recolor) |
| `gm` | Menus |
| `<C-t>` | Toolbar |
| `<C-F>` | Fullscreen |
| `r` | Reload the file |
| `:` | Command line |
| `?` | Help |
| `Esc` | Cancel / clear |
| `q` | Quit |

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
| Table of contents (`<Tab>`) | `j` `k`, `g` `G`, `<C-d>` `<C-u>`, Enter jumps, `Esc` closes |
| Annotations (`<C-a>`) | `j` `k`, Enter jumps, `e` edit comment, `c`*letter* recolour, `d` delete, `u` undo, `Esc` |
| Menus (`gm`) | `h` `l` switch menu, `j` `k` move, Enter / `l` open, `Esc` close, underlined letter runs an entry |
| Link / word labels (`f`, `gv`) | type the label; `Esc` cancels |
| Redaction area (`X`) | `h` `j` `k` `l` move, `H` `J` `K` `L` resize, Enter marks, `Esc` cancels |
| Comment box | Enter saves, Shift+Enter new line, `Esc` cancels |

## Command line

`:12` go to page · `:open file` · `:w` save annotations · `:saveas file` ·
`:w file` save a copy · `:wq` · `:q` · `:q!` · `:e!` discard changes ·
`:set option value` · `:source` reload config · `:config` edit it ·
`:annotations` · `:annotated` · `:redact-matches` · `:redact` · `:info` ·
`:help`

## Mouse

Scroll, pinch or `Cmd`+scroll to zoom, click links, drag to select,
double/triple-click for word/line, `Shift`+click to extend, `Alt`+drag to pan,
right-click for a menu (copy, highlight, comment, links, annotations).
