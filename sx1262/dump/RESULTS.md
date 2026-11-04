# Complete microcode dump: previous checkpoint, not completed

> Historical clean checkpoint. A later measurement interruption left cleanup for the latest
> batch is **unverified**. See [STATUS.md](STATUS.md#current-state). Artifact paths
> refer to original `sx1262/dump/`, not files bundled in this knowledgebase.

**Previous checkpoint.** The earlier conclusion that external documentation was
required was not established by the evidence. Later controls tested 24/32-bit
virtual-enable framing in both bit orders with known RAM-store validation.
Latest recorded findings are tracked in [STATUS.md](STATUS.md).

**No verified full-instruction ROM dump was obtained.** The available dump
still contains 8,192 lower-16-bit instruction fragments. The opcode bits needed
for the expected CoolRISC-compatible 22-bit format remain unobserved. Public
patch words and inferred opcodes were not substituted for chip-read ROM data.

## What is verified

The final check, `evidence/verified_checkpoint_1/verification.json`, records:

| Check | Result |
| --- | --- |
| ROM operand bytes | 16,384 |
| Words | 8,192 |
| Verified bits per word | 16 |
| Matches original operand dump | Yes |
| Complete microcode verified | No |

Operand SHA-256:
`586994aae7341c63ac6eebd46086f753990d9a2c8ac90d63f4139f7e53759ed5`.

Eight independently enabled SPI maps matched this operand window. CPU-executed
copies of four ROM prefixes also matched it. No wider view appeared in the
sampled CPU-only memory regions.

The final restoration check records:

| Check | Result |
| --- | --- |
| PRAM | 8,192 bytes cleared and read back as all zero |
| Version | `SX1261 V2D 2D02` |
| Status | `a2`, mode 2, standby RC |
| Errors | `0000` |
| `0610` | `00` |
| `0580..0587` | `00 00 00 00 00 00 00 1f` |

This checkpoint completed at **2026-11-04 18:10:59 UTC** with no experiment left
running at that time. It predates the later interrupted acquisition and does not
establish chip state after that interruption.

## Principal negative controls

- All tested ordinary and alternate command/address formats returned the
  operand-only view, unrelated data, or status. `5d` aliases the usual `1d`
  read command; it does not increase word width.
- The 3,136-case combined control test returned packet type `01` in every case,
  showing normal CPU command processing. Its ROM prefixes were exactly split
  between the known disabled placeholder and enabled operand window.
- 2,816 combined serial/test-control cases produced no complete injected
  marker sequence. External pin matrices, reset straps, internally biased
  pads, and internal GPIO test sequences likewise did not establish test entry.
- The normal-XOSC liveness test had zero valid CPU-stop candidates. Early
  apparent candidates from a 10 MHz short getter were rejected by direct RAM
  reads and 5 MHz rechecks.
- A 210-format alternate-SPI probe could not read a known RAM signature after
  changing the candidate SPI-control bit.
- A PRAM routine sampled all 16 debug selectors immediately after addressed
  ROM reads. It did not expose a ROM-dependent opcode bus in the observed GPIO
  bits. A separate 64-case latch check found no varying digital-register latch
  after reads of different ROM words.
- Executing `PMD #1` from normal PRAM code did not activate dump mode. The core
  manual states that ROM-dump mode is entered through its **test interface**.
- SPI reads remain functional while a PRAM routine spins, and the spin blocks
  a CPU-serviced command without resetting a volatile version marker. This is
  a useful access primitive, but it did not provide missing opcode bits.

These results constrain the tested settings. They do not prove that every
possible undocumented software path is impossible.

## Unresolved test-entry mechanism

The available CoolRISC manual describes `TestEn`, `TestShift`, `TestIn`,
`TestOut`, and the test clock, but does not describe **how Semtech connected or
enabled those signals inside the SX1262**. No tested SPI/register/pad sequence
activated a validated full-word test interface on the tested chip.

SX1262-specific factory/debug documentation would help, but its absence does
not establish that remaining software experiments cannot succeed. No need for
physical intervention has been demonstrated. The low-16-bit file must not be
presented as the requested full microcode.

## External evidence identifiers

- [STATUS.md](STATUS.md): detailed chip findings and controls.
- `evidence/`: raw responses, traces, exact injected PRAM images, logs and
  per-batch cleanup records.
- `evidence/verified_checkpoint_1/rom_operands_16bit.bin`: final verified partial
  readout, explicitly named by its width.
- `SHA256SUMS`: checksums for this dump investigation's retained files.

These artifact identifiers refer to original external records. No binaries,
firmware, code or acquisition tooling are included in this knowledgebase.
