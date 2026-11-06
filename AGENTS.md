# Agent guide

## Scope

Maintain a generic, chip-focused knowledgebase for **SX1276** and **SX1262**.
Every project file must be Markdown. Git's internal metadata is not project content.

- Describe the chips through their registers, operating modes, native pins,
  instruction formats, measured behavior and limitations.
- Call the RF test source **SDR**. Omit manufacturer/model names, serial numbers,
  network addresses, test platforms, external controller models and their pin maps.
- Do not add executable code, demos, build instructions, flashing commands,
  installation guides, application configuration or host transport protocols.
- Register sequences and instruction encodings may be documented as research
  facts, not runnable examples. Prefer prose, formulas and tables.
- This task authorizes documentation only, not hardware access or RF transmission.

## Where to look

| Topic | Document |
| --- | --- |
| Results by chip | [README.md](README.md), [SX1276](sx1276/README.md), [SX1262](sx1262/README.md) |
| What counts as proof | [METHODOLOGY.md](METHODOLOGY.md) |
| Source scope and historical precedence | [PROVENANCE.md](PROVENANCE.md) |
| Paired I/Q versus real ADC data | [SIGNAL_INTERPRETATION.md](SIGNAL_INTERPRETATION.md) |
| TX DAC scope, PLL architecture and feasible control paths | [TX_ARCHITECTURE.md](TX_ARCHITECTURE.md) |
| SX1276 native TX divider input and corrected startup | [TX.md](sx1276/TX.md) |
| SX1262 documented TX architecture and unverified raw interface | [TX.md](sx1262/TX.md) |
| SX1276 SPI side effects, calibration, banking and sweeps | [INVESTIGATION.md](sx1276/INVESTIGATION.md) |
| SX1276 pin encoding and acquisition limitations | [CAPTURE.md](sx1276/CAPTURE.md) |
| SX1276 additional DIO and CLKOUT controls | [DIO_REVISIT.md](sx1276/DIO_REVISIT.md) |
| SX1262 real ADC, gain, IF and image folding | [ADC_AND_IQ.md](sx1262/ADC_AND_IQ.md) |
| SX1262 routing searches and negative controls | [EXPERIMENTS.md](sx1262/EXPERIMENTS.md) |
| SX1262 code windows and verified instruction edits | [MICROCODE.md](sx1262/MICROCODE.md) |
| ROM recovery status and acceptance qualification | [dump/STATUS.md](sx1262/dump/STATUS.md) |
| ROM comparators and execution comparisons | [dump/ROM_PATCH.md](sx1262/dump/ROM_PATCH.md) |
| Full-dump acceptance conditions | [dump/FULL_DUMP_CRITERIA.md](sx1262/dump/FULL_DUMP_CRITERIA.md) |
| Reset, volatile state and historical cleanup | [RESTORATION.md](sx1262/RESTORATION.md) |
| Register lookup | [SX1276](sx1276/REGISTERS.md), [SX1262](sx1262/REGISTERS.md) |
| Evidence and references | [SX1276](sx1276/EVIDENCE.md), [SX1262](sx1262/EVIDENCE.md), [SX1262 sources](sx1262/SOURCES.md) |
| Unknowns and superseded claims | [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) |

## Evidence rules

Distinguish observed, documented, inferred, unresolved, failed and superseded claims.
Preserve operating mode, register page, acquisition assumptions, RF controls and
negative results. Do not generalize a measurement from one specimen to every chip.

SX1276 paired one-bit output is not established lossless native ADC capture.
SX1262's two ADC bits encode **one real channel**, not physical I and Q.
Related-chip documentation is not proof of a target chip's pin assignment or rate.

SX1276's native TX divider words are not Cartesian I/Q. Early FSK FPGA-mode
RF-absence results without established PA startup do not exclude that input.
The absence of a documented TX I/Q DAC pair is not proof that no DAC circuitry
exists anywhere, or that every hidden mode has been excluded.

A singleton execution-equivalence set is not a directly read opcode. Never fill
missing ROM bits with guesses, public patch bytes or padding. Reset does not prove
data RAM initialization or PRAM erasure. Contradictory diagnostics restrict accepted
coverage; later successful controls do not erase earlier failures.

Keep READMEs, register indexes, evidence summaries and open questions consistent.
Check local links after edits. Keep historical incomplete cleanup explicitly
unverified, without turning a measurement-system interruption into a chip failure.
