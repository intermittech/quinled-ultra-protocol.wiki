Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Host behaviour

How a host keeps a chain of boards in step with an unreliable one-way link. The reference is the ESPHome component
`ultra_line` ([quinled-ultra-esphome](https://github.com/intermittech/quinled-ultra-esphome), `ultra_core.h`,
class `Scheduler`).

## Per board: an urgent queue and a refresh list

Each frame carries one slot per board. For each board, the host picks the slot's content in this order:

1. **Urgent queue:** a new command (SET, LIGHT_DEF, CONFIG, PIXEL_FX, ...) gets a new SEQ and is sent in
   **3 copies** (default), in 3 different frames.
   - First copies go first: the queue sends the command with the fewest copies sent, oldest first.
   - A newer command for the same (TARGET, type) replaces a queued one.
2. **Refresh list:** when the queue is empty, the slot carries the next item of the board's current state, round
   robin:
   - CONFIG pages: all ids, up to 9 per slot, in id order;
   - then for each light: LIGHT_DEF, LIGHT_OPT, SET and the two SCENE levels; for each pixel output its CONFIG and
     its PIXEL_FX segments.

   These carry the same SEQ as before, so a board that has them ignores them, and a board that missed one or just
   powered up picks it up.
3. **NOP** when there is nothing at all.

## Frame pacing

- **With commands pending:** frames go back to back, each followed by the reset gap (≥ 500 µs).
- **At rest:** a frame at least every **200 ms** (the refresh interval). That keeps the shared clock locked and
  repeats the state.
  - Stay well below the boards' signal-loss timeout ([CONFIG 9](Config-Ids), default 3 s).
  - A board that powered up takes up to one refresh cycle to get everything: one slot per frame for each item of its
    state that exists.

## SEQ numbers

- One counter per (board, TARGET, type), TARGET 0xFF for board commands.
- +1 for every new command, wrapping at 255.
- After the host restarts, the boards see TIME jump and reset their SEQ tracking. Starting the counters at random
  values adds safety.

See [Header and slot format](Header-and-Slots#seq-numbers).

## Start-up: the preamble

Before its first commands, the host sends **4 N + 2 frames of DARK slots** (N = boards, `ultra_preamble_frames()`).
These are full frames: N DARK slots and a normal header with TIME.

**Why:**

- A fresh board locks to Ultra on 3 headers. It forwards with the Ultra rule (block 256 bits, pass the rest) one frame
  later, so the next board sees proper Ultra frames about 4 frames after its predecessor.
- A board that remembers Ultra from its last run confirms it on the first frame.
- A board still locked to WS2805 / WS2915 (e.g. an Ultra host took over a running chain) shows its WS window of every
  frame as colours until it locks. With DARK slots that window is all zeros: dark, never a colour.
  - NOP slots wouldn't do: their CRC bytes would show as colours.
  - A header-only frame wouldn't do either: the first board takes the first 256 bits of every frame as its slot.

**When:**

- at host start;
- after the host switches the boards' power on (wait the power-on delay first);
- after the WS switch sequence (below);
- after a change of the port's [profile](Physical-Layer#choosing-the-profile), at the new profile;
- on a manual resync.

Commands queued meanwhile go out after the preamble.

**Boards that power up on their own while the host runs** need nothing: they lock on the headers of normal frames
(their stored protocol waits for the frame end, and a frame ending with a valid Ultra header is never taken as WS).
The refresh then brings them up to date.

## A planned power-off (standby)

A host that switches a line's power, for example a Diff-Power port that sleeps while its lights are off, announces
the cut. The receivers then don't count it as a supply dip, and they don't write their flash for it.

1. **When:** the line's lights have been off for the host's turn-off period. Commands in that period are instant.
2. **The notice:** IDENTIFY 7 (`ULTRA_IDENT_POWER_OFF`, `ultra_slot_power_off()`) in every board's slot of the line,
   3 copies with the same SEQ at 0, 50 and 100 ms. Each board applies it once. Spreading the copies lets a board
   that is busy with its flash for a few ms still catch one.
3. **The cut:** at 200 ms. **No take-backs:** once the notice is sent, the power is always cut. A command that arrives
   meanwhile waits until the line has been off for a while (at least 1 s: the bus must fall below the receivers'
   undervoltage lockout), then wakes it.
4. **The wake:** switch the power on, wait the power-on delay, send the preamble, then the lights' states. Each
   receiver stays dark after a power-up until the first valid frame or 1.5 s, so a woken line shows the host's state,
   not the power-on level first. The host counts the standby cycles itself.

**What a receiver does with the notice** (`ULTRA_FEAT_STANDBY`, [feature bit 21](Return-Channel-Pages#feature-bits)):

- It fades to dark (0.3 s), an identify or version blink too, and stops a running current calibration (nothing is
  stored from it).
- It takes the coming cut as planned: a supply dip that starts in the 10 s after the notice shows nowhere (LIFETIME,
  DIAG, SUPPLY, STATUS, POWER), even if it ends later. A dip that was already running when the notice came stays a dip.
  The supply's reference holds from the notice, so a slow decay (big port caps, 48 V) is the cut's dip too.
- It stays dark while the supply falls after the notice (3 % below its level before) and through the cut's dip, so
  the lights don't come back on the port's caps.
- It writes its lifetime record at the cut only if there is something worth storing: new energy (1 Wh), a trip, a
  watchdog reset or an update, or 10 min powered. A standby cycle alone writes nothing, so frequent cycles don't wear
  the flash. LIFETIME's power-ups therefore include standby wakes, and a short cycle isn't stored.
- Once a LIFE_SYNC has merged this power-up (applied, or nothing was ahead), the energy and the time belong to the
  hub's ledger. The cut writes only for a trip, a watchdog reset, an update or a pending dip's write, or after a week
  powered since the last write ([LIFE_SYNC](Lifetime-Sync#what-the-board-does)).
- If it is still powered 2 s after the notice and the supply is steady (a host that hung), its outputs come back.
  After 10 s it forgets the notice.
- What a short cycle doesn't store, a hub with a lifetime ledger gives back after the next power-up ([LIFE_SYNC](Lifetime-Sync),
  `ULTRA_FEAT_LIFE_SYNC`). The ledger is the hub's own accounting, not an echo of the board's reads.
  It adds the session's seconds and mWh (STATUS uptime, ENERGY's BOOT_MWH, read before the notice) to its own totals,
  sent as whole wire units. POWER_UPS = the ledger + the power-on just performed, then the max with the board's read.
  The board's reads raise the time and energy totals only by a lead beyond one wire unit (within one, it is the
  board's own rounding), at first contact and a session's start only. See
  [LIFE_SYNC, "The hub's ledger"](Lifetime-Sync#the-hubs-ledger).
- A board without the feature (a QuinLED Dig2Analog-Plus-5ch) ignores the notice. It counts the cut as a dip,
  writes its record for it, and shows its power-on level at the wake: keep such ports to about 10 cycles a day. The host knows it switched the port, so it shows neither as a problem.

## Board settings and the boot protocol

- **CONFIG at start-up:** send every [CONFIG value](Config-Ids) the user configured, and keep them in the refresh.
- **[CONFIG 22](Config-Ids), boot protocol** (persisted): what the board runs after power-up (auto, WS2915, WS2805 or Ultra). In
  auto, a board locks to whatever it receives. Send 0 (auto) or 3 (Ultra).

## Switching boards forced to WS2805 / WS2915

A board forced to a WS protocol (boot protocol 1 / 2, a WS config frame, or its console) ignores Ultra frames. The
host reaches it with the board's own **WS config frames**: `ultra_switch_frame()`. Send it only on request, e.g. a
button "switch boards to Ultra".

**The config message** (40 bits): MAGIC `D2 A5`, CMD `01` (protocol), ARG `03` (Ultra), CRC-8/SMBus over the first
4 bytes.

| Frames | Content |
|---|---|
| 0-3 | WS2805 format: every board's 5 bytes = the message |
| 4 | WS2805 format, all zero (the normal frame that completes a config command) |
| 5-8 | WS2915 format: a 32-bit header `FF FF FF 80`, then per board 10 bytes = the message and its complement |
| 9 | WS2915 format, all zero |
| then | the start-up preamble, and everything again, with CONFIG 22 = the boot protocol wanted |

- **Taking it:** a board in a frame's format takes the command after 3 identical copies. It switches to Ultra at once,
  so it ignores the other format, and blinks its acknowledge pattern.
- **Padding:** consecutive frames differ in length by 8 bits (1 or 2 zero bytes of padding). So no board ever counts 3
  frames of one WS protocol in a row, and no board re-locks.
- **Side effect:** a WS2915-format board shows the WS2805 config frames as its slot, a colour flash of up to 4 frames.
- **Limit:** an Ultra board blocks the first 256 bits of every frame, so WS boards behind it get the frames cut at the
  wrong place and are not switched. The same applies behind a board of the other WS format. Switch those on their
  own: put them first on the pin, use a WS controller, or use the console.

Test vectors for 2 boards: [Test vectors](Test-Vectors).
