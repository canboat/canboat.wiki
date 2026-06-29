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

## Dependencies

To build the **binaries** you always need:

* GNU (or compatible) `make`
* a C compiler — `gcc` or `clang` (MSVC is not supported)

To additionally **regenerate** the XML/JSON/DBC definition files (`make
generated`) you also need:

* `xsltproc`
* `xmllint` (Debian/Ubuntu: `libxml2-utils`)
* `python3` (with `venv`)

## Building

```bash
git clone https://github.com/canboat/canboat.git
cd canboat
make            # builds the binaries into rel/${platform}/
```

To (re)generate the definition files as well:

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
