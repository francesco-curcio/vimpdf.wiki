## A key does nothing

- Some shortcuts never reach apps on macOS: the system keeps the F-keys
  (Mission Control, media keys), and global shortcuts you've set elsewhere
  win too. That's why the menus open with `gm` rather than F10. Rebind the key
  in the config if one of yours is taken.
- While a text box has focus (command line, comment box, toolbar page field),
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

Once, on KDE Plasma with an NVIDIA card, the whole screen stopped updating
while vimpdf was open (the pointer still moved). The cause isn't known yet.
Before rebooting, try `Ctrl+Alt+F3` and then `Ctrl+Alt+F1` (or `F2`): the
redraw usually brings the desktop back; from that console, `pkill vimpdf`
works too. If it happens again, try running vimpdf on the integrated GPU —
`WGPU_POWER_PREF=low vimpdf paper.pdf` — and please
[report it](https://github.com/francesco-curcio/vimpdf/issues) with a log
(below).

## "Unsaved annotations" when quitting

`:w` saves them (or `:saveas` for a temporary copy), `:q!` discards them.

## Logs

Run from a terminal with logging:

```sh
RUST_LOG=vimpdf=debug vimpdf paper.pdf 2> ~/vimpdf.log
```

`vimpdf=trace` logs every command and key. Please include the relevant lines
when [opening an issue](https://github.com/francesco-curcio/vimpdf/issues).
