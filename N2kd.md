The n2kd reads parsed output from [[analyzer]] in *json* format, stores it and then sends it on to TCP clients, still in *json* format.

The TCP clients either get a single 'dump' of all data received within the last 120 seconds and AIS data received within the last 6 minutes, or a continuous stream of data as it is received.

The current use case for 'dump' mode is for web clients which can easily perform AJAX requests but are incapable of listening to TCP or UDP broadcasts.

    usage: n2kd [-d] [-o] [-t <timeout>] [-p <port>]

    -d: debug mode
    -o: stream output on stdout as well
    -t <timeout>: override default expiration timeout of 120s for received PGNs 
    -p <port>: override default listening port of 2597




