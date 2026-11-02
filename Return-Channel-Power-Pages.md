Boards covered: [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Return channel: power and energy pages

Pages 0x06-0x0B and 0x12: the current calibration and its test, POWER (the board current limit and overcurrent
events), SUPPLY (supply dips), HEALTH (channel health), ENERGY (input energy) and LIMITS.

Part of the [Return channel](Return-Channel): [timing](Return-Channel-Timing) · [pages: status and
identity](Return-Channel-Pages) · [pages: power and energy](Return-Channel-Power-Pages) · [pages: lifetime and
diagnostics](Return-Channel-Lifetime-Pages) · [LIFE_SYNC](Lifetime-Sync) · [digital ports](Return-Channel-Digital-Ports)
· [a host's checklist](Return-Channel-Host).

CALIBRATION, CAL_TEST and HEALTH are banked: POLL argument 3 picks five channels
([banks](Return-Channel#the-rw-frame)); "CH1-CH5" below are the bank's five.

## 0x06 CALIBRATION

POLL argument 1 picks the kind: 0 the PWM channels (below), 1 a pixel output (argument 3 = the output).

| Offset | Size | Field (PWM channels) |
|---|---|---|
| 0 | 1 | stored test: 0 none, 1 one level, 4 the standard test (25 / 50 / 75 / 100 %) |
| 1 | 1 | model now (bits 0-3): 0 none, 1 learned, 2 calibrated (and refined since); how the last calibration test ended (bits 4-7, `ULTRA_CA_END_*`): 0 complete (or none since power-up), 1 stopped by a trip, 2 stopped at the installation's limit ([CONFIG 21](Config-Ids); never above it), 3 stopped by a supply dip. A stopped test stores nothing: the calibration before it stays in use |
| 2 | 2 | tests stored on this board |
| 4 | 3 | age of the stored test, s (0xFFFFFF = from before this power-up) |
| 7 | 2 | zero (measurement zero offset), mA |
| 9 | 10 | CH1-CH5 current at 100 % (the model now), mA |
| 19 | 2 | connected load (the sum of the five), mA |
| 21 | 2 | board limit in effect, mA (0xFFFF = unknown, never unlimited) |
| 23 | 1 | its source << 4 \| needed: source 0 board rating, 1 user (CONFIG 21 / stored), 2 [PWM preset](Config-Ids#pwm-presets-config-1), 3 the declared protection ceiling; needed 0 load not known, 1 no (the load can't reach it), 2 yes |

Poll it about 1 s after a calibration test (IDENTIFY 2), and every few minutes.

**A pixel output** (`ULTRA_FEAT_PIXEL_CALIBRATION`): its calibration is an explicit, bounded job (IDENTIFY 2 to the
output; it never starts by itself and saves only once the strip is dark). Argument 0 picks the part: 1 the progress
and metadata (phase, error, configured / detected / used pixel counts, chip, references, epoch), 0 the model (the idle
current and the whole-strip coefficients per colour, at the board's input), 2 its quality. Read part 1, then 0, then 2,
then 1 again, and accept them only with the same count and epoch. The layout: `ULTRA_UC_*` in the header.

## 0x07 CAL_TEST

The stored test in two parts. POLL argument 0 (slot byte 7) = the part; parts 2-255 answer UNSUPPORTED.

| Part | Offset | Size | Field |
|---|---|---|---|
| 0 | 0 | 24 | CH1, CH2, CH3: the current at each of the four levels, mA (u16 each, zero subtracted) |
| 1 | 0 | 16 | CH4, CH5: the same |
| 1 | 16 | 2 | zero, mA |
| 1 | 18 | 4 | the four levels' duties, % (a one-level test: the duty, then 0) |
| 1 | 22 | 1 | levels (as CALIBRATION byte 0) |
| 1 | 23 | 1 | reserved |

## 0x08 POWER: board current limit and overcurrent events

Boards with an input current sense limit their own current and switch off on a short circuit or a lasting overload.
[Feature bit 11](Return-Channel-Pages#feature-bits), `ULTRA_FEAT_POWER_EVENTS`.

**STATUS byte 8**, the power state now, so a plain STATUS poll shows it. Bits 0-3 come with this feature: a board
without it sends them 0, which says nothing (not "not limiting"):

| Bit | Name | Meaning |
|---|---|---|
| 0x01 | LIMITING | The board limit reduces the outputs. Held 2 s after the last reduction, so it doesn't flicker. |
| 0x02 | TRIPPED | The outputs are off after an overcurrent trip, until the retry. The retry policy is [CONFIG 24](Config-Ids) (default 10 retries 1 s apart, then off until a new command or a power cycle). |
| 0x04 | POWER_EVENT | An event is latched that the controller hasn't acknowledged. |
| 0x08 | CH_LIMITING | A channel limit ([channel CONFIG 12](Config-Ids#power-limits)) reduces a channel (held 2 s). |
| 0x10-0x80 | – | bits 4-7 are the reason the light isn't as set ([STATUS](Return-Channel-Pages#0x00-status), `ULTRA_ST_WHY_*`) |

**DATA:**

| Offset | Size | Field (`ULTRA_PW_*`) |
|---|---|---|
| 0 | 1 | NOW: the STATUS bits LIMITING, TRIPPED and CH_LIMITING |
| 1 | 1 | LATCHED since the controller's last acknowledge: 0x01 a limit event, 0x02 an overload trip, 0x04 a short-circuit trip, 0x08 a supply dip (the SUPPLY page) |
| 2 | 2 | limit events since power-up |
| 4 | 2 | overload trips since power-up |
| 6 | 2 | short-circuit trips since power-up |
| 8 | 3 | s since the last limit event started |
| 11 | 3 | s since the last trip |
| 14 | 2 | board limit in effect, mA (0xFFFF = unknown, never unlimited) |
| 16 | 1 | limit source << 4 \| last trip cause. Source: 0 board rating, 1 user, 2 PWM preset, 3 the declared protection ceiling. Cause: 0 none, 1 short circuit, 2 overload |
| 17 | 2 | measured board current when the last limit event started, mA |
| 19 | 2 | measured current at the last trip, mA, saturating (short circuit: the peak sample) |
| 21 | 2 | the limiter's factor now, 0-65535 = 0-1 (65535 = no reduction, 0 = tripped) |
| 23 | 1 | s until the retry after a trip (0 = not tripped, 255 = 255 s or more) |

- **Limit event:** starts when the limiter reduces the outputs after 2 s without reducing them (`ULTRA_PW_HOLD_MS`).
  One long overload is one event, not hundreds. A trip's retry starts scaled down: that reduction belongs to the
  trip and starts no limit event.
- **Overload trip:** the current stays above the limit's trip level for 200 ms.
- **Short-circuit trip:** the outputs go off within ~0.2 ms.
- **While a latch is set,** every answer carries RFLAGS EVENT, and STATUS byte 8 has POWER_EVENT.

**Acknowledge (clearing the latches):** a POLL of the POWER page with these arguments:

| Slot byte | Field |
|---|---|
| 7 | flags: 0x01 ACK (`ULTRA_PW_ARG_ACK`) |
| 8-9 | limit events, as last read |
| 10-11 | overload trips, as last read |
| 12-13 | short-circuit trips, as last read |
| 14-15 | supply dips (the SUPPLY page's count), as last read |

- **A latch clears only when its counter still equals the acknowledged count.** An event after the controller's read
  keeps its latch; a lost answer or POLL loses nothing; repeating the acknowledge does nothing more.
- **The procedure:** read POWER, and the dip count from SUPPLY; show the user what is new; in the next POWER poll,
  acknowledge exactly those counts. Never acknowledge counts you didn't read (e.g. 0 as a generic clear), and never
  carry counts over to another board or across a restart.
- **The answer** shows the state after the acknowledge. POWER has no bank: its argument 3 is part of a count.
- **Everything is in RAM:** a power cycle clears the latches and counters (STATUS shows the reset cause).

## 0x09 SUPPLY: supply dips

Feature bit 12. A dip: the 1 ms readings fall below 90 % of a slow mean of the supply (~4 s) for at least 3 ms, ending
above 93 % for 3 ms; so it works at 12, 24 or 48 V alike. Each new dip also latches POWER 0x08. POLL argument 0 (slot
byte 7): which logged dip the event fields show (0 = the newest, up to 3).

| Offset | Size | Field (`ULTRA_SU_*`) |
|---|---|---|
| 0 | 2 | dips since power-up |
| 2 | 2 | the reference (the slow mean) now, × 10 mV (0 = not known yet) |
| 4 | 2 | the supply now (16 ms average), × 10 mV |
| 6 | 2 | the deepest dip since power-up (lowest reading against its reference): its lowest reading, × 10 mV |
| 8 | 1 | ... that reading in % of its reference |
| 9 | 3 | ... s since it began |
| 12 | 1 | dips in the log (0-4; RAM: a power cycle clears it) |
| 13 | 3 | the selected dip: s since it began |
| 16 | 2 | its lowest reading, × 10 mV |
| 18 | 1 | that reading in % of its reference |
| 19 | 2 | how long it lasted, ms (65535 = 65.5 s or longer; a dip still going isn't in the log yet) |
| 21 | 2 | the board current at its lowest reading, mA |
| 23 | 1 | reserved |

## 0x0A HEALTH: channel health

Feature bit 13 (boards with an input current sense): channel health from the current calibration test (IDENTIFY 2)
and the running channel model, and the MCU temperature peak. Display only.

| Offset | Size | Field (`ULTRA_HE_*`) |
|---|---|---|
| 0 | 1 | flags: 0x01 a test ran since power-up, 0x02 a channel is abnormal, 0x04 current with every output off (an output stuck on, leakage), 0x08 the running model is far off the stored test on a channel; 0x10 a calibration test is suggested (the model far off the stored test for 5 min lit, or a new load); 0x20 too hot (the MCU die over its warning level: 95 °C, until it is back under 85 °C) |
| 1 | 5 | CH1-CH5: the last test's class (low nibble: 0 untested, 1 no load, 2 normal, 3 abnormal) \| reasons (0x10 the current didn't rise with the level, 0x20 far above the test before, 0x40 far below it, or no load where it had one) |
| 6 | 5 | CH1-CH5: the last test at 100 % against the test stored before it, int8 % (−128 = n/a) |
| 11 | 5 | CH1-CH5: the running model at 100 % against the stored test, int8 % (−128 = n/a) |
| 16 | 2 | the board current with every output off, over the stored test's zero, int16 in 2 mA steps, saturating |
| 18 | 2 | the highest MCU die temperature since power-up, int16 0.1 °C (0x8000 = none yet) |
| 20 | 3 | s since then (0xFFFFFF = none yet) |
| 23 | 1 | reserved |

The receiver's thresholds: no load under 20 mA at 100 %; far above / below at ±30 % and ±50 mA; not rising when a
level isn't higher than the one before, or 100 % is under twice 25 %; current while dark from 50 mA over the test
before's zero (100 mA without one); model drift from ±25 %.

## 0x0B ENERGY: input energy

Feature bit 14: the input energy, supply / bus voltage × the measured input current, every ms.

| Offset | Size | Field (`ULTRA_EN_*`) |
|---|---|---|
| 0 | 4 | since power-up, mWh (wraps modulo 2^32: take differences per boot) |
| 4 | 4 | the board's lifetime, Wh (stored on the board at most hourly, when the outputs go dark, and at a supply dip; a factory reset keeps it) |
| 8 | 4 | the input power now, mW |
| 12 | 3 | s since the lifetime value was last stored (0xFFFFFF = not since power-up) |
| 15 | 2 | the LED supply at the receiver output (V_B), × 10 mV (0xFFFF = not measured) |
| 17 | 2 | the input current's highest ~100 ms average since this page was last answered, mA, saturating (the peaks between polls; an answer the host misses takes its window's peak) |
| 19 | 2 | the supply / cable impedance, mΩ: the supply's fall over the input current's rise across settled current steps (0 = not known yet; saturating) |
| 21 | 3 | reserved |

Currents saturate, never wrap: u16 mA up to 65,535 (65,534 where 0xFFFF means unknown).

## 0x12 LIMITS

Optional (a small board may answer UNSUPPORTED): one limit as it applies now. POLL argument 0 the kind (0 a power
domain, 1 a PWM channel, 2 a pixel output), argument 1 its index; an unknown kind or index answers UNSUPPORTED.

| Offset | Size | Field (`ULTRA_LI_*`) |
|---|---|---|
| 0, 1 | 1 each | kind, index |
| 2 | 1 | its power domain |
| 3 | 1 | enforcement flags (hardware cut-off, resettable, hardware limit, firmware limit, firmware model, local only) |
| 4 | 2 | rating, mA |
| 6 | 2 | the user's ceiling as applied (0 = the rating), mA |
| 8 | 2 | the effective ceiling with every upstream limit converted in, mA |
| 10 | 2 | the current now (measured or modelled), mA |
| 12 | 2 | voltage, × 10 mV |
| 14 | 2 | trip level, mA (0 = none) |
| 16 | 1 | quality: 0x01 measured, 0x02 modelled, 0x04 valid, 0x08 local only, 0x10 limiting now |
| 17 | 1 | the parent domain (15 = the root) |
| 18 | 2 | the calibration limit in this domain, mA |

Values are in the selected domain's units, never a raw input-side current; 0xFFFF = unknown.
