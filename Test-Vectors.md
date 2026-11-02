Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power Ultra Receiver Analog-Medium (Diff-Power-UR-Analog-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Test vectors

The repository's [`test-vectors/`](https://github.com/intermittech/quinled-ultra-protocol/tree/main/test-vectors)
holds the shared fixtures for wire 3, generated from the reference headers:

- **`vectors.json`** (and `vectors.md`, `shared_vectors.h`): 181 binary encode / decode fixtures: name, kind, bytes.
- **`local_vectors.json`:** 9 envelopes for local UART / SPI / I2C links, with start offsets anchored to the packet's
  acceptance.
- **`host_vectors.json`:** the power and setup JSON cases.
- **`golden_traces.json`** (and `.h`): 36 profile / clock / start cases, each as a normal and an update waveform: the
  exact HIGH / LOW ticks, the final-edge TIME and the reset for all four profiles at 9.6, 40 and 80 MHz, including the
  timestamp wrap.
- **`vectors_timing.json`:** the profile and return-window arithmetic, the path budgets and the port limits.

## What's covered

| Group | Vectors |
|---|---|
| Headers | normal; RW |
| Slots | SET (TARGET 19 and 239, every flag combination), LIGHT_DEF with a base channel, LIGHT_OPT, SCENE (both selectors), IDENTIFY (every value), CONFIG (channel, domain, input, board pages, pixel output, source), PIXEL_FX (whole output, segments), PIXEL_DATA (begin, chunks, commit, abort), NOP and the training NOPs (55 / AA / 00 / FF), the retired opcodes 03 / 04 / 0A (to be ignored) |
| POLLs and answers | STATUS, OUTPUTS and ACKS in several banks, CALIBRATION (PWM and pixel), CAL_TEST, HEALTH, DIAG (parts 0-2), POWER, LIFETIME, IDENTITY (parts 0-2, every feature word), DESCRIPTOR parts, LIMITS, LINK_STATS (widths and context), PIXEL, PIXEL_FX segment groups, UNSUPPORTED |
| Descriptors | synthetic boards (2, 7, 10 and 20 channels, one and two pixel outputs, a local link, unknown and extended records) with their target, boot info and IDENTITY parts. They test the formats, never real ratings |
| Updates | ANNOUNCE halves, DATA, END, ABORT, PING (session and idle), SELECT, the status poll and its answers, the COMMITTED acknowledgement, FW_UPDATE confirmed |

## Using them

1. Build the same inputs with your implementation; each vector's entry lists them.
2. Compare the bytes with `vectors.json`, and your waveform with `golden_traces.json`.
3. For a receiver, decode the vectors: the valid ones must pass, the reserved opcodes must change nothing.
4. For a host with the return channel, take the answer vectors apart (`ultra_answer_check`, then the page's fields).

Run them from the repository root:

```
python -m pip install jsonschema
python test-vectors/check_vectors.py
python test-vectors/check_timing.py
python test-vectors/check_rules.py --mutants
python sender/test/run_tests.py
```

`check_rules.py` guards the recorded design limits (the per-port-type board limits, the Dig2Analog-Plus-5ch pin table,
the path budgets, the update timing). Regenerating is explicit (`python test-vectors/gen_vectors.py`) and is followed
by the independent checks.
