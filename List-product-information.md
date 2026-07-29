list-product-information can be used to show which devices are present on the NMEA 2000 bus, and what software version these are running.

An example output is:

    $ /usr/local/bin/list-product-information
    Product Information:
    60: MasterBus NMEA Interface         1.061.00
    36: PB200 WeatherStation             1.600,1.611,1.001,1.611,00044-802-2-01,HW6,OEM0
     0: NMEA 2000 PC Interface (NGT-1)   1.090, 2.190NGT-1-USB  hv1.03
     2: 508 Wind Sensor                  R1.00
     4: RC42    _Rate compass            1100    130100
    26: IS20    _Graphic instr.          1100    120200
    18: WB20    _Basestation             01000_E 0201  0100
    40: IS20    _Combi instr.            1100    120200
    35: DST200                           1.002,1.02244-127-3-01,HW9,OEM0
     1: Triton Display                   01000_E 2.9.0  RR20566C
    43: NAIS-400                         040200.01.07.11Navico NAIS-400 Class B AIS
     3: AC42    _Autopilot               1100    130200
    11: RS80    _Class D DSC VHF         01000_E 0210
     5: SonicHub                         10.2337                         1.0

It needs a running server to talk to — `canboat server`, or a pipeline ending in [[n2kd]]. (It used to require the C `n2kd_monitor`, which was removed in v8.)

It works by broadcasting an ISO Request for PGN 126996 (Product Information) —
and 126998 (Configuration Information) — and listening for the replies. The
listing above is built from the 126996 responses.

It is a PHP script in `util/`, not a compiled program.