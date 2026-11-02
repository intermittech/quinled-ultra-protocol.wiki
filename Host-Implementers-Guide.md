Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Host implementer's guide

What a controller (WLED, MoonLight, your own firmware) must do to drive QuinLED Ultra boards, and what it can add
later. The reference implementation is the ESPHome component `ultra_line` in
[intermittech/quinled-ultra-esphome](https://github.com/intermittech/quinled-ultra-esphome); the portable C99
[sender library](Sender-Library) does all of the below for you. A short platform-neutral example is in
[`examples/`](https://github.com/intermittech/quinled-ultra-protocol/tree/main/examples).

## Minimum

**1. Output:**

- One data pin per port at the 800 kHz profile ([Physical layer](Physical-Layer)): period 1,250 ns, '0' = 312.5 ns
  HIGH, '1' = 937.5 ns HIGH, MSB first, idle LOW. Use the exact ticks of your backend (PARLIO, RMT or SPI).
- A reset gap of ≥ 500 µs after every frame.
- No LOW of 10 µs or more inside a frame (use DMA).

**2. Configuration** the user enters per port:

- the port type (a QuinLED Dig2Analog-Plus-5ch pin or a QuinLED Diff-Power port) and the number of boards N, within the port type's
  [limit](Limits);
- per board, its lights: which channels, their roles, gamma, min / max power.

**3. Frames:**

- 32 N + 8 bytes: N slots, then the header.
- Build slots with the `ultra_slot_*()` functions and the header with `ultra_build_header()`, with TIME = your
  microsecond clock at the frame's last falling edge ([Timing and clock](Timing-and-Clock)).

**4. Start-up:**

1. Send the preamble: `ultra_preamble_frames(N)` frames of `ultra_slot_dark()` slots + a header.
2. Queue a LIGHT_DEF for every light of every board.

**5. On every change of a light:**

- Queue a SET: M, A, B from the light's state, the transition length as the duration, and an absolute start time of
  now + `start_delay`.
- Give it a new SEQ, and send it in 3 frames.
- When the slot goes into a frame, fill in the start offset: the start's ms (rounded once) minus floor(TIME / 1000) of
  that frame. TIME itself is the host clock modulo 2^22 × 1000 µs ([Timing and clock](Timing-and-Clock)).

**6. Refresh:**

- Send a frame at least every 200 ms.
- Slots of boards with nothing new carry the next item of their current state (LIGHT_DEFs and SETs, unchanged SEQ),
  round robin, or a NOP.

That's a working host. Everything the board does with it (16-bit transitions, gamma, smooth fades, staying in step)
comes for free.

### Pseudocode

```c
// per port: N boards; per board: urgent queue + refresh items; SEQ counters per (board, TARGET, type)
on_start():
    for (i = 0; i < ultra_preamble_frames(N); i++) send_frame(all DARK slots)
    for each board b, light l:  queue(b, light_def(b, l), copies = 3)

on_light_change(b, l, state):
    slot = ultra_slot_set(l, ++seq[b][l][SET], flags, M, A, B, transition_ms, 0)
    queue(b, slot, start_us = now_us() + START_DELAY_US, copies = 3)
    refresh_item[b][l][SET] = slot                       // the refresh repeats it

loop():
    if (anything queued || now - last_frame >= 200 ms):
        start = now_us()
        for each board b:  slot[b] = take_urgent(b) or take_refresh(b) or NOP
        stamp start offsets so the SET start = start_us - TIME (TIME computed from the bits)
        ultra_build_header(frame + 32 * N, TIME)
        send_frame(frame); wait for the reset gap
```

## Mapping from an 8-bit host

- M = on/off × brightness. A = the channel's colour component. B = the colour brightness on RGB channels, 65535
  elsewhere.
- Scale 8-bit values with × 257 (255 → 65535).
- Let the board do gamma: set it in LIGHT_DEF, and send linear values, with no gamma table on the host.
- Let the board do transitions: send the target with the transition length instead of intermediate values.

## Host-side effects (e.g. WLED effects)

Analog effects always run on the host ([Effects](Effects)). Stream SETs:

- a new SET (new SEQ) for every update, sent once, not 3 times;
- start offset 0 (start at TIME);
- the duration = the update interval, so the board glides from one value to the next.

A board takes one slot per frame, so with several lights per board, each light updates at a fraction of the frame
rate. See [Limits](Limits).

## Optional

| Feature | What to send |
|---|---|
| PWM frequency, dithering, stagger, signal loss | board CONFIG 1-10 ([CONFIG settings](Config-Ids); the [PWM presets](Config-Ids#pwm-presets-config-1)) |
| Power limits | channel CONFIG 11 / 12, board CONFIG 21, domain CONFIG 33-46 ([Power limits](Config-Ids#power-limits)) |
| Boot protocol (auto / Ultra) | [CONFIG 22](Config-Ids) |
| Power-on and signal-loss levels | SCENE per light, selector 0 and 1 ([Slot types](Slot-Types#0x08-scene)) |
| Soft start | [CONFIG 23](Config-Ids): 0 off, 1 on (the default) |
| Dim to warm | LIGHT_OPT |
| Identify a board | IDENTIFY 1 (blinks), 0 (stop) |
| Show a board's firmware version | IDENTIFY 5: the board blinks its version once |
| Current calibration (boards with an input current sense) | IDENTIFY 3 (dark) to every board, IDENTIFY 2 one board after the other, IDENTIFY 4 |
| Pixel effects (a Diff-Power-UR-Digital-M) | PIXEL_FX and CONFIG 64-77 ([Local pixel effects](Pixel-Effects)) |
| A slower line profile | only for a port whose every node is known; the [rules](Physical-Layer#choosing-the-profile) |
| Answers from Diff-Power receivers | RW frames with POLL slots ([Return channel](Return-Channel)) |
| Boards forced to WS2805 / WS2915 | the WS config-frame switch sequence ([Host behaviour](Host-Behaviour)) |

## Don'ts

- **No undefined values:** no TYPE, TARGET, id, role or flag outside the defined ranges. Reserved bits and spare
  bytes must be 0.
- **No reserved frames:** no HINT or EXT frames, and no broadcast slots. UPD frames only by the update contract
  ([Reserved extensions](Reserved-Extensions#firmware-update-frames)); RW frames with POLL slots only to Diff-Power
  receivers, by the rules in [Return channel](Return-Channel).
- **No more boards than the port type allows,** and on a Dig2Analog-Plus-5ch pin no profile faster than its board count
  allows ([Limits](Limits)).
- **No WS28xx pixels behind Ultra boards** on the same pin.
- **No frames before the preamble:** boards that haven't locked yet forward with the wrong rule, so the boards behind
  them get the wrong slots.

## Check your work

Build the inputs listed in [Test vectors](Test-Vectors) and compare your bytes with `test-vectors/vectors.json`, and
your edges with `test-vectors/golden_traces.json`.
