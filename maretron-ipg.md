# Use

It is tier 1 and stays that way. `canboat interface --kind maretron` does the same job and is also tier 1 — see [[The canboat binary]].

`maretron-ipg` connects over TCP to a [Maretron IPG100](https://www.maretron.com/products/ipg100.php) Internet Protocol Gateway and bridges its NMEA 2000 traffic to and from the canboat FAST text format. Received messages are written to `stdout` in a form suited to pipe into [[analyzer]]; unless run read-only, messages arriving on `stdin` are sent to the device.

It is the IPG100 counterpart of [[actisense-serial]] / [[ikonvert-serial]], talking the IPG's TCP protocol instead of a serial line.

# Usage

    maretron-ipg [-w] [-p] [-r] [-v] [-d] [-q] [-t <n>] [--password=<str>] tcp://<host>[:<port>]

| Option | Meaning |
| ------ | ------- |
| `-w` | write-only; data from the device is not sent to `stdout` |
| `-r` | read-only; data from `stdin` is not sent to the device |
| `-p` | passthru; data from `stdin` is also sent to `stdout` |
| `-v` / `-d` | verbose / debug |
| `-q` | quiet; suppress INFO logs |
| `-t <n>` | timeout; quit if no message is received for `<n>` seconds |
| `--password=<str>` | IPG login password (default empty) |

The device is addressed as `tcp://<host>[:<port>]`. The default TCP port selects bus 0; use `:6553` for bus 1.

# Example

    maretron-ipg tcp://192.168.1.50 | analyzer
