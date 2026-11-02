Boards covered: [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Local pixel effects

A board with a pixel output, the QuinLED Diff-Power-UR-Digital-M, can make its strip's data itself. The hub says
which effect, with which parameters and from when, in one command; the receiver renders every pixel, keeps the frame
rate and the chip's timing, and reports back. Receivers on one line show the same picture because effects run on the
shared [clock](Timing-and-Clock). A strip that runs no effect shows the output's configured source.

On a pixel line the receiver sits in the strip's data path; on a normal Ultra line it sits at any position of a chain
([line mode](#line-mode-config-75)). Three things carry it: the **PIXEL_FX** slot (the effect), **CONFIG 64-77** (the
output), and the pages **0x10 PIXEL** and **0x11 PIXEL_FX** (what the output does and what the firmware has). On a
[digital port](Return-Channel-Digital-Ports) all of them travel as Ultra frames behind a marker. Boards without a pixel
output ignore the slot type and the ids. What an output can do is in the board's
[descriptor](Return-Channel-Pages#0x04-identity) (its PIXEL record: stream, local effects, chain, calibration, marker,
packet stream; segments, pixel and frame-rate limits).

**Constants:** `ULTRA_PIXEL_FX`, `ULTRA_PIXEL_TARGET`, `ULTRA_PX_*`, `ULTRA_PXF_*`, `ULTRA_CFG_PX_*`, `ULTRA_PXC_*`,
`ULTRA_PXG_*`, `ULTRA_PXL_*`, `ULTRA_PIXEL_CFG_*`. **Builders:** `ultra_slot_pixel_fx()` / `ultra_pixel_fx_parse()`,
`ultra_slot_config()`, `ultra_px_config_crc()`.

## 0x0B PIXEL_FX

TYPE 0x0B. TARGET = output << 4 \| segment (`ULTRA_PIXEL_TARGET`); segment 15 is the whole output (TARGET 0x0F for
output 0). A segment beyond the output's declared count is ignored. SEQ per (output, segment), applied once like any
command.

| Bytes | Field |
|---|---|
| 3 | EFFECT: 0 = STOP (end local rendering on this segment), 1-127 the [catalogue](#the-catalogue), 128-255 custom. An id the receiver doesn't have shows Solid |
| 4-7 | START: int32 ms relative to the header's TIME, the effect's time zero on the host clock. It applies when the clock reaches it |
| 8 | SPEED |
| 9 | INTENSITY |
| 10 | PALETTE: 0-127 the catalogue's, 0xFE colour 1 → 2 → 3, 0xFF Effect default (the effect's default palette or its own colours). Every effect takes a palette |
| 11-19 | colour 1, 2, 3 (R, G, B each) |
| 20 | BRIGHTNESS (0 = dark) |
| 21-22 | TRANSITION: u16 ms; the brightness and colour ramps and the crossfade from the effect it replaces |
| 23-24 | SEGMENT START (pixels) |
| 25-26 | SEGMENT LENGTH (0 = to the end of the strip) |
| 27 | FLAGS: 0x01 reverse, 0x02 mirror, 0x0C auto-white (shift 2: 0 = CONFIG 70's, 1 off, 2 accurate, 3 bright), 0x10 STORE, 0x20 LOCK, 0x40 RESTART (`ULTRA_PXF_*`); bit 7 is sent as 0 |
| 28-29 | CUSTOM 1, 2: the effect's extra sliders |

- **STOP never changes the routing:** with the output's source local (CONFIG 77 = 0) the segment goes black; with a
  streamed source the output returns to that stream at a latch.
- **A new effect takes a new START.** Changing only the parameters keeps the START (and so the phase); the receiver
  ramps them. The same slot again with only a new START (and SEQ) is a **renewal** and changes nothing: phase and
  picture continue. A START is an int32 of ms, 24.8 days: a host renews it before then.
- **RESTART** says the slot is not a renewal: the random effects are re-seeded and the time-driven ones begin again at
  START (which must be new). It is an action: never stored, never part of the refresh or a replay.
- **STORE:** this segment's fields (not START and SEQ) and CONFIG 64-76 become the power-on / standalone effect
  (CONFIG 73); EFFECT 0 with STORE clears it. The receiver writes it only in stream mode or while the strip is dark,
  never as a visible pause.
- **LOCK:** with a streamed source, a returning stream doesn't take the strip back. Without it, and with the
  `ULTRA_PXP_STREAM_WINS` policy, it does. CONFIG 77 never changes.
- **Acknowledgement:** read PIXEL_FX part 0 (below); the ACKS page always reports a PIXEL_FX column as "never".

## CONFIG 64-77

TARGET = the output (0-14); all persisted. CONFIG 64-76 are covered by the output's CONFIG CRC (page 0x11 part 0,
`ultra_px_config_crc`).

| Id | Setting | Value (u16) |
|---|---|---|
| 64 | chip | `ULTRA_PXC_*`: 0 WS2812B V5 (RGB, GRB), 1 WS2812B classic, 2 SK6812 RGB, 3 SK6812 RGBW (GRBW), 4 WS2814 RGBW, 5 WS2805 RGBCCT, 6 WS2815; 7 reserved (refused). It gives the timing, the bytes per pixel (3 / 3 / 3 / 4 / 4 / 5 / 3), the default wire order and the reset time |
| 65 | wire order | wire byte k (0-4) = the channel in bits 3k..3k+2 (R 0, G 1, B 2, W 3, CW 4); `ULTRA_PX_ORDER(b0..b4)`; 0 = the chip's own; an invalid one (a channel twice, or one the chip lacks) is ignored. The 24 V WS2814A / F strips are WRGB |
| 66 | pixels | the strip's length, clamped to the descriptor's limit for the chip's bytes per pixel (the Diff-Power-UR-Digital-M: 600 RGB, 500 RGBW, 400 five-channel); 0 = none |
| 67 | frame rate | the requested ceiling (default 60); 0 = as fast as the descriptor's budgets allow |
| 68 | LED current | one channel at 255, mA, at the **strip's** supply (0 = 20 mA): the limiter's estimate |
| 69 | current ceiling | mA in the **output's** power domain; 0 = its rating. The board's input ceiling is [CONFIG 21](Config-Ids); the receiver converts between them with its calibrated model |
| 70 | white | bits 0-1 the default auto-white mode (0 accurate, 1 off, 2 accurate, 3 bright); bits 8-15 the WS2805 white split = the cold-white share (0 = even) |
| 71, 72 | virtual strip | this strip starts at pixel 71 of a virtual strip 72 pixels long (0 = this strip alone); receivers on one spanning effect show the right slice |
| 73 | policy | 0x01 POWER_ON (the stored effect after 2 s of a quiet line from power-up), 0x02 ON_LOSS (the stored effect on signal loss), 0x04 STREAM_WINS (a returning stream takes the strip back unless LOCK); 0 = none |
| 74 | signal-loss timeout | × 100 ms, 5-600 (0 = 30) |
| 75 | line mode | `ULTRA_PXLM_*`: 0 AUTO (the factory default), 1 STREAM, 2 CHAIN. [Below](#line-mode-config-75) |
| 76 | pixel smoothing | `ULTRA_PXS_*`: 0 AUTO (default), 1 ROUND, 2 DITHER, 3 OFF. [Below](#output-step-and-smoothing-config-76) |
| 77 | source | 0 local, 1-16 stream ingress 0-15 (both must be in the descriptor's masks). On the Diff-Power-UR-Digital-M a stream needs line mode STREAM; AUTO and CHAIN keep the source local (a stream AUTO detected replays all the same). A change applies at a complete-frame latch |

## Pages 0x10 PIXEL and 0x11 PIXEL_FX

POLL argument 3 (slot byte 10) selects the output; argument 0 the part (others: UNSUPPORTED). Big-endian.

| Page, part | Content |
|---|---|
| 0x10 part 0, the line | CONFIG 75 as stored (0), the mode in effect (1: 0 undecided, 1 STREAM, 2 CHAIN), flags (2: locked = a right Ultra frame within 2 s, a no-Ultra frame seen, a frame of more than one slot seen, marker frames seen, a local effect runs), the slots of the last Ultra frame (3), then counters: Ultra frames (4), no-Ultra frames (6), long frames (8), windows (10), answers (12), missed windows (14), the bits of the last frame u24 (16), markers (19), BUSY: windows given up at the turnaround (21) |
| 0x10 part 1, the applied configuration | chip (0), bytes per pixel (1), wire order u16 (2), pixels u16 (4), frame-rate ceiling u16 (6), source (8), current ceiling u16 (9), frame bytes u16 (11), the output's CONFIG CRC u16 (13), flags (15: 0x01 count or frame rate clamped) |
| 0x10 part 2, a packet transfer | the [PIXEL_DATA](Slot-Types#0x0c-pixel_data) transfer's SEQ, state, cursor, total, CRC, the last latched SEQ |
| 0x11 part 0, the state | catalogue version u16 (0), effects (2) and palettes (3) the firmware has, chip presets (4), segments (5), maximum pixels for the configured bytes per pixel u16 (6), mode (8: 0 stream, 1 local, 2 standalone), the running effect per segment (9-12), the last PIXEL_FX SEQ applied per segment (13-16), local frames per second × 10 u16 (17), CPU load of the last second in 0.5 % steps (19), the limiter's scale (20, 255 = none), late frames, saturating (21), CONFIG CRC u16 (22). Argument 1 picks the group of four segments (4g..4g+3) |
| 0x11 part 1 | the effect ids the firmware has: bit (id & 7) of byte id >> 3 (ids 0-191; id 0 is never set) |
| 0x11 part 2 | the same for the palettes |

## The catalogue

Effect and palette ids, names and parameter labels are fixed in the repository's
[`catalogue/pixel_fx_catalogue.json`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/catalogue/pixel_fx_catalogue.json)
(version 4: effects 1-36, palettes 0-30; every effect takes a palette, and per effect the catalogue names its Effect
default, the colour slots it still uses while a palette is chosen and what the palette colours; ids are never reused;
`check_catalogue.py` is its checker). A host builds its
effect list from it and asks page 0x11 which of them the receiver has:

| Receiver | Effects | Palettes |
|---|---|---|
| Diff-Power-UR-Digital-M on the CH32V203 | 35 (Pacifica, id 18, is left out for flash) | 31 (0-30) |
| Diff-Power-UR-Digital-M on the CH32V407 | 114 (1-36 and 37-114) | 49 (0-48) |

The V407's extra effects and palettes are listed in its firmware's board catalogue, which the ESPHome component
carries too; page 0x11 part 0 reports that board's catalogue version.

## Output step and smoothing (CONFIG 76)

The receiver can do the gamma, the brightness and the auto-white at 16 bits and round at the end, to the strip's
8 bits. A dither adds an ordered, stateless threshold (from the host frame index and the pixel index) first:
receivers on one frame grid make the same bytes, and the average over 256 frames is the 16-bit value.

| CONFIG 76 | Smoothing |
|---|---|
| 0 AUTO (default) | dithers from `ULTRA_PXS_AUTO_FPS` = 50 frames a second, only in channels at wire level `ULTRA_PXS_AUTO_MIN_LEVEL` = 4 and up (one step is then at most 25 % of the light); rounds the rest and everything below 50 frames. Both numbers are bench items |
| 1 ROUND | one rounding |
| 2 DITHER | always the ordered dither |
| 3 OFF | 8-bit processing |

## Line mode (CONFIG 75)

A receiver whose output's descriptor has CHAIN can run on a **normal Ultra line**: plain Ultra frames (N slots and the
header), no markers, no pixel stream. A hub checks the descriptor before it sends CONFIG 75 = 2.

| CONFIG 75 | Mode |
|---|---|
| 0 AUTO (default) | the receiver decides once per power-up from what it sees: Ultra frames = CHAIN; a marker, or frames that are no Ultra frame = STREAM, which replays the incoming waveform whatever the saved pixel count, SOURCE or stored effects (no local effect or signal-loss fallback takes over) until a reboot or a forced mode. Silence decides nothing: after 2 s the strip is let go (a stored power-on effect may run) and the mode stays open, so a line that starts later still ends in CHAIN |
| 1 STREAM | a pixel line: the hub's pixels pass, polls behind markers |
| 2 CHAIN | a normal Ultra line: the receiver takes the slot of its position and shows only its own effects (no effect = a dark strip); a pixel stream is not shown |

A change takes effect at once. On a CHAIN line the receiver holds its own slot and forwards the rest (descriptor
LINK: RETURN, RELAY, FORWARD, MARKER, UPDATE_FORWARD), at any position (flag LONG: there are boards behind it). It
answers a POLL in the normal [Ultra window slot](Return-Channel-Timing) and relays the answers of the boards behind
it, but not before it has measured the host clock and trained its line (about the first second): the POLL counts as
missed and the hub asks again. A window it gives up at the turnaround (the line above still driven) counts as BUSY.

## What a hub must do

- **Send a header** (a poll or a NOP frame) **at least once a second** to a port with a local effect: the receiver's
  effect phase and frame grid come from the header's TIME. (On a normal line every frame has one.)
- **Keep the marker rules** of the [digital port](Return-Channel-Digital-Ports): at least 500 µs LOW before a marker,
  the whole frame, at least 500 µs LOW after; no pixels inside a window.
- **One owner per strip:** a local effect and a streamed source on one output exclude each other. Before streaming
  again, send PIXEL_FX 0; the receiver hands the strip back inside a latch gap, whole frames only.
- **Parameters keep the phase;** a different effect, or RESTART, starts a new one.

The sender library has all of it: `ultra_sender_pixel_fx()`, `ultra_sender_pixel_config()` and the digital-port
planner ([Sender library](Sender-Library)). The ESPHome side: the `ur_digital_m` light
([ESPHome wiki](https://github.com/intermittech/quinled-ultra-esphome/wiki/Diff-Power-UR-Digital-M-Effects)).
