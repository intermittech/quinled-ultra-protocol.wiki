Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Timing and clock

## TIME: the host clock at the end of the frame

Every header carries **TIME**: the host's microsecond clock at the end of the frame, the falling edge of the header's
last bit, modulo 4,194,304,000 µs (2^22 × 1000: it wraps every 69.9 minutes, on a whole millisecond). A TIME at or
above that is an invalid header. Every board sees that moment within gate delays, so it is the same moment on the
whole chain.

**The host computes TIME** when it builds the frame, from the moment the frame starts on the wire plus the frame's
duration at the port's [profile](Physical-Layer):

```
duration = (bits − 1) × period + the last bit's HIGH        (the frame ends with the last falling edge)
TIME     = start + duration
```

- Every bit of a profile has the same period, so the duration depends only on the bit count and the last bit's value
  (the header's CRC). Use the backend's real ticks, never a nominal rate or rounded ns: the
  [golden traces](Test-Vectors) give the exact edges for PARLIO and RMT. The integer timestamp error stays within 2 µs.
- The start offsets in the slots (below) are part of the frame, so they depend on TIME and TIME depends on them. A
  host stamps the offsets against an estimate, computes TIME, then stamps against the TIME it writes. An offset only
  changes when the frame's ms flips.
- What matters is that TIME advances like the host's clock. A constant error just shifts every board the same way.

## The shared clock on the board

Each board:

- notes its own clock at every frame end and tracks the offset and rate of its clock against TIME;
- treats a jump of TIME as a host reboot: it moves its running times along and restarts its SEQ tracking;
- unwraps TIME around its own clock (a gap of up to ±34.95 minutes). The wrap is a whole number of ms, so a board's
  ms are the host's ms, whatever moment of the host's uptime it first synchronized at (after a standby power-up
  hours into it too).

Between frames the boards run on their own clocks (the MCU's internal oscillator, within ±2.2 %). The refresh, at
least every 200 ms, keeps them locked. A receiver answers on the [return channel](Return-Channel) only after at least
1 s of valid headers with its measured rate within ±200 ppm of the host's; 2 s without valid timing unlocks it again.

## Start times

SET and PIXEL_FX carry a start time in ms **relative to the host ms of the frame they are in**, floor(TIME / 1000):

| Slot | Field | Range |
|---|---|---|
| SET | bytes 28-29, int16 ms | ±32.767 s |
| PIXEL_FX | bytes 4-7, int32 ms | ±24.8 days |

- **One absolute start, re-stamped per frame:** the host keeps one absolute start time per command (by default a
  short delay after the command, `start_delay`) and fills in the offset for each frame it sends it in. So:
  - every copy of a command, and every board that gets it, starts at the same moment;
  - a copy that arrives late (negative offset) catches up: the board starts the transition or effect where the others
    already are;
  - effects run in phase on every board.
- **Rounding, once:** the host rounds the absolute start to its ms (half up) and writes that ms minus the frame's
  floor(TIME / 1000). Every frame, repeat and STREAM item of one start then names the same host ms, so every board
  switches all of them on the same tick (a hand-off between boards never goes dark or overlaps for a tick), at most
  500 µs from the requested start plus the boards' clock lock and tick.
- **Long-running pixel effects:** the host renews a PIXEL_FX START before its int32 ms run out (about every 20 days);
  a renewal changes nothing on the strip ([Local pixel effects](Pixel-Effects#0x0b-pixel_fx)).
- **Choosing `start_delay`:** it should cover the time until the first copy reaches its board: about one frame time,
  more when a board has several commands queued (one slot per frame per board). A frame takes 3.1 ms for 8 boards at
  800 kHz but 65 ms for 50 boards at 200 kHz ([Limits](Limits)), so the delay grows with the port. The C99 sender
  computes it from the frames a change needs (`start_delay_us = -1`). A copy that arrives late still works, it just
  catches up.
- **Without a trailer:** on a local UART / SPI / I2C link the offsets count from the moment the board accepted the
  packet instead
  ([`docs/transport.md`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/docs/transport.md)).

## Signal loss

If no valid frame arrives for the signal-loss timeout ([CONFIG 9](Config-Ids), default 3 s), the board applies
[CONFIG 8](Config-Ids):

- **hold** (the default);
- **off**;
- **fade off;**
- **the stored signal-loss level** ([SCENE](Slot-Types#0x08-scene) selector 1), with its fade.

The next valid frame resumes. A host that pauses its line on purpose (after a firmware update it stays quiet for
2.1 s) keeps the timeout above that pause, or uses hold.
