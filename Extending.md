Help with the PGN database is very welcome — it is the heart of the project and
it is never finished. This page is about adding or correcting a PGN definition.

**This changed completely in v8.** Definitions used to be hand-written C in
`analyzer/pgn.h`. They are now YAML in `database/`, and the `keel` tool
generates everything else from them: the C headers, `docs/canboat.xml`,
`docs/canboat.json`, the HTML documentation, the DBC file and the Rust tables.
Never edit the generated files — your change will be overwritten the next time
anyone runs `make generated`.

```
database/
  pgns/       one file per PGN variant
  lookups/    one file per enumeration
```

## The easy way: the editor

    ./keel/keel edit

This opens a local web editor built for exactly this job. Paste one or more real
captures of the message and it will:

* stack the frames so you can see which bytes vary and which do not,
* decode live as you define fields, so you see immediately whether a guess
  produces sensible values,
* suggest an existing definition to clone when your frame nearly matches one,
* let you save your captures as regression tests, and
* rule-check everything before it will write anything.

Evidence first: the editor is built around the bytes, not around the schema.

## By hand

Edit the YAML directly if you prefer, then:

    ./keel/keel check        # rule-check the database
    make generated           # regenerate everything downstream

`make generated` rebuilds every artifact — the XML, HTML, JSON, DBC, the C
data tables and the Rust tables — and needs xsltproc, xmllint and python for
the first four. If you are only working on the Rust side, `make rust`
regenerates just what it needs and then builds.

`keel` has a few other useful modes:

| | |
| --- | --- |
| `keel check` | validate the database against the rules |
| `keel generate` | regenerate the generated files |
| `keel explain` | show what a definition means, resolved |
| `keel decode` | decode a frame against the database |
| `keel harvest` | pull candidate definitions out of captures |
| `keel rules` | list the rules `check` enforces |

## What counts as evidence

A definition is a claim about what a device puts on the wire, so it needs
grounding in observation:

* Real captures, ideally from more than one device or firmware version.
* An explanation of *why* you believe a field means what you say. "The value
  tracks the depth shown on the display" is evidence. "It looks like a
  temperature" is not.
* For proprietary PGNs, say what you saw the device doing at the time.

Where a field is a guess, mark it as one. A definition that admits its
uncertainty is far more useful than one that quietly invents a unit.

[CONTRIBUTING.md](https://github.com/canboat/canboat/blob/master/CONTRIBUTING.md)
has the full rules, including how the PR title becomes the changelog entry.

## The database is a public contract

Other projects consume `docs/canboat.json` and `docs/canboat.xml`, so a change
to a definition can break them. The repository classifies every change:

* **additive** — a new PGN or a new enumeration value. Safe.
* **minor** — a change that consumers should notice but that will not break
  them.
* **breaking** — renaming or removing a field, changing a unit or a resolution.

`make pr` reports which level your change is and what conventional-commit type
it therefore needs; CI enforces the same check. This is why a rename is not a
free action — somebody's code is keying on that name.

## Contributing

1. Fork the repository.
2. Make your change in `database/`, run `make generated` so the source and
   generated files land in the same commit.
3. Open a pull request. See
   [CONTRIBUTING.md](https://github.com/canboat/canboat/blob/master/CONTRIBUTING.md).

Changing the *programs* rather than the database works the same way — see
[[Building]], and note that C and Rust are both tier 1, so a fix to decoding
behaviour usually belongs in both.
