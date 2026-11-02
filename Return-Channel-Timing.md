Boards covered: [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Return channel: timing

The response window after an RW frame, the rates and the slot pitch, and each board's burst in its slot.

Part of the [Return channel](Return-Channel): [timing](Return-Channel-Timing) · [pages: status and
identity](Return-Channel-Pages) · [pages: power and energy](Return-Channel-Power-Pages) · [pages: lifetime and
diagnostics](Return-Channel-Lifetime-Pages) · [LIFE_SYNC](Lifetime-Sync) · [digital ports](Return-Channel-Digital-Ports)
· [a host's checklist](Return-Channel-Host).

## Window timing

All times from **t0 = the last falling edge of the RW frame** (the header's last bit) as each board measures it, in
the controller's microseconds (a board scales them with the clock rate it measured).

| After t0 | Who | What | Constant |
|---|---|---|---|
| 60-150 µs | host / sender | drives the line LOW from t0 for at least 60 µs (aim: 80 µs), then stops driving | `ULTRA_RW_RELEASE_MIN_US`, `ULTRA_RW_RELEASE_US` |
| 250-900 µs | every board taking part | turns around: its forwarding gate held closed (output LOW), its upstream port drives | `ULTRA_RW_DIR_MIN_US`, `_MAX_US` |
| 920-977 µs | every board taking part | the turnaround check: the line HIGH ≤ 5 µs, read back | `ULTRA_RW_CHECK_US`, `_CHECK_HIGH_US` |
| s_i = 1000 + i × pitch | the board with index i | its burst | `ULTRA_RW_FIRST_US`, `ultra_rw_slot_us` |
| W = 1000 + R × pitch | every board taking part | forward mode again, within W .. W + 80 µs | `ultra_rw_window_us`, `ULTRA_RW_END_US` |
| ≥ W + 200 µs, and the reset LOW after W + 80 µs | host | the next frame (W + 580 µs at a 500 µs gap) | `ULTRA_RW_HOLDOFF_US`, `ultra_rw_next_us` |

| Rate | UART | Pitch (`ultra_rw_slot_us`) | W at R = 8 | W at R = 16 |
|---|---|---|---|---|
| 0 | 1 Mbaud | 500 µs | 5,000 µs | 9,000 µs |
| 1 | 500 kbaud | 835 µs | 7,680 µs | 14,360 µs |
| 2 | 250 kbaud (the default for eight hops) | 1,505 µs | 13,040 µs | 25,080 µs |

The pitch is `(335 << rate) + 165` µs: the burst's 33 bytes (330 bit times) plus the start tolerances below, the
byte gaps, the transmitter's release and the guard before the next slot, with about 17 µs to spare at every rate.
The answer rate is separate from the forward profile; a 500 kbaud or 1 Mbaud return path needs its own bench
qualification.

## The burst

Board i, in its slot:

1. The line goes HIGH at **s_i − 20 .. s_i + 80 µs** (`ULTRA_RW_EARLY_US`, `_LATE_US`). Slot 0: not before s_0 − 5 µs
   (`ULTRA_RW_EARLY0_US`), so its lead byte comes after the check pulses (below).
2. The first start bit **2-10 µs** later (`ULTRA_RW_START_MIN_US`, `_START_MAX_US`).
3. **One lead byte 0xFF** (`ULTRA_RSP_LEAD`, `ULTRA_RW_LEAD_BYTES`), then the **32-byte answer**: UART 8N1, LSB first,
   at the POLL's rate.
4. The line LOW again (idle) by **s_i + pitch − 30 µs** (`ULTRA_RW_GUARD_US`), the lead byte included.

**Why the lead byte:** the turnaround checks' pulses (920-982 µs, plus the hop delays) reach the hub, and its UART
takes each one for the start of a byte. At 250 kbaud such a junk byte can still be running when slot 0 starts. A 0xFF
has one falling edge, its own start bit: whatever the hub's UART made of the pulses and of the short HIGH before it,
the lead byte's data and stop bits give it **at least 9 bit times of HIGH before SYNC's start bit**
(`ULTRA_RW_SYNC_IDLE_BITS`).
