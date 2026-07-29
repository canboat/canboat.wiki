# Use

`candump2analyzer` will translate the dump format created by various Linux [candump](https://manpages.debian.org/testing/can-utils/candump.1.en.html) programs into a format suited to pipe to [[analyzer]].

It understands the formats produced by various candump programs, which, unfortunately, do not all produce the same output.
The formats understood are:

| Variation | Example output |
| --------- | -------------- |
| Angstrom | `<0x18eeff01> [8] 05 a0 be 1c 00 a0 a0 c0` |
| Debian   | `can0  09F8027F   [8]  00 FC FF FF 00 00 FF FF` |
| sl       | `(1502979132.106111) slcan0 09F50374#000A00FFFF00FFFF` |
| tshark   | `29.555750 ? CAN 16 XTD: 0x09fd0223   00 49 02 1c a7 fa ff ff` |


# Usage

    candump2analyzer [-version] [<infile>]

When no `<infile>` argument is present, `stdin` is used. Output is always to `stdout`. 

# Example

    candump can0 | candump2analyzer | analyzer

