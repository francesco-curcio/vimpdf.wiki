The easiest way: **Edit → Settings…** (or `:settings`). Every option has a
control there and applies as you change it; hover a name for what it does,
↺ puts back the default, and `j` / `k`, `<C-d>` / `<C-u>`, `gg` / `G` scroll
it. **Save to config file** keeps what the window shows for next time:
every option that differs from the file is written, including what you
switched with `<C-r>`, `<C-t>` or `:set` (so to start in dark mode, turn it
on and Save). The rest of the file and its comments stay as they are.
**Cancel** or `Esc` undoes the changes made in the window. `Cmd+S`
(`Ctrl+S` on Linux) saves.

## Key bindings in the Settings window

**Edit → Key bindings…** (or `:keys`, or `gt` in the Settings window)
lists every command with its keys, for normal mode and visual mode (`v`
switches, `/` filters).

- **Add a key:** pick the command (`j` / `k`), press `a` or Enter (or click
  `+`), press the key or keys, then Enter. If the key is already taken, the
  page says which binding it would replace, before you confirm. Esc
  cancels.
- **Remove a key:** pick it with `h` / `l` and press `x`, or click it.
- **Back to the defaults:** `r` (or ↺) for one command, **Reset all** for
  everything.

Changes work at once. Save writes them as `[keys.normal]` /
`[keys.visual]` entries (only what differs from the defaults), and the
rest of the file stays as it is.

vimpdf reads `~/.config/vimpdf/config.toml` (on macOS and Linux). It doesn't create
one: `:config` (or Edit → Edit config file) creates it from the documented
example and opens it in your text editor. After editing, `:source` reloads it
— no restart needed.

A bad entry never stops vimpdf: it's reported in the status bar and the
default is kept.

The full list of options is in the
[configuration reference](https://github.com/francesco-curcio/vimpdf/blob/main/docs/configuration.md).
Some common changes:

## Look

```toml
[ui]
font_family = "JetBrains Mono"   # status bar, command line, help ("monospace" = the system's)
font_size = 15
menubar = false                  # gm still opens the menus
recolor = true                   # start in dark mode
recolor_keep_hue = false         # dark mode monochrome (default: keeps colours)
auto_reload = false              # don't reload when the file changes

[colors]
recolor_dark = "#1e1e2e"         # dark mode background
recolor_light = "#cdd6f4"        # dark mode text
```

## Windows

```toml
[ui]
single_instance = false   # every file opens in its own window, not a new tab
```

The default (`true`) adds files opened while vimpdf runs as tabs of the
window that's already open. Either way, a tab can move to a window of its
own with `:detach` and back with `:attach` (or right-click the tab).

```toml
[ui]
restore_tabs = false      # don't reopen the last session's tabs at launch

[mouse]
link_preview = false      # no popup when the pointer rests on a link
```

## Text boxes

```toml
[text]
size = 14            # font size of new text boxes (T)
color = "#1864ab"
```

## Scrolling and zoom

```toml
[scroll]
step = 80            # distance of j / k, in screen points
smooth = false

[zoom]
step = 1.2           # per + / -
default_fit = "page" # "width", "page" or "none"
```

## Keys

You can also edit bindings in the file. They use vim notation, and an empty
value unbinds a key. Punctuation goes as the character or by name: `<D-,>`
and `<D-Comma>` are the same key.

```toml
[keys.normal]
"<C-n>" = "next_page"
"<C-p>" = "prev_page"
"x" = "scroll_down 3"
"<C-w>" = "quit"         # Ctrl+W closes the tab (Cmd+W does on macOS)
"q" = ""                 # don't quit on q

[keys.visual]
"Y" = "yank"
```

Every command name is listed in the
[reference](https://github.com/francesco-curcio/vimpdf/blob/main/docs/configuration.md#commands);
`?` and the menus show your bindings.

## Trying things out

`:set` changes an option for the current session, with the same names:
`:set zoom.step 1.25`, `:set toolbar`, `:set nomenubar`.
