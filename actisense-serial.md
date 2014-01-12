The actisense-serial program is the interface program to exactly one Actisense NGT-1 USB or serial.

## Usage
The usage is as follows:

    Usage: actisense-serial [-w] -[-p] [-r] [-v] [-d] [-t <n>] device
    Options:
      -w      writeonly mode, no data is read from device
      -r      readonly mode, no data is sent to device
      -p      passthru mode, data on stdin is sent to stdout but not to device
      -v      verbose
      -d      debug
      -t <n>  timeout, if no message is received after <n> seconds the program quits
      <device> can be a serial device, a normal file containing a raw log,
      or the address of a TCP server in the format tcp://<host>[:<port>]
    Examples: actisense-serial /dev/ttyUSB0
              actisense-serial tcp://192.168.1.1:10001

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

### Raspbian Wheezy

Wheezy has ftdi_sio drivers, but doesn't know about NGT-1. Adding the device ids to /etc/modules fixes it:

    sudo echo 'ftdi_sio vendor=0x0403 product=0xd9aa' >>/etc/modules
and after reboot it shows up:

    pi@raspberrypi:~$ ls /dev/ttyUSB*
    /dev/ttyUSB0

relevant parts in dmesg output look like this:
```
[    4.448346] usb 1-1.3.4: New USB device found, idVendor=0403, idProduct=d9aa
[    4.482511] usb 1-1.3.4: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[    4.513705] usb 1-1.3.4: Product: NGT-1
[    4.519677] usb 1-1.3.4: Manufacturer: Actisense
[    4.548954] usb 1-1.3.4: SerialNumber: 1FD34
...
[   15.944530] usbcore: registered new interface driver usbserial
[   15.962356] usbcore: registered new interface driver usbserial_generic
[   15.982807] USB Serial support registered for generic
[   15.989932] usbserial: USB Serial Driver core
[   16.020394] usbcore: registered new interface driver ftdi_sio
[   16.033317] USB Serial support registered for FTDI USB Serial Device
[   16.042458] ftdi_sio 1-1.3.4:1.0: FTDI USB Serial Device converter detected
[   16.054942] usb 1-1.3.4: Detected FT232RL
[   16.060884] usb 1-1.3.4: Number of endpoints 2
[   16.067622] usb 1-1.3.4: Endpoint 1 MaxPacketSize 64
[   16.074498] usb 1-1.3.4: Endpoint 2 MaxPacketSize 64
[   16.081911] usb 1-1.3.4: Setting MaxPacketSize 64
[   16.093134] usb 1-1.3.4: FTDI USB Serial Device converter now attached to ttyUSB0
[   16.115673] ftdi_sio: v1.6.0:USB FTDI Serial Converters Driver
```

You can get persistent naming for the NGT-1 USB device with the following udev rule:
```
pi@raspberrypi:~$ cat /etc/udev/rules.d/99-my-usb-device.rules 
SUBSYSTEM=="tty", ACTION=="add", ENV{ID_SERIAL}=="Actisense_NGT-1_1FD34", NAME="actisense"
pi@raspberrypi:~$ canboat/rel/linux-armv6l/actisense-serial /dev/actisense 
2013-09-11-17:37:59.458,0,262386,0,0,33,01,0e,00,34,fd,01,00,00,00,00,00,02,00,00,00,00,00,00,00,00,00,00,01,00,02,00,00,00,00,00,00,00,00
```

I assume the serial number above is unique, so you can find out information about your device to base the udev rule on with

    udevadm info -q all -n /dev/ttyUSB0