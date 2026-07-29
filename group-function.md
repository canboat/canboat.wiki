# Use

The `group-function` programs construct NMEA 2000 **Group Function** messages (PGN 126208) and emit them in canboat format on `stdout`, ready to pipe to a gateway writer (for example [[actisense-serial]] `-w`, [[ikonvert-serial]] `-w` or [[socketcan-writer]]). They let you exercise the request/command side of the protocol — for example asking a device for a PGN, or telling it to change a field.

Two binaries are built:

- **`request-group-function`** — sends a *Request* Group Function: ask a device
  to start reporting a PGN **at a given interval**, optionally filtered by field
  values. The interval is a required argument.
- **`command-group-function`** — sends a *Command* Group Function: tell a device
  to set field values. It takes no interval.

Note which one carries the interval — it is the *request*, not the command,
which is the opposite of what most people guess.

In both, `<field>` is a decimal field number within the target PGN and `<value>` is a hexadecimal value whose length determines how many bytes are encoded.

# Usage

    request-group-function <dest> <prio> <pgn> <interval> <field>=<value> ...

    command-group-function <dest> <prio> <pgn> <field>=<value> ... | -version

| Argument | Meaning |
| -------- | ------- |
| `<dest>` | destination address (255 = broadcast) |
| `<prio>` | CAN priority |
| `<pgn>` | target PGN |
| `<interval>` | (`request` only) requested transmission interval, in milliseconds |
| `<field>=<value>` | zero or more parameter pairs; field decimal, value hex |

# Example

Ask address 35 to report PGN 126996 (Product Information) every 2000 ms, and
send that request onto the bus:

    request-group-function 35 6 126996 2000 | socketcan-writer nmea2000

Maximum 20 `<field>=<value>` pairs.
