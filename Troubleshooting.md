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

## vimpdf doesn't show up in Finder's Open With

Relaunch Finder (option-right-click its Dock icon → Relaunch). For Firefox,
see [[Installation]].

## "Unsaved annotations" when quitting

`:w` saves them (or `:saveas` for a temporary copy), `:q!` discards them.

## Logs

Run from a terminal with logging:

```sh
RUST_LOG=vimpdf=debug vimpdf paper.pdf
```

`vimpdf=trace` logs every command and key. Please include the relevant lines
when [opening an issue](https://github.com/francesco-curcio/vimpdf/issues).
