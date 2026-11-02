Boards covered: [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Return channel: a host's checklist

Which page carries what for Home Assistant, and what a controller needs to receive answers.

Part of the [Return channel](Return-Channel): [timing](Return-Channel-Timing) · [pages: status and
identity](Return-Channel-Pages) · [pages: power and energy](Return-Channel-Power-Pages) · [pages: lifetime and
diagnostics](Return-Channel-Lifetime-Pages) · [LIFE_SYNC](Lifetime-Sync) · [digital ports](Return-Channel-Digital-Ports)
· [a host's checklist](Return-Channel-Host).

## Home Assistant: which page carries what

For a hub that shows each receiver in Home Assistant (the QuinLED ESPHome component's telemetry). Fast means STATUS
every 2-5 s; slow means every 30-60 s.

| Entity | Page, offset | Notes |
|---|---|---|
| Power (W) | STATUS 13 × STATUS 17 | bus voltage × bus current (the input power, bus side) |
| Input current | STATUS 17 | mA, ~100 ms average, bus side |
| Bus voltage | STATUS 13 | × 10 mV |
| MCU temperature | STATUS 9 | int16 0.1 °C; a trend value (±20 °C per chip) |
| Status | STATUS 8 | bits 0 / 3 limiting, bits 4-7 the reason (above); "no answer": the hub's own |
| Problem | STATUS 8, HEALTH 0 | the hub's rule: a reason 1-3, 6, 7, 8 or a HEALTH flag 0x02 / 0x04 / 0x10 / 0x20 |
| Energy (lifetime, Wh) | ENERGY 4 | `total_increasing`; since power-up: ENERGY 0 (mWh) |
| LED supply at the output | ENERGY 15 | × 10 mV (slow) |
| Input current peak | ENERGY 17 | since the last ENERGY answer (slow) |
| Supply impedance | ENERGY 19 | mΩ (slow) |
| Uptime | STATUS 4 | s |
| Standby | the hub's own | the port asleep: "Standby", never a problem; the hub counts the cycles. LIFETIME's power-ups include standby wakes, and a cycle with nothing worth storing isn't written |
| Last reset | STATUS 7; DIAG 0, 0-6; DIAG 1, 6-7 | this start's cause; the breadcrumbs of the run before; the last abnormal reset (watchdog / exception) with that run's uptime |
| Last trip | DIAG 1, 0-2; POWER 11 / 16 / 19 | cause and current, at which lit hours (time ago across power cycles: LIFETIME 3 minus that); this power-up: POWER's age, cause and current |
| Last dip | DIAG 1, 3-5; SUPPLY | depth, length, current (kept across power cycles, without a time); this power-up: SUPPLY's log with ages |
| Lit hours, power-ups, trips, dips | LIFETIME 3, 6, 9 / 11, 13 | `total_increasing`; with [LIFE_SYNC](Lifetime-Sync), the hub's ledger (never lower) |
| Lifetime record held | DIAG 0, 20 bit 7 | a diagnostic, not a problem: the record's write allowance is used up, so LIFETIME stops counting runs shorter than 3 h until a long run (slow) |
| Firmware | STATUS 0 (or IDENTITY part 0, 12) | |
| Board, revision, features, what it has | IDENTITY part 0 (board id 17, PCB revision 18, descriptor length and CRC 20-23), part 1 (the features), part 2 (the target); the [DESCRIPTOR](Return-Channel-Pages#0x0f-descriptor) | read them at the start and when UID16 changes; cache the descriptor by its CRC |
| Calibration suggested / too hot | HEALTH 0 flags 0x10 / 0x20 | |
| Light's estimated power (2-5 lights) | OUTPUTS 10-19 × STATUS 13 | each channel's share of the bus current, five channels per bank |
| Link: missed polls, answer index, UID | the hub's own; UID16 in every answer, IDENTITY part 0, 0-11 | |
| Not answering (a digital port) | the hub's own | the [back-off](Return-Channel-Digital-Ports#the-hubs-rules) gave up: no polls on that port until the user intervenes (a "retry" button, a change of the port's configuration, a power cycle the user commands) |

## The hub (guidance)

What a controller needs to receive answers. This is not normative beyond the rules above. It is how the firmware's
tests model a hub.

**The line:**

- Hold the line LOW for at least 60 µs from t0 (a receiver that closes a frame by its LOW run, the Diff-Power-UR-Digital-M
  alone on a normal line, needs it), release segment 0 within 150 µs of t0 (aim: 80 µs) and stay off until the next
  frame (`ultra_rw_next_us`).
- Feed the receiver into a UART RX at the POLL's rate, 8N1. The line idles LOW between bursts, so the UART sees breaks
  and 0x00 bytes with framing errors, junk bytes from the turnaround checks (920-982 µs plus the hop delays), and a
  0xFF before each SYNC.

**Decoding:**

1. Discard bytes until a SYNC (0xA5) without a framing error. A 0xA5 inside an answer's DATA is not a start: after a
   SYNC, take the whole answer.
2. Take 32 bytes. Drop the answer on a framing error in any of them, or when the CRC fails (`ultra_answer_check`).
3. Match it: INDEX (byte 2 >> 4) and SEQ (byte 3) against this window's POLLs, PAGE (or BUSY / UNSUPPORTED), and UID16
   against the board at that position. Discard late answers from an older window.
4. Reset the parser between windows.

**Missing answers and retries:**

- Retry a missing or BUSY answer in a later window with a new SEQ, with a bounded back-off.
- A missing answer doesn't mean the boards behind it are gone: one board that doesn't take part silences everything
  behind it for that window.
- A board that never answers (no return channel) cuts off everything behind it: stop polling past it.
- On a new UID16 at a position: read IDENTITY, and drop that position's cached pages, pending acknowledges and
  confirmations.

**Values:** STATUS's and SUPPLY's voltages are in 10 mV; currents in mA (saturating); temperatures int16 0.1 °C with 0x8000 =
none; health deviations int8 with −128 = n/a; energy mWh since power-up and Wh lifetime; ages u24 s with 0xFFFFFF =
none; counters wrap (take differences modulo their width).

**Suggested polling:**

| Page | When |
|---|---|
| STATUS | every 2-5 s |
| POWER | every ~5 s, and soon after RFLAGS EVENT or a STATUS power bit |
| SUPPLY | when its count changed (POWER latch 0x08), and every 30-60 s |
| ENERGY, HEALTH | every 30-60 s (ENERGY's input current peak covers the time between) |
| LIFETIME, DIAG parts 0 / 1 | every few minutes, and DIAG after a STATUS reset cause other than power-up |
| IDENTITY (parts 0-2), DESCRIPTOR | at the start, and when UID16 changes |
| FW_UPDATE | after a firmware update, to confirm it |
| LINK_STATS | on a Diff-Power port, for its [profile](Physical-Layer#choosing-the-profile): once a second while training, then now and then |
| CALIBRATION | about 1 s after a calibration test, and every few minutes |
| CAL_TEST parts 0 / 1 | on demand |
| OUTPUTS, ACKS, ERRORS | on demand (optional pages) |

Polling never changes the outputs: no page triggers IDENTIFY, a calibration or a setting.

**Test before shipping a hub:** eight receivers; uniform and wrong R / rate / index plans; every missing intermediate
position; malformed, truncated, late and duplicate answers; SEQ and counter wraps; a board restarting or changing
position; refused optional pages; acknowledge races; the parser's recovery from breaks and from 0xA5 in DATA; commands
waiting behind the longest window.
