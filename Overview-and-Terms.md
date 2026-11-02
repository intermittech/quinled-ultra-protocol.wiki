Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Overview and terms

## The model

With WS2805 / WS2915 chips, the controller sends every output value, frame after frame. A fade is many frames, and
the precision is what the frame carries (8 or 16 bit at the frame rate).

In Ultra mode the board is a co-processor:

| The controller sends | The board does, every 1 ms |
|---|---|
| a light's definition: which channels, their roles, gamma, min / max power | keeps it |
| a target state with a transition length and a start time | interpolates M, A and B (below) separately, applies gamma, min / max power and the power limits |
| settings (PWM frequency, dithering, current limits, ...) for the board, a channel, a power domain or a pixel output | applies them |
| on a pixel receiver: a pixel effect with its parameters and a start time | renders it, in phase with every other receiver |

Everything on the board is 16-bit or wider, and there is no 8-bit stage. A controller that keeps 8-bit values still
benefits: the transitions and gamma between them run in 16 bit. Analog effects (pulse, breathe, candle, ...) run on
the host as a stream of SETs with transitions ([Effects](Effects)).

The forward link is one way, from the controller to the boards. Every command is sent several times and the current
state is repeated regularly, so a board that missed a frame or just powered up catches up by itself. The QuinLED
Diff-Power Ultra receivers can also answer ([Return channel](Return-Channel)). The QuinLED Dig2Analog-Plus-5ch never
does.

## Terms

| Term | Meaning |
|---|---|
| **Host** | The controller: ESPHome, WLED, MoonLight, ... It drives one or more **ports** (data pins). |
| **Port type** | A Diff-Power port (RS-485, up to 8 receivers) or a Dig2Analog-Plus-5ch data pin (single wire, up to 50 boards). The limits are per port type ([Limits](Limits)). |
| **Profile** | The port's line speed: 800 kHz normally, 600 / 400 / 200 kHz as fallbacks ([Physical layer](Physical-Layer)). One per port, never changed inside a frame. |
| **Board** | A device that implements the protocol. Its **channels** come in **banks** of five (CH1-CH5 are bank 0); the QuinLED analog boards have five. |
| **Descriptor** | A board's own description of its channels, outputs, power domains, links and limits, built into its firmware and read by the host ([IDENTITY and DESCRIPTOR](Return-Channel-Pages#0x04-identity)). There is no central product table. |
| **Chain** | The boards on one port, each board's data output wired to the next board's input. Board 0 is the one nearest the host. |
| **Frame** | One transmission on a port: N **slots** followed by the **header**, then a reset gap. |
| **Slot** | 32 bytes for one board: one command (TYPE), CRC-16 protected. Board k takes slot k. |
| **Header** | 8 bytes at the end of every frame (a **trailer**): magic, version, flags, **TIME**, CRC-8. |
| **TIME** | The host's microsecond clock at the end of the frame, modulo 2^22 × 1000 µs (69.9 min). The boards follow it: the **shared clock**. |
| **TARGET** | Slot byte 1: what inside the board the command is for. A light, channel or output index 0-239, or 0xFF for the board itself. PIXEL_FX packs output and segment. |
| **Light** | A group of up to five channels that behaves as one light (e.g. RGB + CW + WW). Its LIGHT_DEF maps five roles to channels base..base+4. |
| **Role** | What a channel is in its light: brightness, red, green, blue, white, cold white, warm white. |
| **M, A, B** | The state of a light, as 16-bit fractions (0-65535 = 0-1), following ESPHome's light model. M = state × brightness. A = the channel's colour component. B = colour brightness on RGB channels (otherwise 1). |
| **SEQ** | A sequence number per (TARGET, command type). A board applies a command once; copies with the same SEQ are ignored. |
| **Copies** | The host sends every new command several times (3 by default) in consecutive frames. |
| **Refresh** | The host repeats the current state (same SEQ) at rest, so boards that missed something catch up. |
| **Preamble** | 4 N + 2 frames of **DARK** slots (zero bits) at start-up, so every board locks to Ultra before the first command. |
| **NOP** | A valid slot that does nothing (idle frames, line training). |
| **DARK** | A slot of 256 zero bits. Deliberately not valid (its CRC fails). |

## Notation

- Hex bytes are written `5A D2`, and multi-byte fields are **big-endian**.
- Bits go on the wire **MSB first**: byte 0 bit 7 is the first bit of a frame.
- "Slot byte 3" counts from the slot's first byte (TYPE = byte 0). The payload is slot bytes 3-29.
