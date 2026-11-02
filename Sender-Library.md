Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Sender library

A reference host library in plain C99: [`sender/`](https://github.com/intermittech/quinled-ultra-protocol/tree/main/sender)
in the protocol repository, MIT like the header. It lets a controller (WLED, Tasmota, MoonLight, your own ESP32 /
RP2040 / STM32 firmware) speak the QuinLED Ultra protocol (wire 3 only) to QuinLED Dig2Analog-Plus-5ch boards and
QuinLED Diff-Power Ultra receivers without re-deriving the host rules on this wiki. The ESPHome component and the
production jig use the same fixtures.

- **You say what the lights should do;** the library keeps each board's state and builds every frame.
- **You turn the bytes into pulses:** exact encoders for the ESP32 PARLIO (9.6 MHz) and RMT (40 / 80 MHz), and an SPI
  encoder for the 800 kHz profile.
- **No dependencies, no heap:** the caller provides all storage. No RTOS or Arduino needed. Boards describe
  themselves; the library has no product table.

The API, porting notes and examples: the library's
[README](https://github.com/intermittech/quinled-ultra-protocol/blob/main/sender/README.md).

**Install:** one package (version 0.3.2-draft, the protocol release it targets) for PlatformIO (`library.json`), the
Arduino IDE (`library.properties`), ESP-IDF (`idf_component.yml`) and CMake. It carries byte-identical copies of the
release's `ultra_protocol.h`, `ultra_update.h` and `ultra_transport.h`; `PROTOCOL-PIN.json` and its tests check them.

## What it does for you

| Rule | In the library |
|---|---|
| The start-up preamble, 4 N + 2 DARK frames | at start, after `ultra_sender_resync()`, after `ultra_sender_power()`, after the WS switch sequence and a profile change; commands queued meanwhile start after it |
| 3 copies per command, first copies first, a newer command replacing a queued one | the queue of each board |
| The refresh at rest: CONFIG, then per light LIGHT_DEF, LIGHT_OPT, SET and both SCENE levels, the pixel outputs' CONFIG and effects; NOP when there is nothing | `ultra_sender_next_frame()`: a frame at least every 200 ms |
| SEQ numbers per (board, TARGET, type), random at start | each command takes the next one |
| TIME = the host clock at the frame's last falling edge, from the backend's real ticks | computed for every frame |
| One absolute start per command, re-stamped against every frame's TIME | SET (int16 ms) and PIXEL_FX (int32 ms); a late copy catches up; start delay and group starts across ports |
| Host-run analog effects ([Effects](Effects)) | `ultra_sender_stream()`: replaceable targets with a glide, one copy each |
| Per-port profiles ([Physical layer](Physical-Layer)) | `ultra_timing_profile()`, `ultra_sender_profile()` / `_acquire()` / `_accept()`, training frames, the AUTO step-down from LINK_STATS (`ultra_auto_step()`); PARLIO lanes of different profiles side by side |
| Per-port-type board limits ([Limits](Limits)) | 8 on a Diff-Power port, 50 on a Dig2Analog-Plus-5ch pin; `ultra_port_line_profile()` gives a pin's profile for its board count |
| A planned power-off ([Host behaviour](Host-Behaviour#a-planned-power-off-standby)): IDENTIFY 7 in every board's slot, 3 copies with one SEQ at 0, 50 and 100 ms, the cut at 200 ms | `ultra_sender_power_off()`; `ultra_sender_power_off_at()` says when to cut; the line stays quiet until `ultra_sender_power(on)` wakes it |
| Switching boards forced to WS2805 / WS2915 | `ultra_sender_switch_to_ultra()`: the 10 WS config frames, the preamble, [CONFIG 22](Config-Ids) |
| Local pixel effects ([Pixel effects](Pixel-Effects)) | `ultra_sender_pixel_fx()` / `_at()` / `_start()`, `ultra_sender_pixel_config()` (CONFIG 64-77), `ultra_sender_pixel_line_mode()` |
| A digital port ([Return channel: digital ports](Return-Channel-Digital-Ports)) | `ultra_sender_digital()`; `ultra_dport.h`: the marker envelope, the power-up wait, the hand-back, the 3 + 3 back-off |
| Descriptors and limits | `ultra_sender_descriptor.h` validates a board's descriptor; bound descriptors clamp requested ceilings |
| Only defined values | undefined roles, flags, targets, modes and [CONFIG values](Config-Ids) are refused before anything changes |

## Using it

```c
ultra_sender_config_init(&cfg, boards, lights);   /* 3 copies, 200 ms refresh, profile 800 at 9.6 MHz */
ultra_sender_init(&line, &cfg, board_storage, item_pool, n_items);
ultra_sender_light_def(&line, board, light, &def);                   /* roles, gamma, min / max power */
ultra_sender_set(&line, board, light, &values, 500, 0, now_us());    /* M, A, B over 500 ms */

for (;;) {                                         /* whenever the line is free */
    uint32_t n = ultra_sender_next_frame(&line, now_us(), frame);
    if (n)
        send(frame, n);                            /* in one go, then >= 500 us LOW */
}
```

- **Clock:** one monotonic 64-bit microsecond clock for everything.
- **The line's timing is the backend's:** TIME is computed from the real ticks of the output (PARLIO, RMT or SPI), so
  initialise the output first and hand its effective timing to the line. Never derive TIME from a nominal rate.
- **No LOW of 10 µs or more inside a frame:** DMA, or a peripheral FIFO refilled in time.
- **Storage:** 168 bytes per line, 128 per board and 60 per piece of a light's state; optional state (AUTO,
  LINK_STATS, updates, PARLIO lanes, descriptor views) only when used. `ULTRA_SENDER_MAX_BOARDS` (default 8) sizes a
  line's storage: build with 50 for a long Dig2Analog-Plus-5ch pin.
- **Code:** about 34 KB on an ESP32 with every module.

## Return channel and updates

- **`ultra_sender_rc.h`:** RW frames with POLL slots for every page (banks, parts, LIFE_SYNC) and the answers'
  extraction and checks ([Return channel](Return-Channel)).
- **`ultra_sender_update.h` / `ultra_sender_job.h`:** the firmware update host side
  ([Reserved extensions](Reserved-Extensions#firmware-update-frames)). `ultra_update_job_begin()` is "update all
  receivers on this port": it checks the port type's limit and line speed, plans every board from a trusted
  inventory and the authenticated release, refuses when a known receiver doesn't answer (each named "not answering:
  check power and cable"), and sends one blind subtransfer per exact target with at least three DATA passes and END
  three times, V407 then V203. `ultra_update_job_recover()` sends one silent known board its image blind. After the job
  come 2,100 ms of quiet from the last END, the idle confirmation (six session-zero PINGs) and a report per
  board (verified, already current, skipped, sent unverified, unreachable, failed). The caller authenticates the release (signature, hashes) and owns the port while the job runs.

## How it is tested

`python sender/test/run_tests.py` from the repository root:

- **Every fixture** ([Test vectors](Test-Vectors)) produced through the library's API, byte for byte, in Python, C and
  C++; the golden traces edge for edge.
- **The host rules** frame by frame, the scheduler, the profile and AUTO state machines, PARLIO lanes, the update
  preflight, pacing, failure paths and confirmation.
- **The recorded limits** (`check_rules.py`): the sender refuses 9 boards on a Diff-Power port and 51 on a
  Dig2Analog-Plus-5ch pin.
- Under AddressSanitizer, at `-Wall -Wextra` with GCC, Clang and MSVC. Physical timing, cables and supplies still need
  hardware qualification.
