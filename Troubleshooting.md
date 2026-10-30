## A key does nothing

- Some shortcuts never reach apps on macOS: the system keeps the F-keys
  (Mission Control, media keys), and global shortcuts you've set elsewhere
  win too. That's why the menus open with `gm` rather than F10. Rebind the key
  in the config if one of yours is taken.
- While a text box has focus (command line, comment box, toolbar page or zoom field),
  keys go to the text box.
- `?` shows what each key does right now, including your config.

## The page looks blurry for a moment

While zooming or scrolling very fast, vimpdf shows the previous rendering
scaled until the sharp one is ready (usually a few milliseconds; heavy
figures can take a fraction of a second).

## Copied text has odd characters

Text from formulas often comes out garbled: many PDFs store maths glyphs in
ways that don't map back to letters. Normal text, ligatures (ﬁ) and words
hyphenated across lines are cleaned up.

## Selection jumps around in a two-column paper

vimpdf follows the reading order in the PDF, repaired with some layout
heuristics. Unusual layouts can still jump; selecting with the mouse lets you
pick exactly.

## vimpdf doesn't show up in Open With

- macOS: relaunch Finder (option-right-click its Dock icon → Relaunch).
- Linux: run `scripts/install-linux.sh` once, then `kbuildsycoca6` (KDE) or
  log out and in.

For Firefox, see [[Installation]].

## The screen froze (Linux)

On KDE Plasma with an NVIDIA card, the whole desktop sometimes stopped
updating a few seconds after vimpdf reloaded a file (e.g. LaTeX recompiling
it) or when switching windows, and only came back once vimpdf was closed.
vimpdf now avoids this: on Linux it hands its frames to the desktop in
*mailbox* mode instead of waiting for vsync, wherever the window supports it
(Wayland; under X11 the NVIDIA driver doesn't, so vsync stays). Update vimpdf
if you still have an older version.

If the desktop freezes anyway:

1. Press `Ctrl+Alt+F3` and log in.
2. Run `pkill -x vimpdf`.
3. Press `Ctrl+Alt+F1` (or `F2`) to go back — no reboot needed.

Then please [report it](https://github.com/francesco-curcio/vimpdf/issues)
with the log (below). To try another mode, start vimpdf with
`VIMPDF_PRESENT_MODE` set to `vsync`, `mailbox`, `immediate` or `novsync`
(the mode in use is logged as "present mode").

## "Unsaved annotations" when quitting

`:w` saves them (or `:saveas` for a temporary copy), `:q!` discards them.
With several tabs, `:qa` (or closing the window) shows the tab that has
them; `:qa!` discards them in every tab.

## A file opens in the old window instead of a new one

That's on purpose: one vimpdf runs at a time and new files become tabs.
`vimpdf --new-window file.pdf` opens a separate window.

## Logs

Run from a terminal with logging:

```sh
RUST_LOG=vimpdf=debug vimpdf paper.pdf 2> ~/vimpdf.log
```

`vimpdf=trace` logs every command and key. Please include the relevant lines
when [opening an issue](https://github.com/francesco-curcio/vimpdf/issues).
