# Use

`replay` reads `raw` format messages from `stdin` and re-emits them on `stdout` at their **original timing**. It looks at the timestamp in the first field of each line and delays by the difference between this and the previous message. If that difference is outside the range 0..10 seconds the message is sent immediately (so large gaps and out-of-order/garbage timestamps do not stall the replay).

This lets you feed a recorded log back into the toolchain as if it were arriving live — useful for demos, testing and debugging downstream consumers.

# Usage

    replay [-d] [-version]

| Option | Meaning |
| ------ | ------- |
| `-d` | debug |
| `-version` | print version and exit |

Input is read from `stdin`, output written to `stdout`.

# Example

Replay a capture in real time into the analyzer:

    cat capture.raw | replay | analyzer

Or back onto a CAN bus (see [[socketcan-writer]]):

    cat capture.raw | replay | socketcan-writer vcan0
