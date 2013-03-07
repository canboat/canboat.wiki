The `n2kd` program reads parsed output from [[analyzer]] in *json* format, stores it and then sends it on to TCP clients, still in *json* format, and converts the stream to a NMEA0183 data stream.

It provides three distinct TCP servers:

1. A caching JSON server.  The default port number is 2597 and can be overruled with -p.
2. A streaming JSON server. The client continuously receives JSON messages as they are received by n2kd. The port number is always one higher than the AJAX server. This server is useful for clients that are able to keep an open TCP socket and are interested in changes in values and need to respond immediately.
3. A NMEA0183 stream. Certain messages received are translated into NMEA0183 ASCII stream. The port number is always two higher than the AJAX server.

### The caching JSON server

This server has been developed as a backend for HTTP servers that fulfill AJAX requests. I personally use a small PHP script that opens a connection to this server and just passes everything on.

This server does the following for every incoming client connection:
* Wait for 500 ms
* Send the latest message from all sources received within the last 120 seconds and AIS and SonicHub data received within the last 6 minutes. 
* Close the connection.

### The streaming JSON server

This server does not processing on the incoming data received from analyze. It just passes on each record as it is received. Thus this can be used to provide a 2nd (or 3rd... etc) consumer of the JSON messages.

I personally use this with small scripts that monitor a particular value and then send alarms, switch off consumers etc. -- for instance when the battery voltage goes below 24V all consumers are switched off.

### The NMEA0183 server

This server also streams -- ie. it never closes the connection itself. As NMEA 2000 messages are received it will check if it knows the NMEA0183 equivalent and if so it converts it and sends it out.

The NMEA0183 messages that can be generated are:
* Compass heading sentence HDG, HDM or HDT from PGN 127250.
* Wind data sentence MWV from PGN 130306.
* Depth sentence DBK, DBS or DBT from PGN 128267.

This is a recent addition and likely to improve, and change, over time.

TODO: Add support for GPS and AIS data.



## Usage

    usage: n2kd [-d] [-o] [-t <timeout>] [-p <port>] [--src-filter <list>]

    -d: debug mode
    -o: stream output on stdout as well
    -t <timeout>: override default expiration timeout of 120s for received PGNs 
    -p <port>: override default (first) listening port of 2597
    --src-filter <list>: Filter out N2K sources for forwarding to the NMEA0183 stream



