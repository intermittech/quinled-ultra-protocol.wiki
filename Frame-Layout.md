# Frame layout and chaining

## The frame

```
SLOT 0 (32 bytes) | SLOT 1 (32) | ... | SLOT N-1 (32) | HEADER (8, a trailer) | reset >= 500 us
```

- **One slot per board.** Slot 0 is for board 0, the board nearest the host.
- **The header comes last.** It carries TIME, the host clock at the end of the frame.
- **Frame bits = 256 × N + 64.** A frame of N boards is 32 N + 8 bytes.

## How a board takes its slot

Each board takes **the first 256 bits of what reaches it** and forwards everything after them:

1. While the board's own 256 bits arrive, its forwarding gate holds its output LOW.
2. From bit 257 on, the gate is open, and the rest of the frame passes through to the next board: the slots of the
   boards after it, then the header.

So each board sees a shorter frame, always with its own slot first and the header last:

| Board | Sees | Takes |
|---|---|---|
| 0 | SLOT 0, SLOT 1, ..., SLOT N-1, HEADER | SLOT 0 |
| 1 | SLOT 1, ..., SLOT N-1, HEADER | SLOT 1 |
| N-1 | SLOT N-1, HEADER | SLOT N-1 |

The board in position k always gets slot k: **the position in the chain is the address**. A board doesn't need to
know its position, and there is no address setting.

- **Gaps:** the LOW that a board's gate produces during its own slot only lengthens the reset gap in front of what
  the next board sees. Every board sees one contiguous frame.
- **Timing:** every board sees the frame end, the header's last bit, at the same moment, give or take the gate
  delays. That is why TIME refers to the frame end.

## Reading a frame on the board

- The board decodes its slot from the start of the frame, in its first 256 bits.
- At the frame end (the reset LOW after the last bit) it decodes the **last 64 bits**: the header.
- The frame counts as Ultra only if:
  - the header passes magic, version and CRC-8;
  - and the length the board saw is an Ultra length (256 × n + 64).
- The slot is applied only if its CRC-16 passes and the header is valid. The header also carries TIME, which the
  slot's start time refers to.
- Ultra lengths can coincide with WS2805 / WS2915 frame lengths, so the board recognises Ultra by its header, never
  by the length alone. A frame that ends with a valid Ultra header is never taken as WS.

## Wrong board count

The host must know how many boards are on the pin.

- **Too few slots:** the first board without a slot sees only the header and gets no command. Its gate swallows those
  64 bits, so the boards after it see nothing at all. They all keep their state and running effects, until their
  signal-loss setting applies ([CONFIG 8 / 9](Config-Ids)).
- **Too many slots:** the extra slots pass out of the last board's output. If nothing is connected there, nothing
  happens. Slots of types 0x80-0xFF are reserved for exactly this position ([broadcast slots](Reserved-Extensions)),
  and a board never applies one as its own slot.

## Don't mix with WS28xx pixels on one pin

Ultra boards forward everything after their own slot, so WS2812 / WS2805 pixels or chips behind them would show
slots and the header as colours. Keep Ultra boards on their own data pin; a strip belongs behind a
Diff-Power-UR-Digital-M, which makes its own pixel data for it ([Local pixel effects](Pixel-Effects)). On a slower
profile the line is no pixel signal at all.

## Why the header is last

With the header first, each board would forward the header and then block its own slot, so the next board would see a
LOW gap of one slot after the header (320 µs at 800 kHz), longer than a reset: it would take the header as a whole frame, and its slot would
come without a header. With the header at the end, a board's blocked slot is always at the start of what the next
board sees.
