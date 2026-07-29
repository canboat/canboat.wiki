# Use

The `group-function` programs construct NMEA 2000 **Group Function** messages (PGN 126208) and emit them in canboat format on `stdout`, ready to pipe to a gateway writer (for example [[actisense-serial]] `-w`, [[ikonvert-serial]] `-w` or [[socketcan-writer]]). They let you exercise the request/command side of the protocol — for example asking a device for a PGN, or telling it to change a field.

Two binaries are built:

- **`request-group-function`** — sends a *Request* Group Function (ask a device to transmit a PGN, optionally filtered by field values).
- **`command-group-function`** — sends a *Command* Group Function (tell a device to set field values), including a transmission interval.

In both, `<field>` is a decimal field number within the target PGN and `<value>` is a hexadecimal value whose length determines how many bytes are encoded.

# Usage

    request-group-function <dest> <prio> <pgn> <field>=<value> ... | -version

    command-group-function <dest> <prio> <pgn> <interval> <field>=<value> ...

| Argument | Meaning |
| -------- | ------- |
| `<dest>` | destination address (255 = broadcast) |
| `<prio>` | CAN priority |
| `<pgn>` | target PGN |
| `<interval>` | (command only) requested transmission interval |
| `<field>=<value>` | zero or more parameter pairs; field decimal, value hex |

# Example

Request PGN 126996 (Product Information) from address 35, then send it to the bus:

    request-group-function 35 6 126996 | socketcan-writer nmea2000
