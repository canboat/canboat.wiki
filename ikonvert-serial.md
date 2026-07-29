The ikonvert-serial program is the interface program to exactly one Digital Yacht iKonvert USB device.

It is tier 1 and stays that way. `canboat interface --kind ikonvert` does the same job and is also tier 1 — see [[The canboat binary]].

## Usage
The usage is as follows:

    Usage: ikonvert-serial [-w] -[-p] [-r] [-v] [-d] [-s <n>] [-t <n>] device

    Options:
      -w                    writeonly mode, data from device is not sent to stdout
      -r                    readonly mode, data from stdin is not sent to device
      -p                    passthru mode, data from stdin is sent to stdout
      -v                    verbose
      -d                    debug
      -rx <list>            Set PGN receive list
      -tx <list>            Set PGN transmit list
      -l | --rate-limit-off Disable TX rate limits (use at own risk)
      -s <n>                set baudrate to 38400, 57600, 115200, 230400 (default 230400)
      -t <n>                timeout, if no message is received after <n> seconds the program quits
      -x                    hex instead of base64 mode  
      
      <device> can be a serial device, a normal file containing a raw log,
      or the address of a TCP server in the format tcp://<host>[:<port>]

      Examples: ikonvert-serial /dev/ttyUSB0
                ikonvert-serial tcp://192.168.1.1:10001

## Single iKonvert device
If you have only a single iKonvert on `/dev/ttyUSB0` the normal use mode is:

    ikonvert-serial -r /dev/ttyUSB0

## Multiple iKonvert/NGT-1 devices
It can be used in a pipeline in case you have multiple iKonverts and NGT-1. For example if you have data on iKonvert #1 (example devicename `/dev/ttyS1`) that you want to send out to Actisense #2 (device `/dev/ttyS2`) and want to analyze the PGNs on both networks you'd use the following:

    ikonvert-serial -r /dev/ttyS1 | actisense-serial /dev/ttyS2 | analyzer

## Determining what is written to the NMEA bus

All PGNs sent to the `stdin` of `ikonvert-serial` will be written to the N2K bus, except those filtered because you are sending them too fast. This is functionality of the `ikonvert`. If you want to override its rate limits, use the `--rate-limit-off` flag.

## Device drivers

On Linux and macOS you can use the standard FTDI serial driver. As the iKonvert uses a standard FTDI USB device ID there is no need to manipulate the drivers. On Microsoft Windows you may need to install the standard FTDI driver.

