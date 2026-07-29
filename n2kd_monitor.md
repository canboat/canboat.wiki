**`n2kd_monitor` was removed in v8.**

It was a perl script that supervised the C `n2kd` and its gateway program,
restarting them when they died. It read its configuration from
`/etc/default/n2kd` (and `/etc/default/n2kd_nmea`), which the repository shipped
as samples in `config/`. All of that is gone: the script, the systemd unit and
the sample configs.

## What to use instead

`canboat server` replaces the whole arrangement — gateway, decoding and serving
in one process:

    canboat server --actisense /dev/ttyUSB0

Being one process rather than a supervised pipeline, there is much less to
supervise. Run it under whatever your system already uses:

**systemd** — a unit of a few lines:

```ini
[Unit]
Description=canboat NMEA 2000 server
After=network.target

[Service]
ExecStart=/usr/local/bin/canboat server --actisense /dev/ttyUSB0
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Adjust the device flag for your gateway — `--ikonvert`, `--socketcan`,
`--maretron`; `canboat server --help` lists them.

**Other init systems** — anything with a restart-on-exit policy will do. That
was the only real job `n2kd_monitor` had.

## Migrating an existing configuration

The settings in `/etc/default/n2kd` map onto `canboat server` flags rather than a
config file:

| `/etc/default/n2kd` | now |
| --- | --- |
| `INTERFACE_PROGRAM` + `INTERFACE_DEVICE` | the device flag, e.g. `--actisense /dev/ttyUSB0` |
| `INTERFACE_OPTIONS` | flags on `canboat server` — baud rate and the like |
| `ANALYZER_OPTIONS` | `canboat server` decodes internally; most of these no longer apply |
| `N2KD_OPTIONS` | port flags on `canboat server` — see `--help` |
| `MONITOR` | your init system's restart policy |

See [[n2kd]] and [[The canboat binary]].
