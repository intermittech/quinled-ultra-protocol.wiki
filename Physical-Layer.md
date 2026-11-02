Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Physical layer

One data line plus GND per port, from the host to the first board, and from each board's data output to the next
board's input. The pulses look like WS28xx data, at a speed the host picks **per port**. The normative timing
contract, with every margin, is the repository's
[`docs/timing.md`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/docs/timing.md).

## Levels and links

- **Idle level:** LOW. An undriven line counts as LOW.
- **QuinLED Dig2Analog-Plus-5ch data pin:** a single-ended 5 V logic signal. Use a controller with a proper 5 V data
  output; 3.3 V data doesn't give the input the margin it needs.
- **QuinLED Diff-Power port:** the same bit stream over RS-485 (one twisted pair in a UTP cable), 1-100 m per segment.
  The receivers pass it on without re-timing it.
- **Strips behind a Diff-Power-UR-Digital-M** never see these pulses: the receiver makes fresh, chip-compliant pixel
  data for its strip.

## Bits

Every bit starts with a rising edge. **The length of the HIGH pulse is the bit value**; the LOW after it only
separates the bits. MSB first.

| Profile (id) | Bit period | '0' HIGH | '1' HIGH | Use |
|---|---|---|---|---|
| 800 kHz (0) | 1,250 ns | 312.5 ns | 937.5 ns | normal; every port starts here |
| 600 kHz (1) | 1,666.7 ns | 416.7 ns | 1,250 ns | fallback |
| 400 kHz (2) | 2,500 ns | 625 ns | 1,875 ns | fallback (a Dig2Analog-Plus-5ch pin never picks it by itself) |
| 200 kHz (3) | 5,000 ns | 1,250 ns | 3,750 ns | recovery, long chains |

LOW = period − HIGH. The durations are exact sample counts of a 9.6 MHz clock (12 / 16 / 24 / 48 samples per bit);
the C99 sender library gives the exact ticks for ESP32 PARLIO and RMT at 40 or 80 MHz ([Sender library](Sender-Library)).
A sender's residual HIGH / period error stays within 10 ns of those durations.

| | Rule |
|---|---|
| LOW inside a frame | < 10 µs. A LOW of 10-280 µs is invalid, never a reset |
| Reset gap the host sends between frames | ≥ 500 µs (`ULTRA_FRAME_GAP_US`), or more if a board's descriptor asks for it |
| Reset a board recognises | ≥ 280 µs |
| Profile changes | never inside a frame; only between frames, after any response window or flash wait, then a new preamble |

## Choosing the profile

- **A Diff-Power port** starts at 800 kHz and steps down to 600, 400 or 200 kHz from the margins its receivers
  measure. It may leave 800 only when every node on the port (apps and bootloaders) is a known Ultra receiver; an
  unknown node or a real pixel on the line keeps it at 800. The typical chain (30 + 3 + 3 m) stays at 800 with
  margin; eight worst-length 100 m segments need 200.
- **A Dig2Analog-Plus-5ch pin** takes its profile from the configured board count: **1-20 boards 800 kHz, 21-34
  600 kHz, 35-50 200 kHz**; more than 50 are refused. A one-way pin has no measured margins, so it never steps on its
  own, and a manual choice may only be slower than this table.

## How the boards decode

- **Sampling:** the CH32V203 samples the line at 36 MHz, the CH32V407 at 50 MHz. A HIGH at or above the profile's
  threshold is a '1': 22 / 30 / 45 / 90 samples on the V203, 31 / 42 / 62 / 125 on the V407. The raw clock may be off
  by ±2.2 %; the thresholds keep their margin across that.
- **Rate detection:** before it reads HIGH widths, every app and bootloader measures the rising-edge spacing of a
  frame and picks the profile; it executes commands only after three valid headers in a row at that rate. Losing
  valid headers for 2 s sends it back to detection, with its outputs on their [signal-loss](Config-Ids) setting.
- **Forwarding:** a board passes the line on through its forwarding gate without re-timing it, so pulse distortion
  adds up per hop. The timing budget sets the board limit per port type ([Limits](Limits)).

## Data rate and frame time

A frame is 256 × N + 64 bits (N = boards), plus the 500 µs reset:

| Boards (N) | Profile | Frame + reset | Frames per second, max |
|---|---|---|---|
| 1 | 800 kHz | 0.90 ms | ~1,110 |
| 8 | 800 kHz | 3.14 ms | ~318 |
| 8 | 200 kHz | 11.06 ms | ~90 |
| 20 | 800 kHz | 6.98 ms | ~143 |
| 34 | 600 kHz | 15.1 ms | ~66 |
| 50 | 200 kHz | 64.8 ms | ~15 |

See also [Limits](Limits).
