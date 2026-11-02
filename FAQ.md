Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# FAQ

More questions, with ESPHome examples (speed compared to WS2805 / WS2915, the signal, effects):
[quinled-ultra-esphome wiki: FAQ](https://github.com/intermittech/quinled-ultra-esphome/wiki/FAQ).

**Why a new protocol, when the boards also speak WS2805 / WS2915?**
With WS2805 / WS2915 the host sends every value of every fade, frame by frame, in 8 or 16 bit. In Ultra mode the
host sends the target once, and the board fades in 16 bit every millisecond, with exact gamma and power limits,
in step with every other board. The host does less work, and the light is smoother.

**Does my controller need 16-bit colour?**
No. An 8-bit host scales its values (× 257) and lets the board do gamma and transitions. The steps between the
values are then 16-bit anyway.

**Can I put WS2812 / WS2805 pixels on the same pin as Ultra boards?**
No. Ultra boards forward everything after their own slot, so pixels behind them would show slots and the header as
colours. Use a separate pin, or a QuinLED Diff-Power-UR-Digital-M, which makes its own data for its strip.

**What if a frame gets corrupted?**
The CRCs drop it. Every command is sent 3 times, and the state is repeated at rest. Nothing is applied twice, thanks
to the SEQ numbers.

**What if I configure the wrong number of boards?**
With too few slots, the boards at the end get no commands. With too many, the extra slots leave the last board's
output. See [Frame layout](Frame-Layout#wrong-board-count).

**Is there feedback from the boards?**
Only from the QuinLED Diff-Power Ultra receivers (Diff-Power-UR-Analog-M and Diff-Power-UR-Digital-M): their RS-485
pair turns around after a poll frame ([Return channel](Return-Channel)). The QuinLED Dig2Analog-Plus-5ch never reports
back (its data line is one-way). What it measures stays on the board. Without answers, a host can't read what a
board supports, and boards simply ignore commands they don't know ([Compatibility and versioning](Compatibility-and-Versioning)).

**How accurate must the host's clock be?**
A monotonic microsecond clock is enough. The boards follow its rate and offset. TIME only has to advance like that
clock; a small constant error doesn't matter.

**How do I find which board is which?**
Send IDENTIFY 1 to one slot: that board blinks its identify pattern for 30 s.

**Which firmware does a board run?**
Send IDENTIFY 5 to its slot: it blinks its firmware version once (3 fast, then major, minor and patch as value codes).

**Can I add my own effects or settings?**
Pixel effects 128-255 are for custom use. Official additions (effects, [CONFIG ids](Config-Ids), slot types) are
assigned in this repository; open an issue or a pull request.

**My project is GPL / EUPL / proprietary. Can I use the header?**
Yes. The header, the test-vector generator and the examples are MIT-licensed, and the specification text is
CC BY 4.0.

**Can I call my firmware "QuinLED Ultra ..."?**
No. You may say your product is "compatible with the QuinLED Ultra protocol", but not use QuinLED in its name. See
[TRADEMARK.md](https://github.com/intermittech/quinled-ultra-protocol/blob/main/TRADEMARK.md).

**Which boards speak it?**
The QuinLED Dig2Analog-Plus-5ch, the Diff-Power-UR-Analog-M and the Diff-Power-UR-Digital-M (CH32V203 or CH32V407), with their firmware. The Dig2Analog-Plus-5ch rev 0.4 prototypes run firmware 0.7.2; hardware qualification is not finished. The two Diff-Power receivers are in development. The reference host is the ESPHome component
`ultra_line` ([quinled-ultra-esphome](https://github.com/intermittech/quinled-ultra-esphome)).
