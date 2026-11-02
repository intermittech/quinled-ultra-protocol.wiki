Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Compatibility and versioning

## Two rules

1. **A board ignores what it doesn't know.** A later feature never disturbs a board that doesn't have it.
2. **A host sends only defined values,** checked against the board's [descriptor](Return-Channel-Pages#0x04-identity).
   The builders in `ultra_protocol.h` can't produce anything else: reserved bits and spare bytes are 0, and undefined
   ids are left out.

## What a board does with unknown values

| A board gets | It does |
|---|---|
| Slot TYPE 0x03, 0x04, 0x0A or 0x0D-0x1F | ignores the slot (no output, stored level or SEQ changes) |
| Slot TYPE 0x0B PIXEL_FX or 0x0C PIXEL_DATA without a pixel output | ignores the slot |
| Slot TYPE 0x80-0xFF | never applies it as its own slot (a [broadcast slot](Reserved-Extensions)) |
| Slot TYPE 0x07 POLL | never applies it as a command. Only a board with a return channel (a QuinLED Diff-Power Ultra receiver) takes part, and only for a valid POLL (`ultra_poll_valid`: TARGET 0xFF, R 1-16, an index < R or 0xFF, rate 0-2) in an RW frame without EXT; otherwise it neither answers nor relays |
| A TARGET outside its descriptor's lights / channels / outputs, or 0xF0-0xFE | ignores the slot, whatever its type |
| A [CONFIG id](Config-Ids) or scope it doesn't know | skips that pair; the slot's other pairs apply |
| A CONFIG current above its rating | clamps it to the rating (0 restores the rating); never unlimited |
| A pixel effect or palette id it doesn't have | shows Solid |
| Role 8-15 | the channel isn't part of the light (as role 0) |
| Unknown flag bits: TYPE bits 5-6 on a type other than SET, LIGHT_DEF / LIGHT_OPT flags, PIXEL_FX bit 7, the reserved nibble after role 5 | ignores them: the result is identical to the same slot without them |
| Spare payload bytes: LIGHT_OPT 28-29, SCENE 27-29, IDENTIFY after its argument, NOP's payload (slot byte numbers) | ignores them |
| IDENTIFY value 8-255 (or 6 to the board), calibration argument 1-4 / 101-255 | ignores the slot |
| SCENE selector 2-255 | ignores the slot; the stored levels stay |
| Header FLAGS 0x02 HINT | processes the frame as usual (a board that knows a hint the frame's broadcast slots name may use it) |
| Header FLAGS 0x04 EXT | keeps its lock and the clock sync, ignores every slot of the frame |
| Header FLAGS 0x01 RW | a board without a return channel: the same as EXT. A Diff-Power Ultra receiver answers its POLL ([Return channel](Return-Channel)) |
| Header FLAGS 0x08 UPD | not a normal frame: it goes to the board's update side ([Reserved extensions](Reserved-Extensions#firmware-update-frames)); no normal clock sync, no slot |
| Another VERSION | rejects the frame: no lock, no clock sync, no slot |

A host reading answers does the same. It ignores RFLAGS bits it doesn't know (0x02 STALE is reserved and never sent).
It skips descriptor records (TLVs) it doesn't know and keeps unknown feature bits. A page answered 0xFF UNSUPPORTED
stays unsupported until the firmware or the board changes ([Return channel](Return-Channel)).

## Rules for additions

- **0 means "as without it".** A field added in spare bytes or reserved bits must mean the behaviour without the
  field at 0, because hosts send them as 0.
- **Slot types over EXT.** A new feature goes in a new slot type or [CONFIG id](Config-Ids) first. A board that
  doesn't know it ignores just that slot or pair, and every other command in the frame still applies. EXT costs more:
  a board without the extension ignores every slot of the frame, so on a line of mixed firmware those boards lose
  that frame's commands. Use EXT (or RW / UPD) only for a frame-level feature that boards which don't know it can't
  process safely.
- **The header's FLAGS nibble is full** (RW, HINT, EXT, UPD): a frame-level feature never gets a header bit of its
  own.
  - **HINT (0x02), optional:** the feature names itself in a broadcast slot (its own type, 0x80-0xFF, after the last
    board's slot; the payload carries it). Several share HINT in one frame, with one broadcast slot each. A board uses
    those it knows and ignores the rest. HINT with no hint named means nothing.
  - **EXT (0x04), must understand:** named the same way; a board without one of the frame's extensions ignores every
    slot of it (the cost above).
  - The broadcast slot types are assigned in the header as they come.
- **Feature bits:** there are 192 in [IDENTITY part 1](Return-Channel-Pages#0x04-identity), every one official,
  assigned in order. What a board has (channels, outputs, power domains, links, sensors, limits) is in its descriptor, never in a
  feature bit, a board id or a product name.
- **Board ids are one byte everywhere** (the firmware update's target, IDENTITY, STATUS byte 3): 1-3 for the current
  boards, 4-253 unallocated, 254 for test fixtures, 0 and 255 never. They are allocated in the repository's
  [`board-ids.md`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/board-ids.md) and say which
  product it is, nothing more.
- **`ULTRA_VERSION` changes only for an incompatible change of the frames.** Boards reject every frame of another
  version, so a new version means updating every board on the port.
- **A host can ask only the QuinLED Diff-Power Ultra receivers what they support** (IDENTITY and DESCRIPTOR over the
  [return channel](Return-Channel); the Diff-Power-UR-Digital-M on a [digital port](Return-Channel-Digital-Ports)). The
  QuinLED Dig2Analog-Plus-5ch never answers: its descriptor comes from its firmware release or the production jig's
  export. Otherwise a host relies on the fallbacks above.

## Reserved ranges

| Field | Defined | Reserved |
|---|---|---|
| Slot TYPE (bits 0-4) | 0x00-0x02, 0x05-0x09, 0x0B, 0x0C | 0x03, 0x04, 0x0A (retired, never reused); 0x0D-0x1F later commands |
| Slot byte 0 bit 7 | broadcast / extension slots (0x80-0xFF) | none assigned yet |
| TARGET | 0-239 (light, channel or output), 0xFF the board | 0xF0-0xFE |
| Role | 0-7 | 8-15 (e.g. amber, UV, lime) |
| Pixel effect | 1-127 official ([catalogue](Pixel-Effects#the-catalogue)), 0 STOP | 128-255 custom |
| CONFIG id | 1-10, 21-25, 33-46 board; 11-12 channel; 64-77 pixel output | 0, 26-31, 32, 47-63 board; 13-20 channel; 78-127 output; 48 (MCU temperature offset, not settable); 128-255 |
| [CONFIG 8](Config-Ids) value (signal loss) | 0-3 | 4-65535 |
| IDENTIFY value | 0-5, 6 (pixel output only), 7 ([planned power-off notice](Host-Behaviour#a-planned-power-off-standby)); calibration argument 0, 5-100 | 8-255; calibration argument 1-4, 101-255 |
| SCENE selector | 0 power-on, 1 signal loss | 2-255 |
| Header FLAGS | 0x01 RW (the return channel), 0x08 UPD (firmware updates) | 0x02 HINT, 0x04 EXT (no hint or extension defined yet; how they share the nibble: above) |
| Return-channel page | 0x00-0x13 (0x01 OUTPUTS, 0x02 ACKS, 0x03 ERRORS, 0x12 LIMITS optional); in answers 0xFE BUSY, 0xFF UNSUPPORTED | 0x86 (update status answers); 0x14-0xFD |
| IDENTITY part (POLL argument 0) | 0 the board, 1 the features, 2 the target and flash geometry | 3-255 |
| CALIBRATION byte 1, bits 4-7 | 0-3, how the last calibration test ended | 4-15 |
| Answer RFLAGS | 0x01 EVENT, 0x04 CONTENTION | 0x02 STALE (never sent), 0x08 |
| Return rate (POLL) | 0-2 | 3-255 |
| Line profile | 0-3 (800 / 600 / 400 / 200 kHz) | 4-254 |
| Board id (IDENTITY part 0, 17; STATUS 3) | 1 Dig2Analog-Plus-5ch, 2 Diff-Power-UR-Analog-M, 3 Diff-Power-UR-Digital-M | 4-253 later boards; 254 test fixtures; 0 and 255 never |
| PCB revision (IDENTITY part 0, 18) | major << 4 \| revision (e.g. 0x04 = v0r4) | 0x10 (v1r0) |
| [Feature bit](Return-Channel-Pages#feature-bits) (IDENTITY part 1, 192 bits) | 0-15, 17-23 | 16 (retired); 24-191, all official |

**Allocation:** new official values are assigned in this repository (an issue or pull request), so two
implementations never use the same number for different things. "Custom" values are for one product's own use; they
mean nothing to others.

## Releases and the header copies

- **This repository holds the master** `include/ultra_protocol.h`; its first lines name its release.
- **Tags:** `v0.MINOR.PATCH`. The MINOR number is the wire VERSION (`ULTRA_VERSION`, header byte 2): 0.3.y = wire
  VERSION 3. The firmware update frames carry their own trailer version (3), frozen with the bootloader ABI.
- **Before 1.0 a release may change anything**, the answers' layouts too: the boards, the hosts and the header are
  updated together. From 1.0 on, the rules above keep every release compatible both ways.
- **Every copy must be byte-identical** to `include/ultra_protocol.h` (and `ultra_update.h`, `ultra_transport.h`) of
  one release. That covers the board firmware, the ESPHome component, the sender library and any other host. Check
  with a SHA-256 or a diff; the sender's `PROTOCOL-PIN.json` does it for its copies.
  - Don't edit a copy. Changes go here first, into a new release, and then into the copies.
- **What each release changed:** [Changelog](Changelog).
