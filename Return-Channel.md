Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Return channel

Boards answering the controller: their identity and descriptor, temperatures, the supply voltage, currents, power
events, error counters, the firmware version, the lifetime record, diagnostics and link statistics. The firmware of the
QuinLED Diff-Power Ultra receivers implements it (the Diff-Power-UR-Analog-M: `BOARD=2`; the Diff-Power-UR-Digital-M:
`BOARD=3`). A controller that never sets RW needs nothing on this page.

**Constants:** `ULTRA_HDR_RW`, `ULTRA_POLL`, `ULTRA_POLL_*`, `ULTRA_RW_*`, `ULTRA_RSP_*`, `ULTRA_PAGE_*`, and the page
fields (`ULTRA_ST_*`, `ULTRA_OU_*`, `ULTRA_AK_*`, `ULTRA_ER_*`, `ULTRA_ID_*`, `ULTRA_IDT_*`, `ULTRA_IDF_*`,
`ULTRA_FEAT_*`, `ULTRA_FU_*`, `ULTRA_PW_*`, `ULTRA_SU_*`, `ULTRA_HE_*`, `ULTRA_EN_*`, `ULTRA_CA_*`, `ULTRA_UC_*`,
`ULTRA_LT_*`, `ULTRA_DG_*`, `ULTRA_LS_*`, `ULTRA_LC_*`, `ULTRA_LI_*`). **Helpers:** `ultra_slot_poll`,
`ultra_poll_valid`, `ultra_rw_slot_us`, `ultra_rw_window_us`, `ultra_rw_next_us`, `ultra_answer_check`,
`ultra_config_crc`, `ultra_feat_has`, `ultra_bank_count`, `ultra_bank_mask`. **[Test vectors](Test-Vectors):** the
`poll_*` and `answer_*` vectors (STATUS, OUTPUTS and ACKS banks, IDENTITY parts, DESCRIPTOR, LIMITS, LINK_STATS,
PIXEL, PIXEL_FX, the power and lifetime pages).

## Physical layer

- **QuinLED Diff-Power only:** the RS-485 pair turns around for a short **response window** after an RW frame. On a
  pixel port (the Diff-Power-UR-Digital-M) the frames go behind a marker and the window is keyed to the hub's
  release: [digital ports](Return-Channel-Digital-Ports).
- The single-ended 5 V data wire of a Dig2Analog-Plus-5ch pin is one-way.
- **The QuinLED Dig2Analog-Plus-5ch never answers,** in any revision. Its current / voltage sense, temperature and
  calibration stay on the board: protection, limits and its console.
- **A board without a return channel** (every Dig2Analog-Plus-5ch) keeps its lock and
  clock sync on an RW frame and ignores every slot of it. It doesn't relay answers either, so the boards behind it
  can't be heard.
- The answer rate is independent of the forward [profile](Physical-Layer): a port at 200 kHz still answers at
  1 Mbaud, 500 or 250 kbaud.

## The RW frame

**Header FLAGS 0x01 RW:** a response window follows this frame.

- **Never with EXT** (until an extension defines it: a board with RW and EXT doesn't take part). RW with UPD is the
  update's own status poll, not a POLL slot.
- **Every board's slot is a POLL** (slot type 0x07, TARGET 0xFF). Behind the last board that answers or relays, the
  slots may be of any type: those boards don't take part and don't turn around.
- **One R and one rate:** every POLL of the frame carries the same R and the same rate.
- **Indices:** the answer indices are unique, less than R, and rise along the chain (board 0's lowest). A board
  between the hub and an answering board gets index 0xFF (relay only). A simple plan: index = the position among the
  receivers, R = the receiver count. Every board before the last one asked must relay (its descriptor's LINK has
  RELAY) and every asked board must answer (RETURN). The sender library refuses any other plan before it sends.

**POLL slot:**

| Slot byte | Field (`ULTRA_POLL_*`) |
|---|---|
| 3 | answer index 0..R−1, or 0xFF = relay only (the page and its arguments are ignored) |
| 4 | R = response slots in this window, 1-16 |
| 5 | page |
| 6 | rate: 0 = 1 Mbaud, 1 = 500 kbaud, 2 = 250 kbaud; 3-255 reserved |
| 7-29 | page arguments ("argument 0" = slot byte 7; argument 3 = slot byte 10 selects the **bank**, below) |

A POLL is valid (`ultra_poll_valid`) with TARGET 0xFF, 1 ≤ R ≤ 16, index < R or 0xFF, and a known rate. A board
answers every valid POLL, a repeated SEQ too.

**Banks:** OUTPUTS, ACKS, HEALTH, CAL_TEST, CALIBRATION and DIAG part 1 show five channels (or lights) at a time.
Argument 3 picks bank b: entry k is channel 5b + k. A bank's missing entries are 0 (ACKS rows: "never"); a bank
beyond the board's count answers UNSUPPORTED. The pixel pages (CALIBRATION for a pixel output, PIXEL, PIXEL_FX) use
argument 3 as the output. Bank 0 has the same layout as a five-channel board.

**When to poll:**

- Not before the chain is locked: the start-up DARK preamble, then **at least 1 s of headers** (`ULTRA_RW_LOCK_MS`).
  A board takes part only once it has measured the controller's clock rate (within ±200 ppm).
- Never during an update session.
- After a board restarted (its uptime fell, or its answers stopped), wait at least 1 s before polling past it.
- **The next frame** comes no earlier than `ultra_rw_next_us()`: W + 200 µs, and after every board's forwarding is
  back (W + 80 µs) plus the port's full reset LOW, answers or not (W + 580 µs at a 500 µs gap).
- Suggested: at most one RW frame per 10 ms per port; a pending command goes first.

## Taking part

A board takes part in a window when **its own slot is a valid POLL and the header has RW and not EXT**, and it has
measured the controller's clock rate. Then:

1. **Turnaround** at 250-900 µs: the forwarding gate stays closed (output LOW, not high-Z) until the window ends, so
   the relayed answers are never forwarded downstream as a frame.
2. **Turnaround check** at 920-977 µs: the line HIGH for at most 5 µs, read back. LOW means the segment above is still
   driven: a board there doesn't take part (the Diff-Power-UR-Digital-M counts it: [PIXEL part 0](Pixel-Effects#pages-0x10-pixel-and-0x11-pixel_fx) BUSY).
3. **The burst** in its slot (relay-only boards skip it), with the same read-back right after the line goes HIGH.
4. **A failed read-back,** at the check or at the burst: **no answer and no relay for the rest of the window**
   (otherwise it would drive into the board above), and CONTENTION in its next answer.
5. **Forward mode again** at W .. W + 80 µs, with the newest gate plan.

**A missing answer is normal:** a lost POLL, a flash write just before the frame, a late main loop, a CRC error, a
clock not rated yet after a restart. The host retries in a later window with a new SEQ. A board that declines latches
the reason for [DIAG part 2](Return-Channel-Lifetime-Pages#0x0d-diag-diagnostics). A board that doesn't take part also
silences every board behind it (they stop at the check); usually the next window gets them all.

## The answer

| Byte | Field |
|---|---|
| 0 | SYNC `0xA5` |
| 1 | PAGE as polled (0xFE BUSY, 0xFF UNSUPPORTED) |
| 2 | INDEX << 4 \| RFLAGS |
| 3 | SEQ of the POLL |
| 4-5 | UID16: `ultra_crc16` over the MCU's 12 unique-id bytes in address order (IDENTITY part 0, 0-11) |
| 6-29 | DATA (24 bytes), big-endian fields |
| 30-31 | CRC-16 (`ultra_crc16` over bytes 0-29; `ultra_answer_check`) |

**RFLAGS:** 0x01 EVENT (a POWER latch is set); 0x02 STALE: **reserved, never sent** (every answer is built when its
POLL's frame ends; the pages' ages say how old an event is); 0x04 CONTENTION (a check or a burst found the line taken
since the last answer that went out); 0x08 reserved. A host ignores bits it doesn't know.

UID16 is a fingerprint: it shows when the board at an index changed. The full identity is the IDENTITY page's 12 bytes.
An answer doesn't echo the part or bank it was asked for: the host matches it to its own POLL.

## Pages

| Page | Name | |
|---|---|---|
| 0x00 | [STATUS](Return-Channel-Pages#0x00-status) | every board with a return channel |
| 0x01 | [OUTPUTS](Return-Channel-Pages#0x01-outputs-optional) | optional (a board may answer 0xFF); banked |
| 0x02 | [ACKS](Return-Channel-Pages#0x02-acks-optional) | optional; banked |
| 0x03 | [ERRORS](Return-Channel-Pages#0x03-errors-optional) | optional |
| 0x04 | [IDENTITY](Return-Channel-Pages#0x04-identity) | three parts (POLL argument 0): 0 the board, 1 its features, 2 its target and flash geometry |
| 0x05 | [FW_UPDATE](Return-Channel-Pages#0x05-fw_update) | the installed image's confirmation, after an update |
| 0x06 | [CALIBRATION](Return-Channel-Power-Pages#0x06-calibration) | boards with the input current sense; PWM channels or a pixel output |
| 0x07 | [CAL_TEST](Return-Channel-Power-Pages#0x07-cal_test) | boards with the input current sense |
| 0x08 | [POWER](Return-Channel-Power-Pages#0x08-power-board-current-limit-and-overcurrent-events) | boards with the input current sense |
| 0x09 | [SUPPLY](Return-Channel-Power-Pages#0x09-supply-supply-dips) | |
| 0x0A | [HEALTH](Return-Channel-Power-Pages#0x0a-health-channel-health) | boards with the input current sense |
| 0x0B | [ENERGY](Return-Channel-Power-Pages#0x0b-energy-input-energy) | |
| 0x0C | [LIFETIME](Return-Channel-Lifetime-Pages#0x0c-lifetime-the-boards-odometer) | |
| 0x0D | [DIAG](Return-Channel-Lifetime-Pages#0x0d-diag-diagnostics) | three parts |
| 0x0E | [LIFE_SYNC](Lifetime-Sync#0x0e-life_sync-the-hubs-lifetime-counters) | the hub's lifetime counters, merged by the board |
| 0x0F | [DESCRIPTOR](Return-Channel-Pages#0x0f-descriptor) | the board's descriptor, 24 bytes per part |
| 0x10, 0x11 | [PIXEL, PIXEL_FX](Pixel-Effects#pages-0x10-pixel-and-0x11-pixel_fx) | boards with a pixel output |
| 0x12 | [LIMITS](Return-Channel-Power-Pages#0x12-limits) | optional: a limit in effect, per domain, channel or output |
| 0x13 | [LINK_STATS](Return-Channel-Lifetime-Pages#0x13-link_stats) | the measured pulse widths of an ingress, for the line profile |
| 0x14-0xFD | later pages | (0x86 is the update's status answer) |

A board answers a page it doesn't have with PAGE 0xFF (UNSUPPORTED), and 0xFE (BUSY) when it can't build it now (try
again later). All values are big-endian; ages are u24 seconds with 0xFFFFFF = none since power-up; counters wrap.

## More

- [Timing](Return-Channel-Timing): the window, the rates and the slot pitch, the burst.
- [Status and identity pages](Return-Channel-Pages): STATUS, OUTPUTS, ACKS, ERRORS, IDENTITY (the firmware features),
  FW_UPDATE, DESCRIPTOR.
- [Power and energy pages](Return-Channel-Power-Pages): CALIBRATION, CAL_TEST, POWER, SUPPLY, HEALTH, ENERGY, LIMITS.
- [Lifetime and diagnostics pages](Return-Channel-Lifetime-Pages): LIFETIME, DIAG, LINK_STATS.
- [LIFE_SYNC](Lifetime-Sync): the hub's lifetime counters and its ledger.
- [Digital ports](Return-Channel-Digital-Ports): the Diff-Power-UR-Digital-M on a pixel port, polled behind a
  marker; the hub's back-off.
- [A host's checklist](Return-Channel-Host): which page carries what for Home Assistant; receiving and decoding answers.
