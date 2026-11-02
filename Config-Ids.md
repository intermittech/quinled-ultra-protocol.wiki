Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# CONFIG settings

CONFIG slots (TYPE 0x05) carry up to 9 (id, value) pairs, values u16, for **one TARGET** each
([Slot types](Slot-Types#0x05-config)). The id says its scope:

| Ids | Scope (TARGET) |
|---|---|
| 1-10, 21-63 | the board (0xFF) |
| 11-20 | a channel (0-239) |
| 64-127 | a pixel output (0-14) |
| 0, 128-255 | unused / reserved |

- **Host-managed:** the host sends them at start-up and keeps repeating them in the refresh. They live in the board's
  RAM and end with Ultra mode, except the ids marked *persisted*, which the board stores (and writes only when the
  value differs).
- **Applied values:** a board clamps a value to its ratings and keeps what it applied. STATUS's CONFIG fingerprint
  (`ultra_config_crc` over the sorted (TARGET, id, applied value) of every id the host set) lets the host check it.
- **Unknown** ids, scopes and TARGETs are skipped; the slot's other pairs still apply. A board's
  [descriptor](Return-Channel-Pages#0x04-identity) says what it has.

## Board settings (TARGET 0xFF)

| Id | Setting | Values |
|---|---|---|
| 1 | PWM preset | 0-14, [table below](#pwm-presets-config-1) (default 8 = 25 kHz) |
| 2 | PWM period | 10 ns units, 1-65535, rounded to a period the board's timer supports; 0 = use the preset |
| 3 | dithering to 16 bit | 0 on, 1 off at low levels ("camera mode"), 2 off |
| 4 | dither threshold (for 3 = 1) | 1-255 = 0.1-25.5 % |
| 5 | dim floor (pulses shorter than the minimum pulse) | 0 skip pulses, 1 clamp, 2 off |
| 6 | minimum pulse | 5-100 × 10 ns |
| 7 | stagger (phase offsets between channels) | 0 off, 1 fixed (thirds of a period), 2 fixed + spread-spectrum PWM, 3 adaptive (least LED supply ripple), 4 adaptive + spread spectrum |
| 8 | signal loss | 0 hold, 1 off, 2 fade off, 3 fade to the light's stored signal-loss level ([SCENE](Slot-Types#0x08-scene) selector 1; never set = dark). The controller's next frames take over as after power-up |
| 9 | signal loss timeout | × 100 ms, 5-600 (default 30 = 3 s) |
| 10 | feedback channel (identify / acknowledge blinks) | 0 red, 1 all, 2 off |
| 21 | the board's input current ceiling | mA at the board's input (the root power domain); 0 = the board's rating, and above it the rating. Boards with an input current sense hold the **measured** current to it (all channels scaled together) |
| 22 | boot protocol (*persisted*) | 0 auto, 1 WS2915, 2 WS2805, 3 Ultra. Auto and Ultra apply at once; WS2915 / WS2805 from the next power-up on (the board then ignores Ultra frames) |
| 23 | soft start (*persisted*) | 0 off, 1 on (the default). After power-up (the first light) and after a trip's retry, the board ramps its outputs from 20 to 100 % over 0.3 s, starting 0-100 ms late (from its chip id), so the boards on one supply or one Diff-Power port don't switch their load on at once |
| 24 | the trips' retry policy (*persisted*) | count \| interval << 8. Count: 0 never retry, 1-254 retries, 255 forever; interval 1-255 s (0 = 1 s). Default 0x010A: 10 retries 1 s apart. After the last retry the outputs stay off until a new command or frame value, or a power cycle; 60 s without a trip starts the count again. Boards with an input current sense ([POWER page](Return-Channel-Power-Pages#0x08-power-board-current-limit-and-overcurrent-events)) |
| 25 | pulse-skip rate | the slowest repeat of the pulse-skipping patterns (CONFIG 5 / 6: levels below the minimum pulse), Hz: 2000 (the default) or 1000; other values are ignored. Only a board whose PWM banks have the flag SKIP_RATE (`ULTRA_PWM_SKIP_RATE`) takes it, and a host sends it to no other board. The tables hold at most 64 periods: from 64 kHz up the slowest rate is f_pwm / 64 (70.31 kHz 1.10 kHz, 100 kHz 1.56 kHz). At 1 kHz the lowest level with full-size pulses is about half the 2 kHz one |
| 33-46 | the ceiling of power domain d = id − 32 (1-14) | mA in that domain; 0 = its rating. Domain 0 is the input: CONFIG 21 (id 32 is reserved, so the setting has one name) |
| 48 | MCU temperature offset | reserved, not settable |

## Channel settings (TARGET = channel)

| Id | Setting | Values |
|---|---|---|
| 11 | LED current at 100 % | mA in the channel's LED domain: the model the power limits and the adaptive stagger use |
| 12 | the channel's current ceiling | mA in its LED domain; 0 = its rating, and above it the rating |

## Power limits

**Send 11** whenever limits are used: the estimates need it. A channel's limit scales that channel alone; CONFIG 21
scales every channel by one factor, so the colour stays. Ceilings in different voltage domains are converted through
the board's calibrated model, never compared as raw currents. No setting raises a hardware ceiling, and 0xFFFF is
never a current.

## Pixel-output settings (TARGET = output)

Ids 64-77 set a pixel output of the Diff-Power-UR-Digital-M: chip, wire order, pixels, frame rate, LED current, current
ceiling, white, virtual strip, policy, signal-loss timeout, line mode, pixel smoothing and source. All persisted; see
[Local pixel effects](Pixel-Effects#config-64-77).

## PWM presets (CONFIG 1)

The analog boards' PWM counts at 144 MHz, so the native steps are 144 MHz ÷ f. Below that, the board dithers to 16 bit.

| Preset | PWM | Native bits |
|---|---|---|
| 0 | 2.197 kHz | 16.0 |
| 1 | 3.107 kHz | 15.5 |
| 2 | 4.395 kHz | 15.0 |
| 3 | 6.215 kHz | 14.5 |
| 4 | 8.789 kHz | 14.0 |
| 5 | 12.43 kHz | 13.5 |
| 6 | 17.58 kHz | 13.0 |
| 7 | 20 kHz | 12.8 |
| 8 | **25 kHz (default)** | 12.5 |
| 9 | 30 kHz | 12.2 |
| 10 | 35.16 kHz | 12.0 |
| 11 | 40 kHz | 11.8 |
| 12 | 50 kHz | 11.5 |
| 13 | 70.31 kHz | 11.0 |
| 14 | 100 kHz | 10.5 |
