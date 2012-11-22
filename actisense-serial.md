The actisense-serial program is the interface program to exactly one Actisense NGT-1 USB or serial.

## Usage
The usage is as follows:

    actisense-serial [-r] [-p] [-d] <devicename>

    -r = read-only, do not use stdin
    -p = passthrough mode, forward stdin to stdout but do not write N2K messages to <devicename>
    -d = debug mode, extra logging information shown on stderr

## Single NGT-1 device
If you have only a single NGT-1 on `/dev/ttyUSB0` the normal use mode is:

    actisense-serial -r /dev/ttyUSB0

## Multiple NGT-1 devices
It can be used in a pipeline in case you have multiple NGT-1s. For example if you have data on Actisense #1 (example devicename /dev/ttyS1) that you want to send out to Actisense #2 (device /dev/ttyS2) and want to analyze the PGNs on both networks you'd use the following:

    actisense-serial -r /dev/ttyS1 | actisense-serial /dev/ttyS2 | analyzer

## Determining what is written to the NMEA bus
There is no program yet to set the PGN list that a NGT-1 writes out onto the bus. You need to do this using the Actisense NMEA Reader program. If you fail to do this only a very limited list of PGNs (and no useful ones) are sent out.

## Device drivers
On Linux you can use the standard FTDI serial driver. It used to be a bit difficult, even requiring recompilation at some point, to enable this driver for a device that uses a USB device PID that the driver did not know about. This has been simplified a lot, now all you need is:

    # - Detect any Actisense device. This adds a new USB ID to the FTDI driver, so is always safe.
    #   The driver will autoenumerate the bus after this and report the new device.
    #   Then using /etc/udev/rules.d/10-local.rules this is also reported as a named device
    #   (something like /dev/actisense-*)
    echo 0403 d9aa > /sys/bus/usb-serial/drivers/ftdi_sio/new_id
