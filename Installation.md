## macOS

You need the Xcode Command Line Tools (to compile MuPDF) and Rust:

```sh
xcode-select --install                       # if you don't have them yet
curl https://sh.rustup.rs -sSf | sh          # Rust, via rustup
```

On Apple Silicon check that Rust is native: `rustc -vV` should print
`host: aarch64-apple-darwin` (an x86_64 toolchain builds an Intel binary that
runs under Rosetta).

Then:

```sh
git clone https://github.com/francesco-curcio/vimpdf.git
cd vimpdf
scripts/bundle-macos.sh --install    # puts vimpdf.app in ~/Applications and `vimpdf` in ~/.cargo/bin
```

The first build compiles MuPDF and takes a few minutes.

- `vimpdf paper.pdf` opens a file from the terminal (make sure `~/.cargo/bin`
  is on your `PATH`).
- `vimpdf.app` is a regular macOS app: it's in Finder's **Open With** menu and
  can be the default PDF viewer (select a PDF, `⌘I`, Open with → vimpdf →
  Change All…). If it doesn't show up in Open With yet, relaunch Finder.

### Use it from Firefox

1. Firefox → Settings → General → **Applications**.
2. In the **Portable Document Format (PDF)** row choose **Use other…**.
3. In the file picker press `⌘⇧G`, type `~/Applications/vimpdf.app`, Enter,
   then **Open**.

Clicking a PDF link now downloads it and opens it in vimpdf. See
[[PDFs from the browser]] for keeping Downloads clean and not losing your
place.

### Updating

```sh
cd vimpdf && git pull
scripts/bundle-macos.sh --install    # updates both the app and the terminal command
```

### Stop macOS asking for permissions after every update

If macOS asks again for access to your Desktop, Documents or Downloads folder
each time you reinstall, sign the app with your own certificate. By default
the install script signs it ad-hoc, which gives each build a new identity, so
macOS treats every update as a new app.

Run this once:

```sh
scripts/macos-signing-cert.sh
```

It creates a free, self-signed certificate called `vimpdf local signing` in
your login keychain, trusted for code signing only. macOS asks for your
password to trust it.

Then reinstall:

```sh
scripts/bundle-macos.sh --install
```

The output should say `signed with: vimpdf local signing`.
If macOS asks whether `codesign` may use the key, choose **Always Allow**.

macOS asks for folder access once more, because the app has just changed
identity. After that, updates keep the permission.

This only affects the app. When you start `vimpdf` from a terminal, macOS asks
on behalf of the terminal app instead.

To undo it, delete `vimpdf local signing` in Keychain Access. The next install
goes back to ad-hoc signing.

## Linux

Tested on Arch Linux (CachyOS) with KDE Plasma, under Wayland and X11. You
need a C/C++ compiler, `make` and libclang (MuPDF is compiled from source),
plus Rust:

```sh
sudo pacman -S base-devel clang                 # Arch
sudo apt install build-essential libclang-dev   # Debian / Ubuntu
sudo dnf install gcc gcc-c++ make clang-devel   # Fedora
curl https://sh.rustup.rs -sSf | sh             # Rust, via rustup
```

Then:

```sh
git clone https://github.com/francesco-curcio/vimpdf.git
cd vimpdf
scripts/install-linux.sh             # ~/.local/bin/vimpdf + a menu entry and icon
```

The first build compiles MuPDF and takes a few minutes. Everything else
vimpdf needs at run time (Wayland or X11, OpenGL/Vulkan, fontconfig) is part
of any desktop install.

- `vimpdf paper.pdf` opens a file from the terminal (`~/.local/bin` must be on
  your `PATH`).
- The menu entry declares vimpdf a PDF viewer, so it's in your file manager's
  **Open With** menu (in Dolphin: right-click a PDF → Open With → vimpdf).
  If it doesn't show up, run `kbuildsycoca6` (KDE) or log out and in.
- `scripts/install-linux.sh --default` also makes it the default PDF viewer
  (or, in Dolphin: right-click a PDF → Properties → File Type Options, and
  move vimpdf to the top).

### Use it from Firefox

Settings → General → **Applications** → **Portable Document Format (PDF)** →
choose vimpdf (after `--default`, **Use system default** does it).

### Differences from macOS

- `Ctrl` takes the place of `Cmd`: `Ctrl`+scroll zooms, `Ctrl+C` copies.
- Trackpad pinch-to-zoom isn't available (use `Ctrl`+scroll or `+` / `-`).
- Dropping a PDF on the window works under X11, not Wayland: use `:open`.
- Each file opened from outside starts its own window.
- Frames go to the desktop in mailbox mode where supported (it avoids a
  desktop freeze seen on KDE with NVIDIA) — see [[Troubleshooting]].

### Updating

```sh
cd vimpdf && git pull
scripts/install-linux.sh
```
