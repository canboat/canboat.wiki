`canboat` is a single Rust binary with subcommands, introduced in v8. It covers
everything the C programs do plus several things they never did.

    canboat <command> [options]

| Command | What it does |
| --- | --- |
| `convert` | Decode a capture, or convert between any two supported formats |
| `interface` | Bridge a live gateway — NGT-1, iKonvert, Maretron IPG, SocketCAN |
| `n2kd` | Multiplex a decoded JSON stream to TCP clients — see [[n2kd]] |
| `server` | Device → decode → serve, the whole chain in one process |
| `tui` | Interactive terminal browser for a live stream or a capture |
| `format-message` | Build one NMEA 2000 frame from field values, for any PGN |
| `replay` | Pace a captured stream at its original wall-clock rhythm |
| `install-shims` | Make the subcommands answer to the historical tool names |

Every command takes `--help`, and `canboat format-message --list` /
`canboat format-message <PGN> --help` will tell you about a specific PGN.

## Why a single binary

The PGN database is compiled in at build time. One binary means one copy of it,
one place to look for a decoding bug, and no chance of the parts disagreeing
about what a PGN means. It also makes `server` possible: the whole chain runs in
one process with no pipes and no JSON round-trip in the middle.

## convert

Reads a capture on stdin and writes the decoded result. The input format is
auto-detected.

    canboat convert --to json < capture.raw
    canboat convert --to json --nv < capture.raw     # lookups as {value, name}
    canboat convert --to text < capture.raw

This is the counterpart of the C [[analyzer]], and both are tier 1. `convert`
additionally writes *out* in the capture formats, so it doubles as the format
converter that `candump2analyzer` and friends are on the C side.

## interface

One command for all four gateway types, replacing four separate C programs:

    canboat interface --kind ngt1      /dev/ttyUSB0
    canboat interface --kind ikonvert  /dev/ttyUSB0
    canboat interface --kind socketcan can0
    canboat interface --kind maretron  host:6543

`-r` / `-w` make it read-only or write-only, and `-b` sets the baud rate;
`--help` lists the per-device options. The C drivers
([[actisense-serial]], [[ikonvert-serial]], [[socketcan-serial]],
[[maretron-ipg]]) remain tier 1 and are a fine choice, particularly on a small
machine where you would rather not carry a Rust toolchain.

## server

The pipeline without the pipes:

    canboat server --actisense /dev/ttyUSB0
    canboat server --socketcan can0

It reads the gateway, decodes, keeps a snapshot of current state, and serves
clients — the job you would otherwise assemble from `actisense-serial |
analyzer -json | n2kd`. Because it is one process it can answer requests, track
device state and re-request stale data in ways a one-way pipeline cannot.

## tui

    canboat tui --host <host>         # attach to a running server / n2kd
    canboat tui --log capture.raw     # browse a capture

An interactive terminal browser: the PGNs currently on the bus, the devices
producing them, and the decoded fields of whichever you select. With neither
option it starts idle and opens its own file-picker.

It reads two ports from the server — the snapshot (2597) and the live JSON
stream (2598). There is no implicit localhost default, so `--host` is required
for a live connection.

## install-shims

Drops symlinks so the subcommands answer to the old names — `analyzer`, `n2kd`,
`actisense-serial` and so on — for scripts that already expect them:

    canboat install-shims                 # into the binary's own directory
    canboat install-shims --dir /usr/local/bin

**It will not take a name another program already holds.** If the C `analyzer`
is installed in that directory it is left exactly where it is, and the command
tells you so:

    /usr/local/bin/analyzer: left alone, a file is already there
    /usr/local/bin/n2kd -> /usr/local/bin/canboat
    …
    7 shim(s) installed, 2 name(s) left alone because a program of that name is
    already installed there.

So it is safe to run in a directory that has the C tools in it. If you *do* want
`canboat` to take a name over, remove the other program first.

## Building it

    cargo build --release

See [[Building]].
