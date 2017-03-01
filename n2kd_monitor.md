The `n2kd_monitor` program is a small Perl program that, as it name suggests, monitors your [[N2Kd]] program. It is written in Perl because it is not performance critical, and uses UNIX calls to fork processes and pipe programs together.


### Prerequisites

* A working Perl installation with ConfigReader::Simple installed.

To install Perl, use your package manager. It's probably installed already. To install ConfigReader, use

```
sudo cpan install ConfigReader::Simple
```

### Use
`n2kd_monitor` is useful because it does the following things:

* Monitor whether your Actisense NGT-1 gateway is connected to the system. Once it is, it starts the pipeline that performs the real work.
* Monitor whether the pipeline crashes. This relieves the programs from having to do any complicated stuff: when they are out of memory, crash or the Actisense device is unplugged they can just quit.
* Optionally keep a secondary monitor program alive. This functionality is not useful yet since this program does not exist yet in an open source format.

### Configuration
It uses a configuration file, currently hardwired to `/etc/default/n2kd`.
This can contain five variables:

    ACTISENSE_PRIMARY_DEVICE=<devicename>
    ACTISENSE_SECONDARY_DEVICE=<devicename>
    MONITOR=false
    N2KD_OPTIONS=
    ANALYZER_OPTIONS=

For example the options that are in use on Merrimac are:

    ACTISENSE_PRIMARY=/dev/actisense-can
    MONITOR=true
    N2KD_OPTIONS=--src-filter !3
    ANALYZER_OPTIONS=-clocksrc 36


### Pipeline

The pipeline kept alive by n2kd_monitor is
               
    +--> actisense-serial     <=> Primary Actisense device
    |          |
    |          v
    |  [ actisense-serial ]   <=> 2nd Actisense device 
    |          |
    |          v
    |      analyzer           # Decodes messages
    |          |
    |          v
    |         n2kd            # TCP server
    |          |
    |          v
    +----------+

In these every component does a single thing well:

* [[actisense-serial]] reads and writes to a single NGT-1.
* [[analyzer]] decodes messages to json format.
* [[n2kd]] serves as a TCP server.

This is done by creating an unnamed pipe:

    pipe(PIPEREAD, PIPEWRITE)

and then after those pipe halves are reassigned to stdin and stdout the pipeline is called.

    open STDIN, '<&PIPEREAD' or die "Can't read PIPEREAD: $!";
    open STDOUT, '>&PIPEWRITE' or die "Can't reassign PIPEWRITE: $!";
    open STDERR, '>>', $N2KD_LOGFILE or die "Can't write to $N2KD_LOGFILE $!";
    ...
    exec '/bin/bash', '-c', "actisense-serial -t 10 $ACTISENSE_PRIMARY | analyzer -json | n2kd $N2KD_OPTIONS";
    

### Message format
There is a bit of an asymmetric relationship in n2kd_monitor. Because it passes messages through [[analyzer]] in json mode any data served up by n2kd will be in json format. Messages being sent to n2kd are passed on directly to actisense-serial, so they have to be in the 'raw' ASCII format that that program understands.

### Typical use
Once you have this started, it can be used in four typical manners:

* As a source of NMEA0183 data by connecting to [[n2kd]] port 2599. This can be used by applications that understand standard NMEA0183 streams. The author uses OpenCPN and iNavX.
* As a source of NMEA 2000 data in JSON format by connecting to [[n2kd]] port 2598. This will stream messages as they are received.
* As the target of an AJAX call from a JavaScript program running on a website, through a PHP proxy usually. The proxy will connect to the [[n2kd]] port 2597, and it will automatically receive all data received in the last 30 seconds after 2 seconds, after which the connection will be closed.
* As the target of a TCP connection that sends a line containing a 'raw' ASCII N2K message. This message will be passed on to the [[actisense-serial]] program.

An example of the last is a call to order all NMEA 2000 devices on the bus to transmit their product information:

    ./send-message/format-message 255 request_pgn 126996 | nc -q 0 localhost 2597

Note: the -q 0 option to nc is optional; it causes the above command not to wait for the n2kd to respond with its JSON status.