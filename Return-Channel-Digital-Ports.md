Boards covered: [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Return channel: digital ports

A pixel port with a Diff-Power-UR-Digital-M (board id 3; its descriptor's LINK has MARKER): the hub reaches
the receiver over the strip's own data line, and the strip never sees it. One receiver per port.

Part of the [Return channel](Return-Channel): [timing](Return-Channel-Timing) · [pages: status and
identity](Return-Channel-Pages) · [pages: power and energy](Return-Channel-Power-Pages) · [pages: lifetime and
diagnostics](Return-Channel-Lifetime-Pages) · [LIFE_SYNC](Lifetime-Sync) · [digital ports](Return-Channel-Digital-Ports)
· [a host's checklist](Return-Channel-Host).

**Constants:** `ULTRA_DP_*`, `ULTRA_LINK_MARKER`. **Helpers:** `ultra_dp_window_us`; the sender's `ultra_dport.h`.

## Frames behind a marker

The hub sends ordinary Ultra frames, each behind a **marker**, in a latch gap it stretches: the RW frame with a POLL,
IDENTIFY (7: the [planned power-off notice](Host-Behaviour#a-planned-power-off-standby)), CONFIG, an update's UPD
frames. Every frame holds one slot (N = 1) and the header: 320 bits, 400 µs at 800 kHz (an UPD frame 384 bits).

```
pixels ... last edge | LOW >= 500 us | marker HIGH 15-40 us | LOW 5-20 us | Ultra frame | LOW ...
a frame without RW:                                                          ... | LOW >= 500 us | pixels
an RW frame (t_end = its last falling edge):
  hub:      releases the line by t_end + 150 us (at the latest t_end + 250 us)
  receiver: once the line has been released >= 20 us and by t_end + 900 us: the line HIGH, the lead byte, the
            32-byte answer at the POLL's rate
  hub:      listens until SYNC + 31 bytes or t_end + W_D, then retakes the line (LOW); pixels >= 20 us later
```

| Constant (`ULTRA_DP_*`) | Value | |
|---|---|---|
| QUIET_US | 500 µs | the line LOW before a marker, after the last pixel edge (more if the descriptor asks for it) |
| MARK_MIN_US, MARK_MAX_US | 15-40 µs | the marker's HIGH (the hub sends 20 µs) |
| GAP_MIN_US, GAP_MAX_US | 5-20 µs | the LOW between the marker and the frame (the hub sends 10 µs) |
| AFTER_US | 500 µs | the LOW after a frame without RW, before pixels |
| RELEASE_MAX_US | 250 µs | an RW frame: the hub's release starts by t_end + this (it aims at `ULTRA_RW_RELEASE_US`, 150 µs) |
| RELEASED_US | 20 µs | the receiver drives only after the line was released this long |
| RETAKE_US | 20 µs | pixels this long after the hub retakes the line |
| POWERUP_MS | 1,000 ms | no marker this long after a port's power-up or the start of its stream |
| UPD_LOW_MS | 50 ms | an update: the line LOW this long after the ANNOUNCE's window |
| TRIES, RETRY_S | 3, 60 s | the back-off (below) |

**W_D** (`ultra_dp_window_us(rate)`) = 900 µs + the slot pitch: 1,400 / 1,735 / 2,405 µs at 1 M / 500 k / 250 kbaud.

- **Why a marker:** Ultra frames use WS28xx-like pulses and their header is a trailer, so a receiver can't tell a
  frame from pixel data until it ends. Pixel data never holds a HIGH of 15 µs. The receiver's delay line zeroes
  everything from the marker to the hub's retake before it reaches the strip.
- **Why 500 µs before the marker:** a receiver that is still passing the data straight through (after a start on a
  stream with short resets) switches to its delay line in that gap.
- **The window is keyed to the release, not to a fixed slot:** the hub's line driver can't be released at an exact
  moment (Wi-Fi on an ESP32: 5 µs typical, spikes of 50-150 µs). There is no turnaround check: the release is the
  check, and RFLAGS CONTENTION is never set. A release that starts after t_end + 250 µs is taken as the end of a frame
  without RW: no answer, the hub retries.
- **The cost:** a poll stretches one latch by about 2.4 ms at most at 1 Mbaud. One page per receiver per second is
  about 0.25 % of the line time. The strip only sees a longer latch: WS28xx datasheets give minimum resets, no maximum.
- **Never pixels during a window:** the hub holds the next frame until it has the answer or W_D has passed.

## The hub's rules

1. Poll only ports configured for a Diff-Power-UR-Digital-M; never probe other ports.
2. Keep the gaps above: 500 µs LOW before every marker, 500 µs LOW after a frame without RW, pixels 20 µs after the
   retake.
3. After powering a port up (a standby wake) or starting its stream: no marker for 1 s.
4. The first poll after a port's power-up goes right before the first pixel frame, so a dead receiver's garbage is
   overwritten within ~2 ms.
5. **The back-off** (decided 2026-10-15), for a receiver that stops answering:
   - 3 polls in quick succession (within 1-2 s, one per window at the normal spacing);
   - none answered: 3 more polls 60 s later, the same way;
   - none answered: no more polls on that port, and Home Assistant shows the receiver "not answering". The state is
     kept per port across the hub's restarts (a reboot, an OTA, a crash never starts polling again by itself) and
     across the hub's automatic standby cycles of the port;
   - what clears it (user intervention): the receiver's "retry" button in Home Assistant, a configuration change of
     the port (receiver type, enable), or a power cycle of the port the user commands (not the automatic standby).
     Each starts the sequence again;
   - one answer in between resets the sequence.
6. **Updates on a digital port:** every UPD frame behind a marker, with the 500 µs LOW before each. The line stays LOW
   after the ANNOUNCE for the whole entry bound (at least 50 ms: the receiver's bootloader starts), and no pixels until
   the session ends.
   Then pixels resume; the first poll's gap switches the restarted receiver to its delay line.

**Why the back-off:** a receiver whose MCU is dead while its 3.3 V is up, or a receiver without the delay line on a
port configured for one, passes every poll to the strip as pixel data: the first ~13 pixels show the frame's bytes for
one frame. No encoding of the poll avoids that. The back-off bounds it to **6 one-frame glitches per incident**, then
none until the user intervenes.

## The receiver's side

How the Diff-Power-UR-Digital-M's firmware does this (the delay line, the window state machine, its
the PIXEL page 0x10): the firmware's design note and wiki. Its IDENTITY, features and pages: [status and identity
pages](Return-Channel-Pages#0x04-identity). What the receiver can do with the strip itself (effects, its settings, page 0x11):
[Local pixel effects](Pixel-Effects).
