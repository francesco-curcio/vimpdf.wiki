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
cargo install --path .               # puts `vimpdf` in ~/.cargo/bin
scripts/bundle-macos.sh --install    # puts vimpdf.app in ~/Applications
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
cargo install --path .
scripts/bundle-macos.sh --install
```

## Linux (untested)

vimpdf is written to be portable, but it hasn't been built on Linux yet —
reports and fixes are welcome. It will most likely need (a best guess):

```sh
# Debian / Ubuntu
sudo apt install build-essential clang pkg-config libfontconfig-dev \
    libxkbcommon-dev libwayland-dev libx11-dev libxcursor-dev libxrandr-dev \
    libxi-dev libgl1-mesa-dev
# Fedora
sudo dnf install gcc gcc-c++ clang pkgconf fontconfig-devel libxkbcommon-devel \
    wayland-devel libX11-devel libXcursor-devel libXrandr-devel libXi-devel \
    mesa-libGL-devel
```

then `cargo install --path .`. The app bundle and Finder/Firefox integration
are macOS-only; on Linux open files with `vimpdf file.pdf` (or a `.desktop`
file).
