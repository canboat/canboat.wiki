`n2kd` reads decoded NMEA 2000 JSON on stdin and serves it to any number of TCP
clients. It is the way to get bus data into other software without every
consumer having to open the gateway itself.

**The C `n2kd` was removed in v8.** The Rust implementation had been running
alongside it since the two projects merged, and is now the only one. If you have
scripts calling `n2kd`, run `canboat install-shims` and the name will keep
working — see [[The canboat binary]].

    canboat n2kd

## Using it

It sits at the end of a pipeline, fed by [[analyzer]] or `canboat convert`:

    actisense-serial -r /dev/ttyUSB0 | analyzer -json -nv | canboat n2kd

Clients then connect over TCP. `canboat n2kd --help` lists the ports and
options.

## Consider `canboat server` instead

For most new setups, `canboat server` is the better answer:

    canboat server --actisense /dev/ttyUSB0

It does the gateway read, the decode and the serving in one process — the whole
`actisense-serial | analyzer | n2kd` chain without the pipes. Because it is a
single process it can also do things a one-way pipeline structurally cannot:
track device state, answer ISO requests and group functions, and re-request data
that has gone stale.

Use `canboat n2kd` when you specifically want the pipeline shape — for instance
when the decoding stage is somewhere else, or you are tee'ing the raw stream to
several consumers with [[iptee]].

## What happened to n2kd_monitor

The C `n2kd_monitor` — a perl script that supervised `n2kd` and its gateway, and
read `/etc/default/n2kd` — was removed along with it. See [[n2kd_monitor]].

## For Signal K

Use [CANboatJS](https://github.com/canboat/canboatjs) rather than this; it is
built for that job.
