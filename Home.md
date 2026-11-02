Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# QuinLED Ultra protocol

The QuinLED Ultra protocol connects a controller to LED boards: the QuinLED Dig2Analog-Plus-5ch, the QuinLED
Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M) and the QuinLED Diff-Power Ultra Receiver
Digital-Medium (Diff-Power-UR-Digital-M). The controller can be ESPHome, WLED, MoonLight or your own firmware.

- **The controller sends what should happen:** a target colour with a transition length, a pixel effect, a setting.
- **The board computes how it happens,** every millisecond, in 16 bit: transitions, gamma and power limits, and on the
  Diff-Power-UR-Digital-M its [local pixel effects](Pixel-Effects).
- **Every board runs on a shared clock,** so fades and effects stay in step along the whole line.

It uses one data wire per port, with WS28xx-style pulses at a per-port line speed (800 kHz normally). The boards are
daisy-chained, and their position in the chain is their address.

This wiki describes **protocol 0.3** (wire VERSION 3; releases v0.3.y). The reference header
[`include/ultra_protocol.h`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/include/ultra_protocol.h)
implements every builder and CRC described here. The repository's `docs/` hold the normative details (timing,
descriptors, updates).

## Start here

- [Overview and terms](Overview-and-Terms): the model, and the words used in this wiki.
- [Host implementer's guide](Host-Implementers-Guide): what a controller must do at minimum, and what is optional.
- [Test vectors](Test-Vectors): check your frames byte for byte.

## Specification

| Page | Covers |
|---|---|
| [Physical layer](Physical-Layer) | The four line profiles (800 / 600 / 400 / 200 kHz), bit timing, reset |
| [Frame layout and chaining](Frame-Layout) | Slots + header trailer, how boards take their slot and forward the rest |
| [Header and slot format](Header-and-Slots) | Fields, TARGET, CRCs, SEQ numbers |
| [Slot types](Slot-Types) | LIGHT_DEF, SET, CONFIG, IDENTIFY, POLL, SCENE, LIGHT_OPT, PIXEL_FX, PIXEL_DATA, NOP: every payload byte |
| [Effects](Effects) | Analog effects run on the host, as SETs with transitions |
| [Local pixel effects](Pixel-Effects) | PIXEL_FX, CONFIG 64-77 and pages 0x10 / 0x11: the Diff-Power-UR-Digital-M makes the strip's data itself |
| [CONFIG settings](Config-Ids) | Board, channel, domain and pixel-output settings: PWM, dithering, power limits, ... |
| [Timing and clock](Timing-and-Clock) | TIME, the shared clock, start times |
| [Host behaviour](Host-Behaviour) | Repeats, refresh, the start-up preamble, standby, switching boards from WS2805 / WS2915 |
| [Compatibility and versioning](Compatibility-and-Versioning) | What boards do with unknown values, reserved ranges, version policy |
| [Return channel](Return-Channel) | Diff-Power receivers answering: the RW frame, POLL, taking part, the answer, the page index |
| [Return channel: timing](Return-Channel-Timing) | The response window, the rates and the slot pitch, the burst |
| [Return channel: status and identity pages](Return-Channel-Pages) | STATUS, OUTPUTS, ACKS, ERRORS, IDENTITY and the feature bits |
| [Return channel: power and energy pages](Return-Channel-Power-Pages) | CALIBRATION, CAL_TEST, POWER, SUPPLY, HEALTH, ENERGY |
| [Return channel: lifetime and diagnostics pages](Return-Channel-Lifetime-Pages) | LIFETIME, DIAG |
| [LIFE_SYNC](Lifetime-Sync) | The hub's lifetime counters: the board's merge and the hub's ledger |
| [Return channel: digital ports](Return-Channel-Digital-Ports) | The Diff-Power-UR-Digital-M on a pixel port: frames behind a marker, the window, the hub's back-off |
| [Return channel: a host's checklist](Return-Channel-Host) | Which page carries what for Home Assistant; receiving answers |
| [Reserved extensions](Reserved-Extensions) | Firmware update frames, broadcast slots, HINT and EXT |
| [Limits](Limits) | Boards per port type, frame times, field ranges |
| [FAQ](FAQ) | Why a new protocol, colour depth, mixing pixels on a pin, corrupted frames, board count, feedback from the boards, clock accuracy, which firmware a board runs, licence and trademark, which boards speak it |

## License

The specification text is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and the code in
the repository under MIT. Copyright (C) 2026 QuinLED. See
[TRADEMARK.md](https://github.com/intermittech/quinled-ultra-protocol/blob/main/TRADEMARK.md) for the use of the
QuinLED name.
