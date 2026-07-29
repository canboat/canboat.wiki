# Use

It is tier 1 and stays that way. `canboat interface --kind socketcan` does the same job and is also tier 1 — see [[The canboat binary]].

`socketcan-serial` bridges a Linux [SocketCAN](https://www.kernel.org/doc/html/latest/networking/can.html) interface to and from the canboat FAST text format. It reads NMEA 2000 frames from the CAN interface and writes them to `stdout` in a form suited to pipe into [[analyzer]], and (unless run read-only) sends frames arriving on `stdin` out onto the bus.

It is the SocketCAN counterpart of [[actisense-serial]] and [[ikonvert-serial]]. By default it claims an ISO address and acts as a device on the network (announcing an ISO NAME and sending a heartbeat); this can be disabled for a purely passive bridge.

# Usage

    socketcan-serial [-w] [-r] [-p] [-v] [-d] [-n] [-t <n>] [-a <addr>] [-u <n>] [-m <n>] [-si <n>] [-hb <ms>] <can-device>

| Option | Meaning |
| ------ | ------- |
| `-w` | write-only; received frames are not sent to `stdout` |
| `-r` | read-only; data from `stdin` is not sent to the device |
| `-p` | passthru; data from `stdin` is also echoed to `stdout` |
| `-v` / `-d` | verbose / debug |
| `-n` | do not claim an address (passive bridge only) |
| `-t <n>` | timeout; quit if no frame is received for `<n>` seconds |
| `-a <addr>` | preferred source address to claim (default 0) |
| `-u <n>` | unique number for the ISO NAME (default derived from pid) |
| `-m <n>` | manufacturer code for the ISO NAME |
| `-si <n>` | ISO NAME System Instance, 0..15 (default 15) |
| `-hb <ms>` | heartbeat (PGN 126993) interval in ms, 0 disables |

`<can-device>` is a SocketCAN interface name, e.g. `can0` or `nmea2000`.

# Example

    socketcan-serial nmea2000 | analyzer
