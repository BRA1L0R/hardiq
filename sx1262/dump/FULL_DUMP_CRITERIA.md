# From validated test entry to a verified complete dump

> Acceptance criteria and hypothetical procedure, not authorization to operate
> hardware. No complete dump has been obtained. See [current status](STATUS.md).

This is the extraction/verification procedure to use **if** serial test entry
is established. It is not a report of a successful dump.

## Entry gate

Validated serial entry requires the same instructions that pass the PRAM positive
controls to produce two independent three-byte RAM signatures through serial
injection. The surrounding bytes must remain unchanged, and a NOP-only control
must leave the initial buffer untouched. GPIO response patterns alone do not
satisfy this gate.

The 24/32-bit experiment records input word order and alignment explicitly.
For a native 22-bit LSB-first shifter, leading padding means putting the word
at bit position `width-22` in a wider LSB-first frame. Low-aligned framing tests
a different possible wide-word bridge. These cases must not be conflated.

## Calibrate all opcode bits before reading unknown ROM

Before accepting a ROM decoder, write a known calibration pattern to unused
PRAM through the already verified ordinary programming interface and verify its
SPI readback. A suitable 64-word calibration assigns the word index `0..63` to
the six high bits and an asymmetric, independently varying pattern to the low
16 bits. One specified operand pattern is `a55a XOR (index × 0101)`.

This exercises all six opcode bits and asymmetric operand bits. For example,
logical program address `8600` corresponds to SPI PRAM address `9800`.
The pattern is data for a ROM-mode readout and must not be executed as code.

Use the validated test interface to enter the core's documented ROM-dump mode
and read these known program words. The CoolRISC manual describes setting PC
with an injected JUMP, then injecting PMD #1, then alternating shift and execute
cycles. Initial pipeline/readout latency must be measured, not assumed.

Determine output pin, clock-sample phase, bit order, polarity, word alignment,
and initial word offset by matching **all 64 full 22-bit calibration words**.
If two interpretations give different opcode bits while matching only operand
bits, the decoder is not established. Preserve the raw GPIO trace and every
transmitted vector.

## Read the unknown instruction space

After calibration, reset and re-enter the validated interface. The intended
starting point is ROM program address zero. Capture the entire 16-bit program
address space, including enough leading/trailing frames to cover the measured
pipeline delay. This checks for additional banks or aliases rather than
assuming the existing 8,192-word data window proves total ROM size.

The core manual states that instructions shifted in during ROM mode are
ignored, except that a PMD #0 encountered in program memory exits that mode.
The capture must detect unexpected mode exit, wrap, missing words, and changes
of framing. An uninitialized PRAM region is not original ROM firmware.

Repeat the ROM acquisition independently after a hardware reset, preferably
with a different safe test-clock period. The recovered ROM words, including
every opcode bit, must agree word-for-word.

## Acceptance conditions

### Execution-comparison evidence is state-dependent

Reset/standby and a verified PRAM reload do not establish initialized data RAM.
At PCs `00ac`, `00b0`, `00b4`, default-state ROM-only repetitions produced
multiple register signatures without any candidate requests. Separately seeding
RAM `009b` made ROM and selected candidate `04` repeatably agree across five
values; this explains a measured state dependence, not the missing opcode bits.

For any indirect comparison, preserve the default failures and label all seeded
states separately. First/last matching references are insufficient to establish
reference invariance. Later contradictory measurements must restrict aggregate
acceptance without overwriting the original trials; stable later references
cannot erase an earlier failure. Matching one selected candidate is not a full
candidate sweep and does not distinguish aliases.

### Complete-dump requirements

- Full-word decoder passes the known PRAM pattern, including all opcode bits.
- Every recovered ROM operand matches the independently verified 16-bit window
  where that window applies.
- Independently acquired opcode planes agree; no opcode is guessed from
  disassembly, supplied from the public patch, or filled with constant padding.
  Any indirect recovery method must uniquely distinguish the actual bit pattern
  through hardware measurements, including possible instruction aliases; an
  unresolved equivalence class is not a recovered word.
- The recovered opcode plane has consistent CPU semantics. In particular, a
  zero-filled or constant-filled high plane is not rescued by operand matching.
  Reset-vector/control-flow and known HALT/MOVE patterns are useful independent
  checks; they must never be used to manufacture missing bits.
- Program-address coverage, aliasing, unmapped reads and PRAM are explicitly
  recorded. A partial successful prefix is not a complete dump.
- Raw captures, decoder parameters, word-addressed files, hashes, repeatability
  results and final radio cleanup are saved.

Only then can `complete_microcode_dump_verified` be set to true. Successful
PRAM code execution, a matching RAM marker, or a wider file with padded zeros
does not by itself meet the user's objective.
