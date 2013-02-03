The `n2kd` program reads parsed output from [[analyzer]] in *json* format, stores it and then sends it on to TCP clients, still in *json* format, and converts the stream to a NMEA0183 data stream.

It provides three distinct TCP servers:

1. An AJAX compatible server. The client is held on wait for 500 ms and then receives the latest message from all sources received within the last 120 seconds and AIS and SonicHub data received within the last 6 minutes. This server is useful for web clients that can perform AJAX requests but cannot work with permanently open TCP sockets or UDP broadcasts. The default port number is 2597 and can be overruled with -p.
2. A JSON stream. The client continuously receives JSON messages as they are received by n2kd. The port number is always one higher than the AJAX server.
3. A NMEA0183 stream. Certain messages received are translated into NMEA0183 ASCII stream. The port number is always two higher than the AJAX server.

The NMEA0183 messages that can be generated are:
* Compass heading sentence HDG, HDM or HDT from PGN 127250.
* Wind data sentence MWV from PGN 130306.
* Depth sentence DBK, DBS or DBT from PGN 128267.

TODO: Add support for GPS and AIS data.

Usage:

    usage: n2kd [-d] [-o] [-t <timeout>] [-p <port>] [--src-filter <list>]

    -d: debug mode
    -o: stream output on stdout as well
    -t <timeout>: override default expiration timeout of 120s for received PGNs 
    -p <port>: override default (first) listening port of 2597
    --src-filter <list>: Filter out N2K sources for forwarding to the NMEA0183 stream




