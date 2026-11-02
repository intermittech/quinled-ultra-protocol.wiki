Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Reserved extensions

Frames and slots outside the normal command flow: the firmware update frames, and the values reserved in wire
VERSION 3 so later parts can be added without changing the frame layout. Boards handle the reserved ones as
described in [Compatibility and versioning](Compatibility-and-Versioning); **a host must not send them yet.**

## Return channel

Defined: [Return channel](Return-Channel) (the QuinLED Diff-Power Ultra receivers; the Diff-Power-UR-Digital-M on
[digital ports](Return-Channel-Digital-Ports)).

## Firmware update frames

Every QuinLED Ultra board can be updated over its data line. The contract (image descriptor, target, sessions,
timing) is the repository's [`include/ultra_update.h`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/include/ultra_update.h)
and [`docs/update.md`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/docs/update.md); the C99
sender implements the host side ([Sender library](Sender-Library)).

- **The frame:** a 40-byte block (type, session, index, pass, flags, 32 data bytes, CRC-16) and an 8-byte trailer with
  header FLAGS = UPD: 384 bits. The trailer has its own version (3), frozen with the bootloader ABI 3. 384 is not an
  Ultra length, and no board reads normal slots from an UPD frame.
- **Blocks:** ANNOUNCE (the image descriptor, in two halves), DATA (the body, 32 bytes per index), END (length and CRC),
  ABORT, PING; for the optional status profile also SELECT and the status poll (UPD with RW).
- **One target, exactly:** an image names a complete target (board, MCU, package, flash layout, boot ABI, assembly
  variant, PCB revisions). Each board takes only an image for exactly its own target, from its bootloader's protected
  info, and refuses an equal or older version. Every other board forwards the session untouched.
- **"Update all receivers on this port":** the host sends a blind group broadcast per chip family (the CH32V407 boards
  first, then the CH32V203 ones), one subtransfer per exact target, each with **three complete DATA passes**, so a board
  that misses a piece gets it in the next pass. No answers are needed. Every app and every bootloader passes the
  session on to the boards behind it.
- **The status profile** (the CH32V407 Diff-Power-UR-Digital-M's bootloader) can instead answer per board: SELECT names
  one UID, and its status answers drive the transfer. It is optional; the blind profile always works.
- **Before and after:** the port's board limit and line profile still apply (a Dig2Analog-Plus-5ch pin never faster than
  its board count allows). A known receiver that doesn't answer blocks "update all". A separate recover action sends
  that one board its image blind. Every decision frame (the last PING of a training run, SELECT / RESELECT, ANNOUNCE,
  the first two blind END copies) starts at least 10 ms plus the port gap after the frame before it
  (`ULTRA_UPDATE_CONTROL_PACE_US`): a board's app handles one frame at a time and drops one that starts sooner. DATA
  frames keep their pace. A blind host sends END three times, each followed by the port gap. After the
  session (from the last END) the line stays quiet LOW for at least **2,100 ms**. Then the host sends a fresh preamble
  and six session-zero PINGs, each with its confirmation-write pause. An analog board's app captures whole UPD
  frames from the fourth in a row and confirms itself then; the Digital-Medium's does so from the first. A confirmed
  app ignores a repeat. The host also checks [FW_UPDATE](Return-Channel-Pages#0x05-fw_update) and IDENTITY. A board without a return path ends "sent, unverified".
- **A third-party host** that only controls lights never sends UPD frames.

## Broadcast / extension slots

```
SLOT 0 | ... | SLOT N-1 | BCAST 0 | ... | BCAST k-1 | HEADER        frame bits = 256 × (N + k) + 64
```

- **They reach every board:** each board forwards everything after its own slot, so slots after the last board's slot
  pass every board.
- **Format:** the normal slot format with byte 0 bit 7 set (types 0x80-0xFF). During the preamble they are DARK, like
  the board slots.
- **Classification doesn't change:** the frame still has an Ultra length and ends with the header.
- **Today's boards never read them**, and a board never applies a type ≥ 0x80 as its own slot. When the host's board
  count is one too low, the last board takes the first broadcast slot as its own and ignores it.
- **Use:** frame-wide data for every board, and the names of the frame's hints and extensions (below). Each feature
  gets its own type, assigned in the header as it comes.

## HINT and EXT

Header FLAGS 0x02 (HINT, optional) and 0x04 (EXT, must understand), for later frame-level features. None is defined
yet. **The FLAGS nibble is full** (RW, HINT, EXT, UPD), so no later feature gets a header bit of its own:

- **An optional feature** sets HINT and names itself in a broadcast slot (its own type; the payload carries it).
  Several share HINT in one frame, with one broadcast slot each. A board uses those it knows and ignores the rest.
  HINT with no hint named means nothing.
- **A must-understand feature** sets EXT and names itself the same way. A board without one of the frame's
  extensions ignores every slot of it, so on a line of mixed firmware the boards without it lose that frame's commands:
  a new slot type or CONFIG id comes first ([Compatibility and versioning](Compatibility-and-Versioning#rules-for-additions)).
