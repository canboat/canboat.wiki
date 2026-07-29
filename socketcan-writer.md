# Use

`socketcan-writer` reads NMEA 2000 messages in canboat FAST text format from `stdin` and writes the resulting CAN frames out onto a Linux [SocketCAN](https://www.kernel.org/doc/html/latest/networking/can.html) interface.

It is a minimal, write-only tool: where [[socketcan-serial]] is a full bidirectional bridge that claims an address and participates on the bus, `socketcan-writer` simply transmits whatever frames you feed it. It is handy for replaying a capture onto a (possibly virtual) CAN bus, or for sending hand-crafted messages produced by tools such as [[command-group-function|group-function]] or [[replay]].

# Usage

    socketcan-writer <can-device>

`<can-device>` is a SocketCAN interface name, e.g. `can0`, `vcan0` or `nmea2000`. Input is read from `stdin`.

# Example

Replay a logged capture onto a virtual CAN bus at the original timing:

    cat capture.raw | replay | socketcan-writer vcan0
