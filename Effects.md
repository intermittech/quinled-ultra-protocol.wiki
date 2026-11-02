Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M).

# Effects

## Analog lights: the host runs the effect

The analog boards (the QuinLED Dig2Analog-Plus-5ch and the Diff-Power-UR-Analog-M) have no effects of their own.
The host runs an effect (pulse, breathe, colour loop, flicker, random, candle, strobe, sunrise, sunset, ...) and sends
its targets as ordinary [SET](Slot-Types#0x02-set) slots, a few times per second per light. Each SET's transition
bridges the gap to the next target, so the board's 16-bit fades turn the steps into one smooth curve:

- **Smooth effects** (breathe, colour loop, pulse, sunrise, sunset, ramps) stay smooth at this rate: the board glides
  from target to target.
- **Fast effects** (strobe, flicker, random, candle) follow the line's rate: a short or zero transition per step.
- **One copy per step:** a streamed SET gets a new SEQ every time and is sent once, not three times. The next step
  replaces it anyway. The start offset is 0 (start at the frame's TIME).
- **Budget:** each board takes one slot per frame, so streamed SETs share the line with everything else. The ESPHome
  host sends at most 20 SETs a second per light and leaves at least 70 % of the line's slots for other commands
  ([Limits](Limits)).

The C99 sender's `ultra_sender_stream()` sends such replaceable targets with a glide; `ultra_sender_set()` sends
ordinary, repeated commands ([Sender library](Sender-Library)). The reference host's effect list is on the
[ESPHome wiki](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Effects).

**Reserved:** the slot types 0x03, 0x04 and 0x0A and their effect id space 0-255 are retired and never reused. A
board ignores them as unknown commands: no output, stored level or SEQ changes.

## Pixel receivers: the board runs the effect

The Diff-Power-UR-Digital-M renders pixel effects itself, from one [PIXEL_FX](Pixel-Effects#0x0b-pixel_fx) command,
on the shared clock, so receivers on one line show the same picture. Its effects and palettes are listed in the
[catalogue](Pixel-Effects#the-catalogue).
