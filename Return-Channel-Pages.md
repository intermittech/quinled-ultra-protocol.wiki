Boards covered: [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Return channel: status and identity pages

Pages 0x00-0x05 and 0x0F: STATUS (every board with a return channel), OUTPUTS, ACKS and ERRORS (optional), IDENTITY
in three parts (the board, its firmware's features, its target), FW_UPDATE and DESCRIPTOR. All values big-endian; ages
u24 seconds (0xFFFFFF = none since power-up); counters wrap.

Part of the [Return channel](Return-Channel): [timing](Return-Channel-Timing) · [pages: status and
identity](Return-Channel-Pages) · [pages: power and energy](Return-Channel-Power-Pages) · [pages: lifetime and
diagnostics](Return-Channel-Lifetime-Pages) · [LIFE_SYNC](Lifetime-Sync) · [digital ports](Return-Channel-Digital-Ports)
· [a host's checklist](Return-Channel-Host).

## 0x00 STATUS

| Offset | Size | Field (`ULTRA_ST_*`) |
|---|---|---|
| 0 | 3 | firmware version: major, minor, patch (0 = a development build) |
| 3 | 1 | board id (its revision: IDENTITY part 0) |
| 4 | 3 | uptime, s (wraps after 194 days: compare modulo 2^24; after a restart it starts at 0 again) |
| 7 | 1 | reset cause of this start: 0x01 pin, 0x02 power, 0x04 software (also an update's restart), 0x08 watchdog, 0x10 window watchdog, 0x20 low power |
| 8 | 1 | power state: 0x01 LIMITING, 0x02 TRIPPED, 0x04 POWER_EVENT, 0x08 CH_LIMITING (below); bits 4-7 why the light isn't as set (below) |
| 9 | 2 | MCU die temperature, int16 0.1 °C (0x8000 = not valid) |
| 11 | 2 | board temperature sensor, int16 0.1 °C (0x8000 = none) |
| 13 | 2 | supply / bus voltage, × 10 mV (0xFFFF = not measured) |
| 15 | 2 | the 3.3 V rail, × 10 mV (0 = not known) |
| 17 | 2 | input current (~100 ms average), mA |
| 19 | 1 | measured: 0x01 the voltage (13), 0x02 the current (17), 0x04 the board sensor (11), 0x08 the channel currents (OUTPUTS 10-19) come from a calibrated model |
| 20 | 1 | PWM preset in use ([CONFIG 1](Config-Ids#pwm-presets-config-1)), 0xFF = a raw period ([CONFIG 2](Config-Ids)) |
| 21 | 2 | CONFIG fingerprint: `ultra_config_crc` over (TARGET, id, applied value) of every [CONFIG id](Config-Ids) the host set, sorted by TARGET and id |
| 23 | 1 | protocol mode ([CONFIG 22](Config-Ids)'s values) << 4 \| stagger ([CONFIG 7](Config-Ids)) |

The MCU temperature is the MCU's internal sensor: a trend and over-temperature value, its absolute offset varies
per chip by up to ~±20 °C. The CONFIG fingerprint covers what the host set, as the board applied it (after clamping):
the host compares it with its own `ultra_config_crc`.

**Why the light isn't as set** (STATUS 8 bits 4-7, `ULTRA_ST_WHY_*`): the first of these that applies, so one
STATUS poll gives a host its status sensor. The limits (bits 0 and 3) come alongside: a light can be limiting and in
its soft start at once.

| Code | Means |
|---|---|
| 0 | as set (or only limited: bits 0 / 3) |
| 1 | off after a short-circuit trip, until the retry |
| 2 | off after an overload trip, until the retry |
| 3 | off: the retries used up ([CONFIG 24](Config-Ids)), until a new command or a power cycle |
| 4 | the test jig's mode |
| 5 | a current calibration test (IDENTIFY 2) |
| 6 | too hot: the MCU die over its warning level (a warning: nothing dims; HEALTH flag 0x20) |
| 7 | a supply dip now or in the last 30 s (SUPPLY has them) |
| 8 | signal loss ([CONFIG 8](Config-Ids)) |
| 9 | the soft start ramps the outputs |
| 10 | a dark hold (IDENTIFY 3) |
| 11 | a blink pattern: identify, an acknowledge, the version, a fault code |
| 12-15 | reserved (a host shows them as "other") |

**Bus side and LED side:** a Diff-Power receiver measures current at its input, on the Diff-Power bus. Every current
it reports is that input current, or a channel's modelled share of it: STATUS 17, POWER's currents and limit, ENERGY,
CALIBRATION, and OUTPUTS's channel currents. Its rating is the port's 2.25 A. Limits set in another power domain are
converted with the board's calibrated model. The LED side: ENERGY's V_B (the supply at the output) only.

## 0x01 OUTPUTS (optional)

Banked: argument 3 picks five channels ([banks](Return-Channel#the-rw-frame)).

| Offset | Size | Field (`ULTRA_OU_*`) |
|---|---|---|
| 0 | 10 | the bank's five channels' output now, after every limit (what the PWM shows), u16 each |
| 10 | 10 | their current contribution at the board's input, from the channel model, mA |
| 20 | 1 | reserved (0) |
| 21 | 1 | lights with a LIGHT_DEF since power-up |
| 22 | 1 | channels still showing the stored power-on level (bit n = the bank's channel n) |
| 23 | 1 | why the outputs differ from the lights' states: 0x01 board limit, 0x02 tripped, 0x04 channel limit, 0x08 dark hold (IDENTIFY 3), 0x10 a pattern (identify / acknowledge / version), 0x20 soft start, 0x40 signal loss, 0x80 a calibration test or the test jig |

Per-channel power = the voltage (STATUS 13) × the channel current; while the voltage isn't measured, the host uses its
configured supply voltage.

## 0x02 ACKS (optional)

The last SEQ taken per target and slot type: the engine's duplicate filter, not a confirmation that a setting was
stored. POLL arguments 0-2 (slot bytes 7-9): the slot types of the three columns (0 = LIGHT_DEF, SET, reserved);
argument 3 the bank of lights.

| Offset | Size | Field (`ULTRA_AK_*`) |
|---|---|---|
| 0 | 18 | last SEQ: the bank's five lights, then the board (TARGET 0xFF), 3 columns each, byte 3 × row + column |
| 18 | 3 | bit (3 × row + column) = none since power-up (its byte reads 0) |
| 21 | 2 | CONFIG fingerprint, as STATUS 21 |
| 23 | 1 | reserved |

A column for a reserved type or for PIXEL_FX always reads "none" with SEQ 0: pixel segments are acknowledged on the
[PIXEL_FX page](Pixel-Effects#pages-0x10-pixel-and-0x11-pixel_fx).

## 0x03 ERRORS (optional)

u16 counters since power-up (the host takes differences). A board with only pixel outputs keeps its counters on the
PIXEL page instead and answers UNSUPPORTED here.

| Offset | Field (`ULTRA_ER_*`) |
|---|---|
| 0 | frame ends seen |
| 2 | Ultra headers decoded |
| 4 | frames of an Ultra length without a valid header |
| 6 | own slots decoded |
| 8 | captures that failed to decode |
| 10 | response windows taken part in (before this one) |
| 12 | answers sent (before this one) |
| 14 | POLLs decoded without taking part (clock not rated, too late) |
| 16 | windows given up for contention (check or burst) |
| 18 | flash records written |
| 20 | the stack's high-water mark, bytes |
| 22 | reserved (2) |

## 0x04 IDENTITY

Three parts, chosen by POLL argument 0 (`ULTRA_ID_PART_*`); 3-255: UNSUPPORTED. Read all three at the start and
whenever UID16 changes.

**Part 0, the board** (`ULTRA_ID_PART_BOARD`):

| Offset | Size | Field (`ULTRA_ID_*`) |
|---|---|---|
| 0 | 12 | MCU unique id |
| 12 | 4 | firmware version word: major << 24 \| minor << 16 \| patch << 8 \| pre-release; 0 = unknown |
| 16 | 1 | bootloader version (0 = none) |
| 17 | 1 | board id: 1 Dig2Analog-Plus-5ch (never answers), 2 Diff-Power-UR-Analog-M, 3 Diff-Power-UR-Digital-M; 4-253 later boards; 0 and 255 never |
| 18 | 1 | PCB revision: major << 4 \| revision (0x04 = v0r4, 0x11 = v1r1) |
| 19 | 1 | wire VERSION (3) |
| 20 | 2 | descriptor length, bytes |
| 22 | 2 | descriptor CRC-16 |

**Part 1, the firmware's features** (`ULTRA_ID_PART_FEATURES`): 192 [feature bits](#feature-bits), six u32 words
(`ULTRA_IDF_*`), big-endian each. Word w (bytes 4w to 4w+3) holds bits 32w to 32w+31, bit 32w its least significant
one: word 0 is the `ULTRA_FEAT_*` masks. `ultra_feat_has(data, bit)` reads any bit. Keep all 192, unknown ones too.

**Part 2, the target** (`ULTRA_ID_PART_TARGET`), from the bootloader's protected info:

| Offset | Size | Field |
|---|---|---|
| 0 | 16 | the target: board, MCU, package, flash layout, boot ABI, boot features, assembly variant, PCB revision (1 each), app slot base u32, app slot size u32. A firmware image installs only on exactly this target |
| 16 | 3 | flash geometry |
| 19 | 1 | record format |
| 20 | 1 | descriptor format |
| 21 | 1 | the bootloader's entry bound, × 10 ms (5-255) |
| 22 | 2 | zero |

A host caches a descriptor by (board, revision, target, firmware, descriptor length and CRC). A board that can't
answer (a Dig2Analog-Plus-5ch) gets the same facts from its firmware release or the production jig's export, never
from a guess by board id.

### Feature bits

IDENTITY part 1 (`ULTRA_FEAT_*`: word 0 as masks): what the board's firmware supports. Every bit is official,
assigned in order. What the hardware has is in the [descriptor](#0x0f-descriptor), never in a feature bit.

| Bit | `ULTRA_FEAT_` | The board has |
|---|---|---|
| 0 | SCENE | the stored power-on and signal-loss levels ([SCENE](Slot-Types#0x08-scene)) |
| 1 | DIM_TO_WARM | [LIGHT_OPT](Slot-Types#0x09-light_opt) dim to warm with red assist |
| 2 | DTW_POINTS | LIGHT_OPT set points |
| 3 | CURRENT_SENSE | the board current sense in use ([CONFIG 21](Config-Ids) = the measured current) |
| 4 | CALIBRATION | IDENTIFY 2 (current calibration), the [CALIBRATION](Return-Channel-Power-Pages#0x06-calibration) / [CAL_TEST](Return-Channel-Power-Pages#0x07-cal_test) pages |
| 5 | DARK_HOLD | IDENTIFY 3 / 4 (hold dark, release) |
| 6 | FW_UPDATE | UPD sessions (the app with a bootloader) |
| 7 | BOOT_PROTOCOL | CONFIG 22 |
| 8 | STAGGER_ADAPTIVE | CONFIG 7 values 3 / 4 |
| 9 | MCU_TEMP | STATUS: the MCU temperature and the 3.3 V rail |
| 10 | VERSION_BLINK | IDENTIFY 5: the firmware version as blinks |
| 11 | POWER_EVENTS | the [POWER](Return-Channel-Power-Pages#0x08-power-board-current-limit-and-overcurrent-events) page and STATUS byte 8 bits 0-3 |
| 12 | SUPPLY_DIPS | the [SUPPLY](Return-Channel-Power-Pages#0x09-supply-supply-dips) page |
| 13 | HEALTH | the [HEALTH](Return-Channel-Power-Pages#0x0a-health-channel-health) page |
| 14 | ENERGY | the [ENERGY](Return-Channel-Power-Pages#0x0b-energy-input-energy) page |
| 15 | SOFT_START | [CONFIG 23](Config-Ids) |
| 16 | | *reserved* (retired, never reused) |
| 17 | LIFETIME | the [LIFETIME](Return-Channel-Lifetime-Pages#0x0c-lifetime-the-boards-odometer) page |
| 18 | DIAG | the [DIAG](Return-Channel-Lifetime-Pages#0x0d-diag-diagnostics) page |
| 19 | RETRY | CONFIG 24, the trips' retry policy |
| 20 | LOSS_SCENE | CONFIG 8 value 3: signal loss fades to the stored signal-loss level |
| 21 | STANDBY | IDENTIFY 7, the [planned power-off notice](Host-Behaviour#a-planned-power-off-standby) |
| 22 | LIFE_SYNC | the [LIFE_SYNC](Lifetime-Sync) page 0x0E: the hub's lifetime counters |
| 23 | PIXEL_CALIBRATION | a pixel output's current test and address count (IDENTIFY 2 to the output, CALIBRATION for the output) |
| 24-191 | | *reserved*: later official features, in order |

Decide which optional pages to poll from the features, the descriptor and the answers (an UNSUPPORTED page stays
unsupported until the firmware or the board changes), not from the wire VERSION. A board may leave out POWER, SUPPLY
and DIAG (the Diff-Power Ultra Receiver Digital-Medium on the CH32V203 does, for its flash); it still counts its supply
dips in LIFETIME and gives STATUS's supply reason, and every board reports the supply impedance on ENERGY.

## 0x05 FW_UPDATE

After a [firmware update](Reserved-Extensions#firmware-update-frames): what the running app says about its installed
image. All POLL arguments 0. A board without update support or valid update records answers UNSUPPORTED.

| Offset | Size | Field (`ULTRA_FU_*`) |
|---|---|---|
| 0 | 1 | format (1) |
| 1 | 1 | flags: 0x01 VERIFIED, 0x02 CONFIRMED, 0x04 a trial saw a valid host frame |
| 2 | 1 | trial records for this image |
| 4 | 4 | firmware version |
| 8 | 4 | image body length |
| 12 | 4 | body CRC |
| 16 | 4 | descriptor CRC |

An update counts as installed only with VERIFIED and CONFIRMED, the expected version, length and CRCs, and the full
IDENTITY of the same board.

## 0x0F DESCRIPTOR

The board's descriptor: fixed bytes in its firmware that say what it has. POLL argument 0 = the part: 24 bytes each,
up to 6,144 bytes (256 parts); IDENTITY part 0 gives the length and CRC. An 11-byte header (format, header length,
length, CRC-16, board, lights, records, flags, assembly variant) and then type-length-value records: LINK (each data
interface: kind, line profiles, forwarding, return, marker), DOMAIN (power domains with their voltage and current
ratings), PWM (channel banks), PIXEL (pixel outputs), SENSE, TIMING, RESOURCES and NAME (the product name). A host
skips records it doesn't know. The fields:
[`docs/descriptor.md`](https://github.com/intermittech/quinled-ultra-protocol/blob/main/docs/descriptor.md).
