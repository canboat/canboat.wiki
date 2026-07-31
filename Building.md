A pre-built binary release for **Windows 10/11 (x86_64)** is available on the
[releases](https://github.com/canboat/canboat/releases) page. It contains only
the compiled programs (no helper scripts) and is meant for hands-on replaying
and analysing of NMEA data.

For every other platform you build from source. This is straightforward on
Linux and macOS, where C compilers are freely available.

> The authoritative, up-to-date build instructions live in
> **[BUILDING.md](https://github.com/canboat/canboat/blob/master/BUILDING.md)**
> in the repository. The summary below is just an overview; if it ever
> disagrees with `BUILDING.md`, `BUILDING.md` wins.

There are **two build systems and they are independent** — build whichever side
you need, or both:

* `make` builds the **C programs** into `rel/<platform>/`.
* `cargo build --release` builds the **`canboat` binary and the Rust crates**
  into `target/release/`.

Both are tier 1. Neither is needed to build the other.

## Dependencies

To build the **C binaries** you always need:

* GNU (or compatible) `make`
* a C compiler — `gcc` or `clang` (MSVC is not supported)

To additionally **regenerate** the XML/JSON/DBC definition files (`make
generated`) you also need:

* `xsltproc`
* `xmllint` (Debian/Ubuntu: `libxml2-utils`)
* `python3` (with `venv`)

To build the **Rust side** you need a recent stable Rust toolchain, most easily
installed via [rustup](https://rustup.rs/). The minimum supported version is
enforced in CI; `cargo build` will tell you if yours is too old.

## Building the C programs

```bash
git clone https://github.com/canboat/canboat.git
cd canboat
make            # builds the binaries into rel/${platform}/
```

## Building the Rust binary

```bash
make rust                  # produces target/release/canboat
make rust-tests            # runs the test suite
```

Those are thin wrappers over `cargo build --release --workspace` and
`cargo test --workspace`, with one extra step in front: `keel generate`.

The PGN database is compiled into the binary, so there is nothing to load or
distribute at runtime. It reaches the Rust code as tables that `keel` generates
from `database/` and that are **committed** to the repository — there is no
build script, because one could not be published: a build script cannot read
`database/`, which sits above the crate.

So **a bare `cargo build` will not pick up a `database/` edit.** Use `make rust`,
which regenerates first. It needs no xsltproc, xmllint or python — unlike
`make generated`, which also produces the XML/HTML/JSON/DBC artifacts — and it
rewrites only the files whose content actually changed, so it does not disturb
the C build. See [[Extending]].

To make the subcommands answer to the historical tool names:

```bash
./target/release/canboat install-shims
```

It only claims names that no other program already holds, so it is safe to run
where the C tools are installed. See [[The canboat binary]].

## Regenerating the definition files

```bash
make generated  # runs the test suite first, then regenerates docs/ and the DBC
```

You can also build everything in a container without installing the toolchain:

```bash
make docker-build
```

## Platform notes

* **Linux** — `sudo apt install build-essential git` (add `xsltproc
  libxml2-utils python3 python3-venv` for `make generated`).
* **macOS** — install Xcode command-line tools, or Homebrew, then `brew install
  git python3`. The system Python is not sufficient for `make generated`.
* **Windows** — use **WSL2** and follow the Linux instructions. The old
  Cygwin + GCC route may still work but is no longer recommended. `make
  generated` is not supported on Windows.

See [BUILDING.md](https://github.com/canboat/canboat/blob/master/BUILDING.md)
for the full per-platform details.
