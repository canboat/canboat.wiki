The decoder is also a Rust library, so you can embed NMEA 2000 handling in your
own program instead of shelling out to [[analyzer]] and parsing its output.

This began life as a separate project, `canboat-rs`. It was merged into the main
canboat repository in v8 and now shares the one PGN database in `database/`
rather than tracking a copy of it — so the library and the programs cannot drift
apart.

## The crates

| Crate | What it is |
| --- | --- |
| `canboat-core` | sans-I/O: the PGN database, format parsers, fast-packet reassembly, decoder, encoder and output formatters. No `std::io`, no `tokio`, no threads |
| `canboat-io` | synchronous `std::io` adapters — stdin, serial ports, `std::net` |
| `canboat-tokio` | async tokio adapters, for embedding the pipeline in a tokio application |
| `canboat-bridge` | the n2kd / server pipeline itself, as a library |
| `canboat-schema` | the schema types the others share |

`canboat-cli` also exists but is internal plumbing for the binaries, not
something to build against.

## The database is compiled in

`canboat-core` compiles the PGN database into the binary. There is nothing to
load, nothing to ship alongside your program and no runtime parse of a 2 MB
JSON file.

The tables are generated from the YAML in `database/` by the `keel` tool and
committed to the repository, so the crate has no build script at all — which is
what makes it publishable, and means it builds fast for you. If you are working
in a checkout and edit `database/`, run `make rust` rather than `cargo build`,
so the tables are regenerated first.

That is also why there is no version-skew problem: the definitions your program
decodes with are the definitions it was compiled against.

## Start with `canboat-core`

If you are decoding or encoding, `canboat-core` is very likely all you need. It
does no I/O at all — you hand it bytes and it hands you decoded fields — which
makes it usable from a thread, an async task, an interrupt handler or a test with
no adaptation.

Add an adapter crate only when you want the plumbing written for you:
`canboat-io` if your program is synchronous, `canboat-tokio` if it is async.

## Documentation

* [`crates/doc/README.md`](https://github.com/canboat/canboat/blob/master/crates/doc/README.md)
  — the design, and how the crates fit together
* [`crates/doc/library-api-plan.md`](https://github.com/canboat/canboat/blob/master/crates/doc/library-api-plan.md)
  — the API surface
* `cargo doc --open` in a checkout, for the API reference

## Not on crates.io

The crates are not published. `canboat-core`'s build script reads `database/`
from the repository, which is outside the package, so publishing needs a change
to how the tables are generated first. Depend on them via a git or path
dependency for now.

## If you are not writing Rust

* [CANboatJS](https://github.com/canboat/canboatjs) — JavaScript
* [[Using the definitions in other software]] — the XML and JSON database, for
  everything else
