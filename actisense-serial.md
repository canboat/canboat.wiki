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