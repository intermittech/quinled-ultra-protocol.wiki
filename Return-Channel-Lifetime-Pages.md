Boards covered: [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Return channel: lifetime and diagnostics pages

Pages 0x0C LIFETIME (the board's odometer), 0x0D DIAG (diagnostics, three parts) and 0x13 LINK_STATS (the measured
line).

Part of the [Return channel](Return-Channel): [timing](Return-Channel-Timing) · [pages: status and
identity](Return-Channel-Pages) · [pages: power and energy](Return-Channel-Power-Pages) · [pages: lifetime and
diagnostics](Return-Channel-Lifetime-Pages) · [LIFE_SYNC](Lifetime-Sync) · [digital ports](Return-Channel-Digital-Ports)
· [a host's checklist](Return-Channel-Host).

## 0x0C LIFETIME: the board's odometer

[Feature bit 17](Return-Channel-Pages#feature-bits): the board's lifetime record, kept across power cuts (stored with the lifetime energy, ENERGY page; a
factory reset keeps it). The values as they are now: the stored ones and what came since.

| Offset | Size | Field (`ULTRA_LT_*`) |
|---|---|---|
| 0 | 3 | time powered, 0.1 h |
| 3 | 3 | time with an output on, 0.1 h |
| 6 | 3 | power-ups |
| 9 | 2 | overload trips (saturating) |
| 11 | 2 | short-circuit trips (saturating) |
| 13 | 3 | supply dips |
| 16 | 1 | the highest MCU die temperature, 0.5 °C (0 = none yet) |
| 17 | 1 | the highest input current (~100 ms average), 0.5 A, saturating |
| 18 | 1 | watchdog resets (saturating) |
| 19 | 2 | firmware updates (starts with a new app version) |
| 21 | 3 | the record's writes (its flash wear) |

The counters are their low 24 / 16 bits. For Home Assistant the times and counters are `total_increasing`.

## 0x0D DIAG: diagnostics

Feature bit 18. Three parts: POLL argument 0 (slot byte 7) = the part; parts 3-255 answer UNSUPPORTED. Part 1 is
banked (argument 3, [banks](Return-Channel#the-rw-frame)).

Part 0, the running board:

| Offset | Size | Field (`ULTRA_DG_*`) |
|---|---|---|
| 0 | 1 | this start's reset cause (as STATUS 7) |
| 1 | 1 | the last run's breadcrumbs (kept by a watchdog, software or pin reset): the exception's cause (RISC-V mcause; 0 = a watchdog reset without one); 0xFF = none kept (a power-up) |
| 2 | 2 | ... where the exception came from (the address's low 16 bits) |
| 4 | 3 | ... how long that run had been up, s (saturating) |
| 7 | 2 | CPU load of the last second, 0.1 % |
| 9 | 2 | the busiest second since power-up, 0.1 % |
| 11 | 2 | frame captures dropped since power-up (saturating) |
| 13 | 2 | frame ends not classified (saturating) |
| 15 | 2 | ms the main loop ran late (saturating) |
| 17 | 2 | reserved |
| 19 | 1 | flash operations failed in a row (0: the last one succeeded) |
| 20 | 1 | records waiting to be written: 0x01 settings, 0x02 calibration, 0x04 stored levels, 0x08 lifetime (a write due, waiting for the flash to admit it and for the write budget: a regular one also for the outputs to go dark; a receiver: also a dip's write that couldn't be made then, which doesn't wait for dark); 0x10 reserved; 0x80 not a record: the lifetime record's flash-wear allowance is used up (the receiver: 32,768 writes + one per 3 h powered). It is written again once a run earns a write: 3 h powered without a cut at the most; shorter runs don't add up, and their counts are lost at the cut |
| 21 | 1 | why the settings / calibration / stored levels wait: 0 nothing pending, 1 debounce (the last change under 2 s old), 2 waiting for dark (the outputs are bright and the hour's write while bright is used), 3 the write budget, 4 the hold-off after a failed flash operation, 5 the 3.3 V rail too low to write |
| 22 | 1 | the reported input load, % of its qualified operating limit (0xFF = not measured) |
| 23 | 1 | ... its peak (0xFF = not measured) |

Part 1, the fault memory (the lifetime record's: kept across power cuts once stored) and the calibration trend:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | the last trip: 1 short, 2 overload (bits 0-1) \| its current (a short's peak), 2 A steps (bits 2-7, saturating); 0 = none |
| 1 | 2 | ... the lit hours then (LIFETIME's lit time, saturating) |
| 3 | 1 | the last supply dip: its lowest reading, % of its reference; 0 = none |
| 4 | 1 | ... how long, × 10 ms (255 = longer) |
| 5 | 1 | ... the input current at its lowest reading, 0.5 A (saturating) |
| 6 | 1 | the last abnormal reset: 1 watchdog, 2 an exception (then the watchdog) (bits 0-1) \| the exception's mcause (bits 2-7); 0 = none |
| 7 | 1 | ... how long that run had been up, h (saturating) |
| 8 | 5 | CH1-CH5 (the bank's): the calibration trend, the newest stored test at 100 % against the first, % (int8, −128 = not known) |
| 13 | 2 | ... over how many lit hours (0xFFFF = not known) |
| 15 | 1 | tests in that history (0 = not known) |
| 16 | 8 | reserved |

The fault memory is set when the fault happens and stored with the lifetime record's next regular write (never a write
of its own). The Diff-Power-UR-Analog-M's firmware doesn't measure the input load nor keep a calibration history:
those fields say "not measured" / "not known".

Part 2, the return link (not banked):

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | why the board declined answers since this part was last read: 0x01 its clock not locked, 0x02 too late, 0x04 busy (flash), 0x08 an answer rate it doesn't support, 0x10 contention. Reading clears what it reported |
| 1 | 1 | its rate lock is valid (0 / 1) |
| 2 | 1 | its timing is qualified (0 / 1) |
| 3 | 1 | the answer rates it supports (bit = rate) |
| 4 | 20 | zero |

## 0x13 LINK_STATS

The pulse widths an ingress has measured, so the hub can pick a port's [profile](Physical-Layer#choosing-the-profile)
from real margins. POLL argument 0 the ingress, argument 1: 0 snapshot, 1 snapshot and clear; argument 2 the part. A
part-0 request freezes both parts under a new epoch; part 1 then reads that frozen snapshot. Never combine parts of
different epochs or boots, and drop a snapshot older than 2 s. A link that doesn't sample answers UNSUPPORTED.

| Part | Content (u16 big-endian unless noted) |
|---|---|
| 0, widths | port (0, u8), PHY (1, u8), flags (2: 0x01 valid, 0x02 scheduling locked, 0x04 overflow, 0x08 warning, 0x10 a lower rate may be needed), the sample quantum in ns (3, u8); '0' HIGH min / max / mean (4 / 6 / 8), '1' HIGH min / max / mean (10 / 12 / 14), '0' and '1' counts (16 / 18), invalid runs (20), epoch (22) |
| 1, context | port (0), profile (1; 255 = none), the same flags (2), the supported profiles (3); epoch (4), period min / max (6 / 8), inter-bit LOW min / max (10 / 12), CRC-valid frames (14), CRC-bad frames (16), missing training frames (18), the sample-to-host scale uncertainty in ppm (20) |

"A lower rate may be needed" is set after three bad one-second windows in a row; it never switches the profile by
itself. A host never steps up on its own: a faster profile needs an explicit commissioning probe (60 clean windows).
The method: [`docs/timing.md`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/docs/timing.md#per-hop-statistics-port-policy-and-commissioning--ha).
