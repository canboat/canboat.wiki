CANboat is a set of command-line programs for working with CAN networks on
BOATs. The most common such network on board — and currently the only kind this
suite can analyse — is NMEA 2000.

It is not _turnkey_. It is meant for engineers and hobbyists who want to look at
the data on their NMEA 2000 network: reverse engineering, analysis, replay,
testing, debugging other devices.

If you are a non-technical sailor who just wants to *use* NMEA 2000 devices, you
will be better served by a project built on top of CANboat or its sibling
[CANboatJS](https://github.com/canboat/canboatjs):

* [OpenPlotter](https://openplotter.org/)
* [Signal K](https://signalk.org/)

## Why reverse engineering

The NMEA 2000 database and implementation are copyrighted by the
[NMEA](http://www.nmea.org) (National Marine Electronics Association). Access is
restricted to members and to parties who pay for it, and those parties are not
permitted to divulge the content — which makes it impossible for open source
developers to obtain it legitimately.

So we reverse engineered the database by observing real networks and assembling
data from public sources. Because we are reverse engineering rather than
licensing, we can also cover company-specific PGNs from Navico, B&G, Airmar,
Garmin, Raymarine, Furuno, Fusion, Maretron, Victron and others.

## Two implementations, both supported

As of v8 there are two: the original C programs, and a single Rust binary called
`canboat`. **Both are tier 1** — supported, tested and released together.

* The C `analyzer` and the `*-serial` gateway drivers stay tier 1. They are
  small, dependency-light, and build with nothing but `make` and a C compiler.
* `canboat convert` and the Rust gateway support are tier 1 *alongside* their C
  counterparts, not instead of them. Use whichever suits you.
* Everything with no C equivalent — `canboat server`, `canboat tui`,
  `canboat n2kd` — is tier 1 as the only implementation.

The remaining C converters, the helper scripts in `util/` (PHP, perl and ksh)
and the Python tooling will most likely move to Rust in time. The C `n2kd` and
`n2kd_monitor` already have, and were removed in v8; see [[n2kd]].

## Getting started

* [[Building]] — build the C programs, the Rust binary, or both
* [[Using]] — worked examples, from simple to less simple
* [[The canboat binary]] — the Rust binary and its subcommands

## For developers

* [[Extending]] — add or correct a PGN definition
* [[Library]] — embed NMEA 2000 decoding in your own Rust program
* [[Using the definitions in other software]] — the XML/JSON database

## The programs

**Read from a gateway or interface**

* [[actisense-serial]] — Actisense NGT-1 / W2K-1 (C, tier 1)
* [[ikonvert-serial]] — Digital Yacht iKonvert (C, tier 1)
* [[socketcan-serial]] — Linux SocketCAN (C, tier 1, Linux only)
* [[maretron-ipg]] — Maretron IPG100 (C, tier 1)
* `canboat interface` — all four of the above in one command (Rust, tier 1) — see [[The canboat binary]]

**Decode**

* [[analyzer]] — decode to text or JSON (C, tier 1)
* `canboat convert` — the same, plus format conversion (Rust, tier 1) — see [[The canboat binary]]

**Serve, browse, replay**

* [[n2kd]] — multiplex decoded JSON to TCP clients (Rust)
* `canboat server` — device → decode → serve, in one process (Rust) — see [[The canboat binary]]
* `canboat tui` — interactive terminal browser (Rust) — see [[The canboat binary]]
* [[replay]] — pace a capture at its original timing

**Convert and help**

* [[candump2analyzer]] — Linux can-utils and other raw captures
* [[socketcan-writer]] — write frames to a SocketCAN interface (Linux only)
* [[format-message]] — build a single frame from field values (PHP script; `canboat format-message` is the Rust equivalent)
* [[group-function]] — request/command group functions
* [[List product information]] — list devices on the bus (PHP script)
* [[nmea0183-serial]], [[iptee]] — NMEA 0183 plumbing

## Sibling project

* [https://github.com/canboat/canboatjs](https://github.com/canboat/canboatjs) (JavaScript)

The Rust library used to be a separate project, `canboat-rs`. It was merged into
the main repository in v8 — see [[Library]].

## Other projects using the CANboat PGN definitions

* [go-nmea-client](https://github.com/aldas/go-nmea-client) (Go)
* [korri-n2k](https://github.com/fard-draf/korri-n2k) (Rust, embedded)
* [n2k](https://github.com/mbj4668/n2k) (Erlang)
* [NMEA2000-Analyzer](https://github.com/negrusti/NMEA2000-Analyzer) (Windows, GUI)
* [nmea2000](https://github.com/tomer-w/nmea2000) (Python)
* [ha-nmea2000](https://github.com/tomer-w/ha-nmea2000) (Home Assistant integration)
