There are a number of common use-cases that we will describe here. They also happen to progress from more simple use of CANboat to something more complicated.

As you will see the utilities are coupled together using the UNIX pipeline concept.

## Analysing a CAN log

If you have an interface or a software product that generates _logfiles_ you can use the `analyze` program in CANboat to convert a text-based log to either _human_ or _computer_ oriented format.

See [[Analyzer]].

## Monitoring a single device or PGN

During reverse engineering of a new CAN device you will probably want to monitor just that device, or all interactions with that device. To do so you can use `analyze` in combination with a program that converts the raw CAN data into text.

For example, if you use an Actisense NGT-1 connected to `/dev/ttyUSB0` and want to monitor device 35 on the bus:

    actisense-serial -r /dev/ttyUSB0 | analyzer -raw -data -src 35

Assuming you have determined that it produces a particular PGN 130011 that you want to monitor:

    actisense-serial -r /dev/ttyUSB0 | analyzer -raw -data 130011

## Using CANboat with Signal K server

You can use CANboat with Signal K, but it is easier to use the port to JavaScript, [CANboatJS](https://github.com/canboat/canboatjs).

## Using CANboat with its own proprietary JSON server

See [[n2kd]] and [[n2kd-monitor]].
