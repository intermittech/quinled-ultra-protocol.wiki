# Header and slot format

All multi-byte fields are big-endian. Constants and builders: `include/ultra_protocol.h`.

## Header (8 bytes, the frame's trailer)

| Byte | Field | |
|---|---|---|
| 0-1 | MAGIC | `5A D2` |
| 2 | VERSION << 4 \| FLAGS | the wire VERSION (3) in the high nibble; FLAGS in the low nibble, 0 in normal frames |
| 3-6 | TIME | host clock in µs modulo 4,194,304,000 (2^22 × 1000), at the end of the frame (the falling edge of the header's last bit); higher values: an invalid header |
| 7 | CRC-8 | CRC-8/SMBus over bytes 0-6 |

**Header FLAGS:**

| Bit | Name | Status |
|---|---|---|
| 0x01 | RW | A response window follows ([Return channel](Return-Channel); QuinLED Diff-Power receivers only). Never with EXT; with UPD only for an update's status poll. |
| 0x02 | HINT | Reserved, optional: a frame-level hint. A board that doesn't know it processes the frame as usual. |
| 0x04 | EXT | Reserved, must understand: the frame uses an extension. A board without it ignores every slot of the frame. |
| 0x08 | UPD | A firmware update frame (its own 48-byte format, [Reserved extensions](Reserved-Extensions#firmware-update-frames)). |

See [Return channel](Return-Channel), [Reserved extensions](Reserved-Extensions) and
[Compatibility and versioning](Compatibility-and-Versioning).

**A board accepts a header** when MAGIC, VERSION (3) and CRC-8 all match. A header with another version is rejected:
no slot, no clock sync, no lock.

## Slot (32 bytes)

| Byte | Field | |
|---|---|---|
| 0 | TYPE \| FLAGS | bits 0-4 the command ([Slot types](Slot-Types)), bits 5-6 its flags (SET only: 0x20 smoothstep, 0x40 via off; 0 for every other type), bit 7 a broadcast slot |
| 1 | TARGET | a light, channel or output index 0-239, or 0xFF = the board itself (0xF0-0xFE reserved). PIXEL_FX packs output << 4 \| segment |
| 2 | SEQ | sequence number per (TARGET, type) |
| 3-29 | PAYLOAD | 27 bytes, depends on TYPE; unused bytes 0 |
| 30-31 | CRC-16 | CRC-16/CCITT-FALSE over bytes 0-29 |

A TARGET outside what the board's [descriptor](Return-Channel-Pages#0x04-identity) declares is ignored, like an
unknown type.

**Two special slots:**

- **NOP:** TYPE 0, TARGET 0, SEQ 0, plus its CRC. A valid slot that does nothing; it fills the slots of idle frames.
  Its payload bytes are ignored, so a host may fill them with known training patterns (55 / AA / 00 / FF) while it
  measures the line.
- **DARK:** 256 zero bits. Its CRC is wrong on purpose (the CRC-16 of zeros isn't zero), so every board ignores it.
  The start-up preamble uses it ([Host behaviour](Host-Behaviour)).

## CRCs

| | Header | Slot |
|---|---|---|
| Algorithm | CRC-8/SMBus | CRC-16/CCITT-FALSE |
| Polynomial | 0x07 | 0x1021 |
| Initial value | 0x00 | 0xFFFF |
| Reflect in / out | no / no | no / no |
| Final XOR | 0x00 | 0x0000 |
| Check value (`123456789`) | 0xF4 | 0x29B1 |
| Over | bytes 0-6 | bytes 0-29, stored big-endian in 30-31 |

`ultra_crc8()` and `ultra_crc16()` in the header implement both with 16-entry tables.

## SEQ numbers

- **One SEQ per (board, TARGET, type).** The two [SCENE](Slot-Types#0x08-scene) selectors (power-on, signal loss)
  count as separate items.
- **A board applies a command once.** It keeps the last SEQ per (TARGET, type) and ignores a slot with the same SEQ.
  That is what makes copies and the refresh safe.
- **A new command takes the next SEQ** (+1, wrapping at 255).
- **NOP** carries SEQ 0 and is never "applied". **PIXEL_DATA** uses its SEQ as a transfer id instead.
- **After a host restart:** a board resets its SEQ tracking when the header TIME jumps (a host reboot), so the host's
  first commands are never mistaken for repeats. The reference hosts also start their SEQ counters at random values.
- **A command type whose SEQ hasn't changed** for a board that has just powered up is applied anyway: a fresh board
  has no last SEQ.
