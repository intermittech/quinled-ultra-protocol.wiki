Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Limits

## Boards per port

The limit is **per port type**, never one number for all ports. No board re-times the signal it passes on: each
forwarding gate adds its pulse-width error, so the timing budget sets the count.

| Port type | Boards | Line profile |
|---|---|---|
| **QuinLED Diff-Power port** (RS-485, 1-100 m per segment) | **up to 8 receivers**; a 9th is refused | 800 kHz normally; 600 / 400 / 200 kHz from the measured margins. The typical 30 + 3 + 3 m chain stays at 800 with margin; eight worst-length 100 m segments need 200 |
| **Dig2Analog-Plus-5ch data pin** (single wire) | **up to 50 boards**; more are refused | by the board count: 1-20 boards 800 kHz, 21-34 600 kHz, 35-50 200 kHz. A manual choice may only be slower |

Every board can sit anywhere in a chain, and the receivers mix freely on a Diff-Power port: Diff-Power-UR-Analog-M
and Diff-Power-UR-Digital-M receivers ([line mode](Pixel-Effects#line-mode-config-75) CHAIN), several of each, up to
the port's 8. Only a STREAM port (a pixel line) takes one receiver alone.

**Slot plan re-arm:** each board holds its own slot and forwards the rest. After a frame it re-arms that plan only
after **200 µs** of LOW with no edge (`ULTRA_RW_REARM_US`, every board's Ultra plan; never in a released HIGH): past
the host's release (by 150 µs, `ULTRA_RW_RELEASE_US`), so the boards behind see the release, and before the 250 µs
late-release reject and the 280 µs reset. The WS2805 / WS2915 modes keep their 100-150 µs frame end (no release there).

The sender library and the ESPHome component refuse a port above its limit (and a Dig2Analog-Plus-5ch pin faster than
its board count allows) before they send anything. The numbers and their budgets:
[`docs/timing.md`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/docs/timing.md); the bench
measurement of the real per-hop error is still to come.

## Frame times

| Boards | Profile | Frame (incl. 500 µs reset) | Frames per second, max | Start-up preamble (4 N + 2 frames) |
|---|---|---|---|---|
| 1 | 800 kHz | 0.90 ms | ~1,110 | 6 frames, ~5 ms |
| 8 | 800 kHz | 3.14 ms | ~318 | 34 frames, ~0.11 s |
| 8 | 200 kHz | 11.06 ms | ~90 | 34 frames, ~0.38 s |
| 20 | 800 kHz | 6.98 ms | ~143 | 82 frames, ~0.57 s |
| 34 | 600 kHz | 15.1 ms | ~66 | 138 frames, ~2.1 s |
| 50 | 200 kHz | 64.8 ms | ~15 | 202 frames, ~13 s |

(See [Physical layer](Physical-Layer).)

**Each board gets one slot per frame,** so:

- **Command throughput:** a board can take one new command per frame. With 3 copies, a burst of commands to one board
  (e.g. SETs to 5 lights) takes several frames. At 50 boards on 200 kHz, 10 commands take about 10 × 65 ms before
  every first copy is out.
- **`start_delay`** grows with the frame time ([Timing and clock](Timing-and-Clock)); the C99 sender computes it.
- **Host-run effects** (a new SET every step) reach each board at most once per frame; with 5 lights on a board,
  each light at most every 5th frame. Let the board interpolate ("glide": the SET's duration = the update interval),
  and keep streamed SETs to a share of the slots ([Effects](Effects)).

## Per board

What a board has comes from its [descriptor](Return-Channel-Pages#0x0f-descriptor). The protocol's ranges:

| | Limit |
|---|---|
| TARGET (lights, channels) | 0-239 |
| Pixel outputs, segments per output | 15 each (0-14) |
| Channels in a light | 5 (base..base+4) |
| CONFIG pairs | 9 per slot |
| Set points (dim to warm) | 4 |
| Descriptor | 6,144 bytes |

The QuinLED analog boards have 5 channels and up to 5 lights; the Diff-Power-UR-Digital-M one pixel output with 4
segments and up to 600 RGB / 500 RGBW / 400 five-channel pixels.

## Fields

| Field | Range |
|---|---|
| SET transition | 0-16,777,215 ms (u24, ~4.7 h) |
| SET start offset | ±32,767 ms (int16) |
| PIXEL_FX start offset | ±24.8 days (int32 ms) |
| PIXEL_FX transition | 0-65,535 ms (u16) |
| Values (M, A, B, min / max power) | 0-65535 = 0-1 |
| Gamma | × 1000, u16 (e.g. 2800) |
| TIME | µs modulo 2^22 × 1000 = 4,194,304,000: wraps every 69.9 minutes, on a whole ms |
