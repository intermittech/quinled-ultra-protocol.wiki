Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Slot types

Byte numbers below count from the slot's first byte (TYPE = byte 0, TARGET = byte 1, SEQ = byte 2, payload = bytes
3-29, CRC-16 = bytes 30-31; [Header and slot format](Header-and-Slots)). Unused payload bytes are 0. All values are
big-endian. "u16 fraction" means 0-65535 = 0-1.

| TYPE | Name | TARGET | Purpose |
|---|---|---|---|
| 0x00 | [NOP](#0x00-nop) | 0 | Nothing (idle frames, line training) |
| 0x01 | [LIGHT_DEF](#0x01-light_def) | light | Define a light: channels, roles, gamma, min / max power |
| 0x02 | [SET](#0x02-set) | light | Target state + transition |
| 0x03, 0x04 | – | – | *Reserved* (retired, never reused); boards ignore them |
| 0x05 | [CONFIG](#0x05-config) | board, channel or pixel output | Up to 9 settings |
| 0x06 | [IDENTIFY](#0x06-identify) | board (pixel output for its calibration) | Blink, current calibration, hold dark, version, power-off notice |
| 0x07 | [POLL](#0x07-poll) | board | In an RW frame only: answer in the response window ([Return channel](Return-Channel#the-rw-frame)) |
| 0x08 | [SCENE](#0x08-scene) | light | The stored power-on and signal-loss levels |
| 0x09 | [LIGHT_OPT](#0x09-light_opt) | light | Light options: dim to warm |
| 0x0A | – | – | *Reserved* (retired, never reused); boards ignore it |
| 0x0B | [PIXEL_FX](Pixel-Effects#0x0b-pixel_fx) | output << 4 \| segment | A local pixel effect (boards without pixel outputs ignore it) |
| 0x0C | [PIXEL_DATA](#0x0c-pixel_data) | pixel output | A streamed pixel frame in pieces |
| 0x0D-0x1F | – | – | *Reserved* for later commands; boards ignore them |
| 0x80-0xFF | – | – | *Reserved* for [broadcast / extension slots](Reserved-Extensions); never applied as a board's own slot |

Builders: `ultra_slot_light_def()`, `ultra_slot_set()`, `ultra_slot_config()`, `ultra_slot_identify()` /
`ultra_slot_calibrate()` / `ultra_slot_hold_dark()` / `ultra_slot_power_off()` / `ultra_slot_pixel_calibration()`,
`ultra_slot_poll()`, `ultra_slot_scene()`, `ultra_slot_light_opt()` / `ultra_slot_light_opt_points()`,
`ultra_slot_pixel_fx()`, `ultra_slot_pixel_data()` (`ultra_transport.h`), `ultra_slot_nop()` /
`ultra_slot_training_nop()`, `ultra_slot_dark()`.

## Lights and roles

A light has five roles, mapped to the board's channels base..base+4 (LIGHT_DEF byte 29). The board's
[descriptor](Return-Channel-Pages#0x04-identity) says how many channels and lights it has; the QuinLED analog boards
have five channels and up to five lights. Examples:

- one RGBCCT light: base 0, CH1-CH5 = red, green, blue, warm white, cold white;
- five single-colour lights: light n = base n, role brightness on its first channel, NONE on the others.

A channel should belong to one light. If two lights address one channel, the highest defined light owns it.

| Role | Name |
|---|---|
| 0 | none: not part of this light |
| 1 | brightness (single colour) |
| 2 | red |
| 3 | green |
| 4 | blue |
| 5 | white |
| 6 | cold white |
| 7 | warm white |
| 8-15 | *reserved* (e.g. amber, UV, lime); a board treats them as 0 |

> **QuinLED boards:** CH4 / W1 is warm white and CH5 / W2 is cold white, the WLED convention.

## 0x01 LIGHT_DEF

| Bytes | Field |
|---|---|
| 3 | role 1 << 4 \| role 2 |
| 4 | role 3 << 4 \| role 4 |
| 5 | role 5 << 4 \| 0 (reserved nibble) |
| 6-7 | gamma × 1000 (e.g. 2800 = 2.8; 1000 = linear; 0 = linear too) |
| 8 | flags: 0x01 `zero_means_zero`, 0x02 `constant_brightness`; other bits reserved |
| 9-18 | min power of the five channels, u16 fraction each |
| 19-28 | max power of the five channels, u16 fraction each |
| 29 | base channel: role 1 goes to this channel, role 5 to base + 4. Only roles other than NONE must fit the board's channels |

- **Min / max power** follow ESPHome's output `min_power` / `max_power`: out = min + out × (max − min).
- **`zero_means_zero`:** an output of 0 stays 0 below min power.
- **`constant_brightness`:** for CW / WW lights, ESPHome's formula (see SET).
- **Send it** at start-up and in the refresh.

## 0x02 SET

| Bytes | Field |
|---|---|
| 0 (bits 5-6) | flags: 0x20 smoothstep curve (6x⁵ − 15x⁴ + 10x³; else linear), 0x40 via off (fade to 0, switch, fade up: a colour-mode change) |
| 3-4 | M = state × brightness, u16 fraction |
| 5-14 | A for the five channels, u16 fraction each |
| 15-24 | B for the five channels, u16 fraction each |
| 25-27 | transition duration, ms (u24; 0 = jump) |
| 28-29 | start, ms relative to this frame's TIME (int16, signed: a late copy catches up) |

**The values, per channel role** (ESPHome's `LightColorValues`):

- **A** = the channel's colour component: red / green / blue, white, cold white, warm white. 65535 for a brightness
  channel. 0 for channels outside the light.
- **B** = colour brightness on RGB channels; 65535 on every other channel.

**What the board computes, every 1 ms, per channel:**

```
interpolate M, A, B separately from their current values to the new ones over the duration (curve per flags)
out = gamma(M × A × B)                                  exact power law on the full product
CW / WW of a constant_brightness light:
out = g(M) × max(g(cw), g(ww)) × g(this) / (g(cw) + g(ww))     g = gamma
out = min + out × (max − min)                           0 stays 0 with zero_means_zero
then the power limits (channel CONFIG 11 / 12, board CONFIG 21, the power domains)
```

M, A and B are interpolated separately, as ESPHome does:

- **off → on:** the colours jump and only M rises;
- **on → off:** only M falls;
- **via off:** both of the above in sequence.

A host runs analog effects by sending SETs whose transition bridges the gap to the next one ([Effects](Effects)).

## 0x05 CONFIG

Payload: up to 9 pairs of (id u8, value u16), in slot bytes 3-29. An unused pair is (0, 0); with the same id twice,
the last pair wins. The TARGET is the scope: **0xFF** the board (ids 1-10, 21-24, 33-46), a **channel** (ids 11-12),
a **pixel output** (ids 64-77). The ids are listed on [CONFIG settings](Config-Ids). A board applies the pairs it
knows and skips unknown ids and scopes; it keeps and reports the value it applied (after clamping to its ratings), so
the host compares against that.

## 0x06 IDENTIFY

TARGET 0xFF (the board), except the pixel-output calibration (below).

| Byte 3 | Name | Byte 4 |
|---|---|---|
| 0 | stop | 0 |
| 1 | identify: blink the identify pattern on the feedback channel (30 s) | 0 |
| 2 | current calibration: boards with an input current sense measure each channel alone, visibly, and store it; others ignore it | 0 = the standard test at 25 / 50 / 75 / 100 %; 5-100 = at that duty only; 1-4 and 101-255 reserved (slot ignored). How long a channel takes: the descriptor's `cal_ms` |
| 3 | hold dark: every output fades to dark (0.3 s) and stays dark; the light engine keeps running underneath | hold time in s (0 = 60 s) |
| 4 | release: fade back from dark | 0 |
| 5 | version: blink the firmware version once on the feedback channel. 3 fast, then major, minor and patch as value codes (n + 1 blinks: long = 5, short = 1), then alpha / beta / rc as 1 / 2 / 3 short | 0 |
| 6 | clear the pixel calibration (pixel-output TARGET only) | 0 |
| 7 | power-off: a planned power-off notice, 3 copies at 0 / 50 / 100 ms, the line's power cut at 200 ms ([Host behaviour](Host-Behaviour#a-planned-power-off-standby)). A Diff-Power-UR-Analog-M (`ULTRA_FEAT_STANDBY`) fades to dark and takes the cut as planned (no dip, no flash write for it alone); other boards ignore it | 0 |
| 8-255 | *reserved*: the slot is ignored | |

**Calibrating a whole port:**

1. Send hold dark to every board.
2. Calibrate one board after the other in chain order, so only one test channel is ever on.
3. Send release.

The hold time should cover the whole run plus slack, so the boards release themselves if the host stops.

**A pixel output** (TARGET = the output, `ultra_slot_pixel_calibration()`): 2 starts its current calibration
(all other payload bytes 0), 4 cancels it and restores the output, 6 clears the stored model. A new SEQ starts a job
once. Progress and result: the [CALIBRATION page](Return-Channel-Power-Pages#0x06-calibration) for that output.

## 0x08 SCENE

Two levels a light keeps in flash: what it shows at power-up until the host takes over, and what it fades to on
signal loss ([CONFIG 8](Config-Ids) = 3).

| Bytes | Field |
|---|---|
| 3 | selector: 0 power-on, 1 signal loss; 2-255 reserved (slot ignored) |
| 4 | fade into that level, × 100 ms |
| 5-6 | M |
| 7-16 | A for the five channels |
| 17-26 | B for the five channels |
| 27-29 | reserved (0) |

- **Computing the outputs:** the board uses the light's LIGHT_DEF and the power limits, the same path as for SET.
  All-zero values mean dark, and a level never set is dark.
- **Power-on** fades up from dark; **signal loss** fades from the current outputs. The first SET after power-up
  takes over with its own transition.
- **Stored** only when the levels or the fade change, and only while the outputs are dark: a save never blinks them.
  No effects are stored.
- **Each selector has its own SEQ** and refresh item. Don't use SCENE for animation targets.

## 0x09 LIGHT_OPT

| Bytes | Field |
|---|---|
| 3 | flags: 0x01 dim to warm, 0x02 set points; other bits reserved |
| 4-5 | cold white LED, mireds × 10 |
| 6-7 | warm white LED, mireds × 10 |
| 8-9 | warm end, mireds × 10: the colour temperature at M = 0 (with set points: the warmest point) |
| 10-11 | red assist, u16 fraction (0-100 %) |
| 12-27 | set points: 4 × (M u16, mireds × 10 u16); unused = (0, 0) |
| 28-29 | spare (0) |

**Dim to warm** needs a light with cold and warm white channels. Every 1 ms, the board moves the colour temperature
with M:

```
own    = the light's colour temperature from its A values (CW / WW mix), in mireds
target = own + (warm end − own) × (1 − M)        linear in mireds; never colder than own
         with set points: linear between the points; above the highest point up to own at M = 1 (unless a point
         is at M = 65535); below the lowest point that point's temperature
WW share f = (target − CW) / (WW − CW), at most 1
constant_brightness: CW + WW stay at g(M) × max(g(cw), g(ww)); otherwise the brighter of the two does
target warmer than the WW LED: WW only, plus red assist on the light's red channel
         red = WW × assist × (target − WW) / (warm end − WW),  green = red / 4,  only while the RGB part is off
```

- At M = 1 the outputs are the same as without dim to warm.
- The power limits apply afterwards, including the red assist.

## 0x0C PIXEL_DATA

A host-streamed pixel frame for one output, in pieces, where the descriptor allows it (PIXEL flag PACKET_STREAM).
Payload: operation (byte 3: 0 BEGIN, 1 CHUNK, 2 COMMIT, 3 ABORT), offset u16 (4-5), data (6-29, 24 bytes). The SEQ is
the transfer id. BEGIN carries the frame length and its CRC-16; each CHUNK the next 24 bytes; COMMIT checks the whole
frame and shows it at a latch. A transfer idle for 2 s is dropped. The rules:
[`docs/transport.md`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/docs/transport.md#pixels-across-an-ultra-chain).

## 0x00 NOP

TYPE 0, TARGET 0, flags 0, SEQ 0, CRC-16. It does nothing; its payload bytes are ignored (training data). The host
fills the slots of boards without work with it.

## 0x07 POLL

For the return channel (QuinLED Diff-Power Ultra receivers): TARGET 0xFF; index, R, page, rate and page arguments.
Valid only in a frame with header FLAGS RW (and not EXT); every rule is in [Return channel](Return-Channel). A board
without a return channel (every QuinLED Dig2Analog-Plus-5ch) drops it, and a receiver drops one in any other frame.
