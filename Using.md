The programs are meant to be composed with UNIX pipes: something reads the bus,
something decodes, something serves or stores. This page works up from the
simplest case.

Throughout, the C and Rust programs are interchangeable where both exist —
[[analyzer]] and `canboat convert`, the `*-serial` drivers and
`canboat interface`. Both are tier 1.

## Decode a log file you already have

    analyzer < capture.log                  # human-readable
    analyzer -json < capture.log            # for another program to read

or equivalently:

    canboat convert --to text < capture.log
    canboat convert --to json < capture.log

The input format is auto-detected. See [[analyzer]] for the list and for the
options.

## Watch a live bus

Read the gateway and pipe it into the decoder. For an Actisense NGT-1 on
`/dev/ttyUSB0`:

    actisense-serial -r /dev/ttyUSB0 | analyzer

or:

    canboat interface --kind ngt1 /dev/ttyUSB0 | canboat convert --to text

Other gateways: [[ikonvert-serial]], [[socketcan-serial]], [[maretron-ipg]], or
`canboat interface --kind ikonvert|socketcan|maretron`.

## Watch one device, or one PGN

This is what you want when reverse engineering. To see only source address 35:

    actisense-serial -r /dev/ttyUSB0 | analyzer -src 35

Once you know which PGN interests you, add it — and `-data` to see the bytes
alongside the decode, which is what you need when a field looks wrong:

    actisense-serial -r /dev/ttyUSB0 | analyzer -data 130011

`-debug` goes further and prints the raw value of every field.

## Browse interactively

    canboat tui --host localhost

A terminal browser: which PGNs are on the bus, which devices send them, and the
decoded fields of whichever you select. It can also open a capture directly:

    canboat tui --log capture.log

## Serve the data to other software

The pipeline shape, with [[n2kd]] at the end:

    actisense-serial -r /dev/ttyUSB0 | analyzer -json -nv | canboat n2kd

Or let one process do all of it:

    canboat server --actisense /dev/ttyUSB0

`canboat server` is usually the better choice for a permanent installation — see
[[n2kd]] for why, and [[n2kd_monitor]] for running it under systemd.

## Replay a capture at its original speed

    replay capture.log | analyzer

Useful for testing something downstream against a recording. `canboat replay`
does the same.

## Write to the bus

If nothing else is holding the gateway, feed frames to `actisense-serial` on
stdin:

    echo 2012-06-17-15:02:11.000,6,59904,0,255,3,14,f0,01 | actisense-serial /dev/ttyUSB0

Note that `actisense-serial` does not tell the NGT-1 which PGNs to pass through,
so whether the frame reaches the bus is up to the gateway's own configuration.

If a reader already has the device open, give yourself a writable side channel —
a fifo:

    mknod /tmp/canbus-write p
    actisense-serial /dev/ttyUSB0 < /tmp/canbus-write | analyzer | …
    # then, from anywhere:
    echo 2012-06-17-15:02:11.000,6,59904,0,255,3,14,f0,01 > /tmp/canbus-write

or a socket, with `nc`:

    nc -lk localhost 5000 | actisense-serial /dev/ttyUSB0 | analyzer | …
    echo 2012-06-17-15:02:11.000,6,59904,0,255,3,14,f0,01 | nc localhost 5000

To build a frame without writing the hex by hand, use
[[format-message]] or `canboat format-message`. For SocketCAN there is
[[socketcan-writer]].

## Tee the stream

[[iptee]] copies a pipeline stage to a TCP port without disturbing the pipe, so
you can attach something else to an intermediate stage:

    actisense-serial -r /dev/ttyUSB0 | iptee -p 2599 | analyzer -json | …

## With Signal K

Use [CANboatJS](https://github.com/canboat/canboatjs), which is built for it.

## See also

* [[analyzer]] and [[The canboat binary]] — the decoders in detail
* [[Extending]] — when a PGN decodes wrongly or not at all
