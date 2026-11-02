Boards covered: [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# LIFE_SYNC: the hub's lifetime counters

Page 0x0E: a hub gives a board's lost lifetime counts back after its power-up, and the rules for the hub's ledger.

Part of the [Return channel](Return-Channel): [timing](Return-Channel-Timing) · [pages: status and
identity](Return-Channel-Pages) · [pages: power and energy](Return-Channel-Power-Pages) · [pages: lifetime and
diagnostics](Return-Channel-Lifetime-Pages) · [LIFE_SYNC](Lifetime-Sync) · [digital ports](Return-Channel-Digital-Ports)
· [a host's checklist](Return-Channel-Host).

## 0x0E LIFE_SYNC: the hub's lifetime counters

[Feature bit 22](Return-Channel-Pages#feature-bits). A board can only store its lifetime record now and then, so a power cut loses what came since its
last write (a short standby wake, for example). A hub that keeps each board's counters (its ledger) sends them back
after the board's power-up, and the board takes what it lost.

## The POLL's arguments

Argument 0 = slot byte 7.

| Argument | Size | Field (`ULTRA_LS_*`) |
|---|---|---|
| 0 | 2 | the board's UID16 (as in its answers) |
| 2 | 16 | LIFETIME bytes 0-15, the same fields and layout: powered, lit, power-ups, overload trips, short trips, supply dips |
| 18 | 4 | the lifetime energy, Wh (as ENERGY 4) |
| 22 | 1 | the low 8 bits of the board's RECORDS (LIFETIME 21) the ledger was reconciled against |

## What the board does

It merges only when UID16 and the RECORDS byte are its own, and once per power-up. Each
counter goes up by the hub's step d ahead (in the wire's units) when 0 < d <= its step, else it stays: nothing is
ever lowered, and a counter ahead by more than its step is ignored while the others still merge. The Diff-Power-UR-Analog-M's steps:

| Counter | Step |
|---|---|
| powered time | 30 days (0.1 h units) |
| lit time | the powered time this merge raised + 0.1 h |
| power-ups | one per 10 s of the powered time this merge raised, + 64 |
| trips, dips | one per 10 s of the powered time this merge raised, + 64 |
| energy | the input rating × the maximum input voltage (both from the descriptor) over the powered time this merge raised + 1 h; with either unknown the energy doesn't merge |

- **The powered time the dependent steps use** is what this merge raised (0 when powered wasn't raised, also when
  it was CAPPED): lit, the counts and the energy then have their small steps only (0.1 h, 64, 1 h at the rating).
- **Each counter's room:** the receiver keeps its powered and lit time in seconds (32 bits) and its energy in Wh (32
  bits), so it never raises one past that: 11,930,464 units of 0.1 h (2^32 - 1 s, ~136 years) and 4,294,967,295 Wh. A
  step that doesn't fit the room left is ignored like one larger than its step (CAPPED). At the room's end the
  counter stays for good (its own counting stops there too; never lowered, never wrapped): a CAPPED there isn't a
  backlog a later power-up catches up, as it is under the step.
- **The order:** power-ups and dips compare modulo 2^24 (the wire's 24 bits: ahead means ahead by less than 2^23, so
  they keep counting past the wire's wrap); the trips (16 bits, saturating at 65,535) and the energy (32 bits) compare
  plainly: a lower hub value never counts as ahead.

The steps limit what a wrong ledger can do; the ledger's correctness is the hub's.

- **A merged counter counts as already stored:** it never makes the board write its flash; it is stored with the
  board's own next lifetime write.
- **Except a long lead:** a merge raising the powered time by a day or more makes a write due, as a day powered does
  (on a synced power-up a week, below). Without it, a receiver whose short standby wakes never write would keep every
  merge in RAM only: the hub's lead would grow with each wake, and after ~108 days of 100 wakes a day pass the 30-day
  step, CAPPED for good.
- **A synced power-up leaves the energy and the time to the ledger:** once a LIFE_SYNC has
  merged this power-up (applied, or nothing was ahead; not CAPPED), the board writes its record only for an event (a
  trip, a watchdog reset, an update, an unplanned supply dip) and after a week powered since its last write, merges
  included. Never for its own energy or powered time alone: not at a planned cut, not while dark. A standby receiver
  with 100 wakes and an evening a day then writes about once in 17 days instead of every day, and the hub's lead stays
  below about a week, far below the 30-day step.
- **A hub that stops syncing:** from the board's next power-up its usual writes again. What the ledger held for it
  then (up to a week powered and its energy) the board never gets.
- **The write allowance** (the flash wear) counts only the board's own powered time, never the hub's: no hub gets more
  writes than that.

## The answer

The DATA bytes:

| Offset | Size | Field |
|---|---|---|
| 0 | 16 | LIFETIME bytes 0-15, after the merge |
| 16 | 4 | the lifetime energy, Wh, after the merge (`ULTRA_LS_A_TOTAL_WH`) |
| 20 | 1 | the result (`ULTRA_LS_R_*`): 0 applied, 1 nothing was ahead, 2 UID16 not the board's, 3 RECORDS not the board's, 4 already merged this power-up, 5 a counter ahead by more than its step or its room (ignored; the others applied; with none applied it doesn't use up the power-up's merge) |
| 21 | 1 | the counters raised (`ULTRA_LS_F_*`): 0x01 powered, 0x02 lit, 0x04 power-ups, 0x08 trips, 0x10 dips, 0x20 energy |
| 22 | 2 | RECORDS, its low 16 bits |

Result 1 doesn't use up the power-up's merge. A board without the feature answers UNSUPPORTED.

## The hub's ledger

The QuinLED ESPHome component's way. What the ledger holds and how it counts:

- One per board, by the full UID (IDENTITY part 0, 0-11): powered and lit time in seconds, energy in mWh, power-ups, both
  trip counts, dips, RECORDS.
- **The ledger is the hub's own accounting, in finer units than the wire's.** It adds each session to its own totals:
  the powered time from the session's own seconds (the port's on time, or STATUS uptime read before the notice), the
  lit time from the time it had the board's outputs on, the energy from ENERGY 0 (BOOT_MWH, the session's mWh, read
  before the notice). It sends the whole wire units of those totals (0.1 h = 360 s, Wh). Never echo the board's
  floor reads (LIFETIME's 0.1 h, ENERGY 4's Wh) into the time and energy fields: the board drops each session's part
  below a unit at the cut, so an echo repeats the stored floor, and short sessions add nothing. A standby-only board
  (30 days of 100 wakes of 4 min, none worth a write of its own) then keeps 0 of its 200 h and 0 of its 1,650 Wh;
  with the hub's own totals it is within one unit of the truth.
- **POWER_UPS = the ledger + the power-on just performed.** The board's power-up count after a boot is its stored
  count + 1, so a ledger that only echoes the last read never brings back a session's power-up the board didn't
  store. The hub counts each power-up it sees (STATUS uptime fell, or the power-ups rose) in its ledger before it
  sends it. **In this order:** first the ledger + 1 for this power-on, then the max with the board's read. The board's
  read already holds this power-on, so a max before the + 1 counts it twice (a month of standby wakes with every 10th
  stored: 300 too many).
- Trips and dips: the max of the ledger and the board's read; they're whole counts.
## The board's reads in the ledger

- **The board's reads raise the time and energy totals only by a lead beyond one wire unit, keeping the fine
  remainder:** with F the total in seconds (or mWh), u the wire unit (360 s, 1,000 mWh) and W the board's read,
  `if W > floor(F / u) + 1 then F += (W - floor(F / u) - 1) x u`; else F stays. Within one unit the board's lead is its
  own rounding: a merge raises it by whole units and keeps the board's own remainder, so after an honest hub's merge
  the board can be up to one unit ahead. A plain `max(F, W x u)` takes that back as elapsed time at the board's next
  write, every time: a year of 50 standby wakes and an evening a day then put 6 h too much in the ledger. A larger
  lead is time the hub didn't see (a missed session, another hub): it comes in, less one unit. On first contact (no
  ledger yet) F = W x u. A used board's stored record keeps its own remainders below a unit (its seconds, its Wh); the
  ledger starts below them and stays there (the rule never takes them in), never above the truth.
- **When:** the board's reads are reconciled only at first contact and at a session's start: the first LIFETIME /
  ENERGY read after the board's power-on, once the previous session is in the ledger. Not on reads during a session:
  they carry the session's own time as the board counts it (its own oscillator, within a few percent of the hub's
  clock), which would come back into the ledger at every read.
- Never more than the truth; after time the hub didn't see, possibly less: a session the board stored while the hub
  was away can cancel against the hub's own merged wakes the board never stored (they only lived in its RAM), and
  then that session is lost to both. A synced board leaves up to a week to the ledger, so such a session is usually
  lost whole (never more than it).
- A hub may refine its fine totals, as long as an estimate can never overshoot (never a whole unit above the truth):
  - the energy since its last ENERGY read, estimated at a cut, only from a reading taken while the receiver was dark
    and its lights stayed off since (the last power x the time since that read); after a reading with the lights on,
    no estimate: the load may have changed;
  - never sub-mWh the board hasn't counted (no rounding up: with a fixed daily load, +0.5 mWh a cut is +6 Wh a year
    above the truth);
  - at first contact, the board's own sub-unit count: the energy as TOTAL_WH x 1000 + BOOT_MWH mod 1000 (the board's
    stored whole Wh, what was merged and this power-up's mWh; the record keeps whole Wh only, so this is the board's
    count, never above it).
## The sync, step by step

- Read LIFETIME and ENERGY once more right before a [planned power-off notice](Host-Behaviour#a-planned-power-off-standby) (the session's tail).
- After the board's power-up (STATUS uptime fell, or power-ups rose): read IDENTITY, LIFETIME and ENERGY; if a ledger
  field is ahead and the board has bit 22, send one LIFE_SYNC with RECORDS' low byte. Applied: done. Capped: again at
  the next power-up. Refused: read again, retry once, then show "needs attention" and keep showing the ledger.
- First contact (no ledger yet): take the board's values (F = W x u), never sync. Later, a board ahead in a field: the
  rules above (a count: the max; time and energy: the lead beyond one unit), at a session's start only.
- Same UID, RECORDS gone backwards (a chip-erased board): restore over several power-ups.
- A different UID at a position: a new device; keep the old ledger.
- Never a POLL between the notice and the cut (a sync, then the notice, then nothing).
- Persist the ledger (its fine totals) at the planned cut and at most every 15 min while on, only on a change of at
  least one wire unit; at the hub's start, the persisted ledger, then the board's reads by the rules above at its
  next session start (not a plain max of the persisted ledger and the board).
- Two hubs never count anything twice; they can count less. While DIAG EXHAUSTED is set, a merge waits in the board's
  RAM until a 3 h run earns a write: show the ledger, not the record.
