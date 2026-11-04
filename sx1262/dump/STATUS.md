# Full-microcode recovery: current evidence

> Latest recorded research status at the knowledgebase snapshot, not a live
> hardware check or new authorization. `evidence/` identifies external research
> records, not bundled files or tools. See
> [provenance](../../PROVENANCE.md).

The investigated objective was to **dump complete SX1262 microcode**. This is
separate from the earlier I/Q investigation. No complete instruction dump has
been obtained. Missing bits
must not be filled using guesses or public patch bytes.

## Verified baseline

- Target chip: SX1262; observed version string `SX1261 V2D 2D02`.
- Existing ROM operand dump: `../evidence/code_access_1/4000.bin`, 16,384 bytes,
  SHA-256 `586994aae7341c63ac6eebd46086f753990d9a2c8ac90d63f4139f7e53759ed5`.
- SPI `0610=10` exposes `4000..7fff`, interpreted as 8,192 low-16-bit program
  words. The compatible CPU instruction format is 22 bits, so six opcode bits
  per word remain unobserved. A future raw full-word read should preserve all
  transport bits rather than assume away any extra implementation bits.
- PRAM at SPI `8000..9fff` accepts 2,048 four-byte big-endian words. Known public
  and modified programs execute; program PC for word `i` is `8000+i`.
- No radio TX command or I/Q stimulus is used by this investigation. Known
  RF-test opcodes D1/D2 and CAD C5 were excluded from extended command probing.

## Chip-access evidence

Identifiers below refer to external evidence groups. Completed batches include
stock-ROM/standby checks; the last interrupted batch has unverified cleanup.

| Evidence | Result |
| --- | --- |
| `access_controls_1` | All 32 low-five-bit values of `0610`; only bit 4 affected the observed ROM window |
| `control_masks_1` | Writable-field observations at `0600..0613`; no wider ROM readout |
| `memory_modes_1` | Eight enabled 64 KiB maps with all values of `0600`; same operand ROM window |
| `read_opcodes_1` | Commands `10..3f` at two ROM addresses; no full-word result |
| `digital_controls_1` | Reset-isolated writes across `0500..061f`; control masks and SPI-framing changes recorded |
| `register_test_port_1` | 84 candidate data/trigger combinations around `0605..060f`; no readonly-output response |
| `debug_port_1`, `debug_port_start_1` | Candidate `05c0` block with multiple strobes and instruction patterns; no test-interface result |
| `serial_test_1` | 88 pin-mux/width/polarity/order cases; no injected-accumulator sequence |
| `serial_ctrl_5d4` | 88 serial-format cases; `05d4` affects SPI framing, not a demonstrated CPU-test entry |
| `format_modes_1` | SPI/control/base-address variants; no wider ROM memory view |
| `test_pin_matrix_1`, `test_pin_matrix_2`, `test_pin_matrix_busy` | 240 cases each with direction-controlled external DIO1/BUSY and SPI pads; no complete marker sequence |
| `reset_straps_1` | 64 reset-level/pull/serial cases; no observed test entry |
| `bridge_test_matrix_1` | 2,816 combined digital-control/mux cases; zero complete injected-marker matches |
| `gpio_loopback_1`, `gpio_pulls_1` | Internal pad output/pull behavior characterized; see below |
| `gpio_test_pulls_1` | 1,056 internal GPIO-test cases; driven inputs followed all requests, but no complete marker sequence |
| `virtual_enable_matrix_1` | 2,160 mixed external serial-pin cases with DIO4/DIO5 biased internally; no marker or RAM-store match |
| `instruction_port_1` | 128 candidate write-only instruction-port cases; RAM remained at the initial A5 pattern |
| `internal_memory_1` | CPU-internal copies agree with the operand ROM view; sampled other regions did not expose high opcode bits |
| `pmd_probe_1` | Executing PMD #1 from ordinary RAM code did not skip the enclosed store; standalone PMD did not activate ROM-dump mode |
| `running_core_1`, `cpu_execution_check_1` | SPI memory reads work while a PRAM routine spins; a CPU-serviced command then stops being processed |
| `cpu_reset_controls_1` | `0600`/`0610` values did not restore a host-written Z version marker; no CPU-reset mechanism established there |
| `extended_reads_1` | Selected C0..D8 responses, excluding known RF commands and D9; no full-word readout |
| `read_command_space_1` | 378 low-command/address cases; 5D aliases 1D, both still return only the operand stream |
| `test_entry_liveness_rc`, `liveness_recheck_1` | Short getter anomalies were not valid CPU-stop evidence; direct RAM and slower SPI resolved them |
| `test_entry_liveness_xosc` | 512 cases with normal 1.8 V TCXO/XOSC, 5 MHz SPI and direct RAM checks; zero valid CPU-stop candidates |
| `digital_gap_1` | 96 reset-isolated tests across `0620..067f`; no writable fields or changed ROM view |
| `combo_liveness_1` | 3,136 combined controls; CPU processed every packet-type command, with no new ROM view |
| `direct_spi_formats_1` | 210 candidate alternate framings; no known-RAM signature match |
| `rom_debug_bus_1` | 16 selectors sampled during PRAM-driven ROM reads; no observed opcode bus |
| `rom_read_latches_1` | Eight modes × eight ROM words; no digital-register latch varied with ROM word |
| `verified_checkpoint_1` | Original operand dump reverified; experimental PRAM cleared; stock ROM and standby restored |
| `program_plane_map_1` | Three six-bit PRAM calibration planes × eight `0600` modes × two full 64 KiB maps; full pattern found only in ordinary PRAM, with unchanged ROM operands |

### Important positive controls and corrections

`cpu_execution_check_1` distinguishes three states using a host-written version
marker Z, a RAM marker, and SetPacketType:

| State | Packet-type command result | Other observations |
| --- | --- | --- |
| Normal | `00→01` | Version marker Z survives |
| `0610=10` | `00→01` | Version marker Z survives |
| PRAM spin | `00→00` | Version marker Z survives; RAM marker becomes `55` |

Thus `0610=10` does **not** by itself stop normal CPU command processing. SPI
reads can still access RAM while the PRAM spin prevents a CPU-serviced command
from completing. The retained Z marker rules out a normal reset/reboot as the
explanation of that result.

The first liveness matrix used a 10 MHz SPI clock and short GetPacketType reads.
It logged 103 apparent candidates, but they returned unexpected bytes rather
than a reliable unchanged type. Rechecking direct RAM `00c0` found type `01`;
at 5 MHz the short getters also became stable. Do not treat those 103 rows as
CPU-test entry. Future liveness checks use **5 MHz and direct RAM `00c0`**.

### Internal GPIO observations

GPIO output/input registers are `0581`/`0586`; output disable is `0580`, input
enable `0583`, pull-up/down `0584`/`0585`. These names remain based on the
related-chip references and observed behavior.

- Selector `0587=0e` allows tested output bits 0,1,2,4,5 to follow `0581`.
- With outputs disabled, weak pulls reliably drive input bits 0,1,4,5.
- Bit 2 did not reach high under the tested weak-pull conditions; external loading
  was not isolated, so this is not established as an intrinsic chip limitation.
- Bits 4/5 can be biased internally. Their exact test-interface roles have not
  been identified.
- Digital drive of bit 3 was not characterized by these GPIO searches.
  XOSC liveness controls instead used the configured external reference clock.

## Current state

**Latest acquisition incomplete:** communication was lost during PC `00fa` in
`persistent_prefix_reset_batch_00e0_00ff_state0_1`. Cleanup could not be verified;
there is no cleanup record for that batch. Earlier clean checkpoints do not
establish the chip state after this interruption. Qualified master coverage
remains through `00df` (208 accepted comparisons, 16 unresolved PCs). The
interruption is not classified as a radio non-capture or permanent chip fault.

The low-aligned and high-aligned framing sweeps each completed 8,640 cases with
zero injected stores or verification errors. Together they cover 17,280 distinct
24/32-bit framing cases. Neither alignment produced the required independently
validated RAM-store signatures.

A different path now works: ROM address comparators redirect execution to four
PRAM vectors while preserving registers. Controlled single-instruction captures,
CALLS links, PUSH/POP/RET, bounded stack draining and a persistent HALT mailbox
are verified. Details and evidence are in [ROM_PATCH.md](ROM_PATCH.md).
`patch_state_probe_1` used unsuitable low snapshot addresses; use the corrected
`0080` snapshot in `patch_state_probe_2`.

The completed exhaustive execution comparisons include:

| Evidence | PC / initial state | Observed result |
| --- | --- | --- |
| `opcode_prefix_pc0006` | `0006`, state 0, reset-isolated slow harness | Sole match `0e`; ROM reference repeatable |
| `persistent_prefix_pc0006_state0_2` | `0006`, state 0, persistent harness | Sole match `0e`; all 64 captured; one PRAM load; ROM reference repeatable |
| `persistent_prefix_pc0006_state1_1` | `0006`, independent state 1 | Sole match `0e`; all 64 captured; ROM reference repeatable |
| `persistent_prefix_pc0008_state0_1` | `0008`, state 0 | Sole match `0e`; all 64 captured; ROM reference repeatable |
| `persistent_prefix_pc1cb3_state0_1` | `1cb3`, state 0 | 21 matching candidates remain; proposed `0c` is rejected; no unique prefix |
| `persistent_prefix_reset_pc0006_state0_1` | `0006`, state 0, reset/reload per trial | All 66 established primary signatures reproduced; all 66 post-ROM controls captured identically |

The fast and slow PC `0006` state-0 ROM and `prefix0e` snapshots have identical
scratch and equal registers after normalizing only the layout-specific capture
IP and the deliberate stack-empty difference. The normalization and byte-level
differences are recorded in `persistent_prefix_pc0006_state0_2/comparison.json`.
This validates the persistent harness for these controls; it does not turn other
PC-sensitive or aliased candidate sets into recovered opcode bits.

`persistent_prefix_pc0006_state0_1` failed its initial ROM reference because the
mailbox loaded the low target byte twice. It and diagnostics 1--7 are retained
troubleshooting history, not opcode evidence. `persistent_prefix_diagnostic_8`
verified the independent-pointer correction and a valid ROM capture. The corrected
harness reads `0404` and `0405` with separately initialized pointers. All final
batches restored stock `2D02` and standby and include cleanup records, source,
PRAM image, labels, raw trials, console log and hashes.

`persistent_prefix_pc0006_state0_3` validated one contiguous snapshot read
against the earlier five-read acquisition. All 66 execution
signatures and the program hash matched; I/O timing snapshots were not identical.
This repeat was an acquisition control, not new opcode coverage.

### Sequential coverage is historical, not reset-isolated proof

The original persistent batch reloaded once per PC and then executed its 64
candidates sequentially. Its state-0 coverage includes every PC in `0000..003f`,
but those sets were not accepted to the new standard until the reset-isolated
revalidation below. State-1 intersections remain historical. A reset and verified
PRAM reload are required before **every trial**; repeatable first/last ROM
references alone do not establish state independence.

The historical `0000..001f` sweep reported 14 PCs with one observed candidate and
18 ambiguous PCs. Its evidence is split across
`persistent_prefix_batch_reset_0000_000f_state0_1`,
`persistent_prefix_batch_0010_001f_state0_1` and the separate PC `0006`/`0008`
runs. The 18 ambiguous PCs plus PC `1cb3` were also retested with independent
state 1 in `persistent_prefix_batch_ambiguous_0000_001f_state1_1`. None became
unique after intersection; only `0004`, `000a`, `000c` and `0019` narrowed. These
remain historical execution-set intersections, not accepted reset-isolated
results or proof against aliases and PC sensitivity.

The historical `0020..003f` evidence is in
`persistent_prefix_batch_0020_003f_state0_1` and
`persistent_prefix_batch_0034_003f_state0_1`. It preserves candidate non-captures
at `0024/prefix01`, `0037/prefix01`, and `003e..003f/prefix0b`; an empty observed
set at `0032`; and a default-state ROM non-capture at `0033`. The separate
`persistent_prefix_wake_pc0033_state0_2` event/I/O setup captured the ROM and 23
matching candidates, but is a distinct state and cannot replace or erase the
default-state non-capture. The event setup also left `0032` empty. Exact
historical sets are retained in `persistent_prefix_state0_0000_003f_coverage.json`.

The first 14-PC batch used the original word-at-a-time loader after reset. The
verified bulk loader completed later loads without fallback. Bulk writes are
accepted only after complete readback; the original loader remains the fallback.
Reset is never assumed to preserve PRAM.

### Reset/reload-per-trial validation and coverage through `00df`

The reset-isolated method resets, enters standby and performs a verified PRAM
reload before every ROM reference and candidate, with 5 MHz SPI. Every captured primary trial is
followed by a separate fresh ROM request to diagnose persistent effects. A
non-capture causes controlled reload and remains unresolved. Normally this is 66
verified loads per PC, about 16 seconds per PC, with no word-loader fallback.

At control PC `0006`, `persistent_prefix_reset_pc0006_state0_1` reproduced all 66
established primary execution signatures. All 66 post-trial ROM controls captured
with the fresh-ROM signature. This validates the runner at that control PC, not
state independence at every other PC. Indeed, reset isolation removed sequential
candidate `04` at `005e`, despite its previously repeatable ROM references and no
detected post-ROM change.

#### Reset-isolated `0000..003f`

`persistent_prefix_reset_state0_0000_003f_coverage.json` consolidates the two
hardware runs and the preserved `0033` abort. Its source manifests, raw trials,
PRAM images and companion SHA-256 are verified. Of the 64 PCs, **59 comparisons
are accepted**: 30 have one observed candidate, 28 are ambiguous, and `0032`
retains an accepted but unexplained empty set. The historical `0024/prefix01`
non-capture did not repeat; PC `0024` is now accepted with sole observed
candidate `0e`.

Five PCs remain unaccepted:

- `002b` has nonrepeatable reset-isolated ROM controls despite complete candidate
  captures. First/last primary signatures differ only at marker `0402: 01→00`;
  post-ROM signatures repeat, and the final primary's following ROM request
  returns to `55aa01`. No candidate is identified as the cause. Its observed set
  is not accepted.
- `0033` reproduced the initial default-state ROM non-capture and has no default
  candidate set. The separate event/I/O state's 23 candidates remain distinct.
- `0037/prefix01`, `003e/prefix0b` and `003f/prefix0b` repeated their historical
  primary non-captures. Their partial observed sets are not accepted unique
  results.

Reset isolation removed exactly candidate `04`, with no additions, at `000e`,
`001c`, `001e`, `002a`, `0038`, `003e` and `003f`. The first, second and fourth
now have sole observed candidate `0c`; `003e` and `003f` retain only partial,
unaccepted `0c` sets. Exact old/new sets are in the coverage report and
[ROM_PATCH.md](ROM_PATCH.md). Captured post-ROM changes were also observed at
`001d/prefix16,prefix1b`, `0023/prefix14` and `0031/prefix39`. These outcomes
are marker-only (`0402: 01→00`), with unchanged registers and scratch. They
remain execution-signature evidence, not direct opcode reads. Earlier state-1
intersections remain historical and do not resolve aliases or PC sensitivity.

#### Reset-isolated `0040..007f`

The consolidated report is
`persistent_prefix_reset_state0_0040_007f_coverage.json`; its companion SHA-256
file and generator verify all source manifests, raw-trial links, result files and
PRAM hashes. Of the 64 PCs, **60 comparisons are accepted** as complete,
reset-isolated execution-signature evidence:

- 23 PCs have one observed candidate and 30 remain ambiguous. These are not
  direct opcode reads; the report lists every PC and candidate set.
- Accepted empty observed sets remain unresolved at `0046`, `0053`, `005f`,
  `0066`, `0075`, `0077` and `007e`.
- `0041`, `0043`, `005c` and `005d` are unaccepted because of incomplete candidate
  sets. Two independent reset-isolated runs repeated exactly these six primary
  non-captures: `0041/prefix0b`, `0043/prefix00,prefix0b`,
  `005c/prefix00,prefix01`, and `005d/prefix01`. They were not converted into
  matches or mismatches. In particular, the partial singleton `0e` observations
  at `0041`, `0043` and `005d` are not accepted unique results.
- `0060..007f` has 32 accepted comparisons, with no non-captures or failed ROM
  references. Its raw evidence is `persistent_prefix_reset_batch_0060_007f_state0_1`.

Reset isolation changed four historical sequential sets. PCs `004b` and `0052`
now include `04..07,18..1f`; PC `005b` has sole observed candidate `04` rather
than the provisional sequential empty set; and `005e` no longer includes `04`.
At `004b`, `0052` and `005b`, isolated `prefix00` and `prefix01` each altered a
following ROM signature while isolated `prefix04` did not. This identifies
sequential contamination behind the failed references. Reset-isolated sets
supersede the unaccepted sequential sets only as execution-signature evidence.

Captured post-ROM signature changes also remain separately preserved at `0053`
and at `0064`, `0066`, `0073`, `0074`, `0076` and `007b`, in addition to the
three contamination cases above. Their exact candidate labels and bytes are in
the raw trials and consolidated report. Empty candidate sets and observed
post-ROM effects remain unresolved even when the comparison controls pass.

The first `0040..005f` reset run completed PC `0040` and retained all 66 raw PC
`0041` trials before a `NoneType` derivation error. The runner and verifier were
corrected to list only **captured** post-ROM signatures that differ from the
fresh-ROM control. Original raw trials and derived files are preserved alongside
correction records; candidate sets and acceptance flags were not changed. The
standard verifier writes its report and hashes before its expected nonzero exit
for the four unaccepted non-capture PCs.

#### Reset-isolated `0080..009f`

`persistent_prefix_reset_batch_0080_009f_state0_1` completed all 32 PCs with
complete captures and repeatable ROM references. Its 2,112 PRAM loads passed
readback with zero word-loader fallbacks, and stock cleanup passed. Console,
source, raw trials, images, verifier report and all 144 manifest entries verify.
`persistent_prefix_reset_state0_0080_009f_coverage.json` records:

- Nine singleton observed sets: `0083`, `0084`, `008b`, `008c`, `0095`, `0096`,
  `009f` have `03`; `008e` and `0090` have `0e`.
- Twenty ambiguous sets and three unexplained empty sets: `0086`, `008f`, `009a`.
- Captured post-ROM differences at `0085/prefix00,prefix01` (registers only)
  and `0096/prefix1f` (marker `0402: 01→00` only). Scratch is unchanged.
  Exact bytes and separate I/O differences are archived in
  `persistent_prefix_reset_controls_0080_009f_1/analysis.json`.

#### Reset-isolated `00a0..00bf`

`persistent_prefix_reset_batch_00a0_00bf_state0_1` completed 32 sweeps. Thirty
passed the sweep's capture and first/last-ROM checks: 13 singleton observed
sets, 13 ambiguous sets and four empty sets (`00a3`, `00a4`, `00b0`, `00bd`).
`00ac` is unaccepted because both primary and post-ROM first/last signatures
differ at register snapshot `008f: 28→68`; its provisional singleton `04` is
not accepted. `00b5/prefix0b` did not capture (`a5a5a5`), and its recovery load
is preserved. All 2,113 loads passed readback without fallback; cleanup and all
144 manifest entries verify.

`persistent_prefix_reset_controls_00a0_00bf_1/analysis.json` retains 108 captured
post-ROM differences across seven PCs: `00a1` (2), `00aa` (2), `00ac` (54),
`00ae` (2), `00b0` (21), `00b4` (26), `00ba` (1). All are register-only except
`00ba/prefix24`, which is marker-only; scratch is unchanged. Counts at `00ac`,
`00b0`, `00b4` are differences from one reference, not proof of candidate-caused
effects. These three PCs share operand `af64`; the completed ROM-only diagnostic
below demonstrates reference variability without candidate requests. Sweep-only
acceptance at `00b0` and `00b4` is superseded by qualified unresolved status.

The sweep-only master `persistent_prefix_reset_state0_0000_00bf_coverage.json`
verifies all 192 PCs and their evidence links: 181 accepted comparisons under
the sweep checks, 75 unique observed sets, 91 ambiguous sets and 15 empty sets.
Eleven PCs remain unaccepted: eight with candidate non-captures, `002b` and
`00ac` with nonrepeatable ROM controls, and `0033`
with its default ROM non-capture. `complete_microcode_dump_verified` remains
false throughout.

The qualified checkpoint through `00bf` is
`persistent_prefix_reset_state0_0000_00bf_qualified_coverage.json`: **179 accepted
comparisons**, 74 singleton observed sets, 91 ambiguous sets and 14 empty sets.
There are **13 unresolved PCs**, including `00b0` and `00b4`, whose sweep-only
empty and singleton classifications are no longer accepted. Original sweep
files, candidate observations, hashes and acceptance flags remain unchanged;
qualification can only restrict acceptance, never rehabilitate a failed sweep.
`persistent_prefix_qualification_review_1` archives the qualifier, three passing
offline regression tests, the prior derived report and an independent check of
all 160 seeded trials. The qualifier permits an older diagnostic to restrict
extended coverage only when the selected sweep image, raw hashes, candidate
observations and labels still match its original baseline.

#### Reset-isolated `00c0..00df`

`persistent_prefix_reset_batch_00c0_00df_state0_1` completed 32 sweeps: 30 passed
the sweep checks (14 singleton observed sets, 15 ambiguous sets, one empty set
at `00d8`). All 2,113 PRAM loads passed without fallback, stock cleanup passed,
and all 144 manifest entries verify.

- `00c9`: first/last primary markers differ `55aa00→55aa01`; registers and
  scratch match, and first/last post-ROM signatures repeat. Its provisional
  candidate set remains unaccepted.
- `00cd`: all 64 primary candidates captured, but `prefix00.post_rom` did not
  (`a5a5a5`). The primary captured with `55aa00`, and the missing post-ROM
  request received a verified recovery load. Its observed set is empty but
  **unaccepted**, distinct from the accepted unexplained empty set at `00d8`.
- Captured reference-relative post-ROM changes: 24 register-only trials at
  `00c7`, marker-only `00cd/prefix3e`, and marker-only `00d8/prefix2e`. All
  scratch bytes match. Exact labels, signature and I/O differences are in
  `persistent_prefix_reset_controls_00c0_00df_1/analysis.json`.

The current qualified report is
`persistent_prefix_reset_state0_0000_00df_qualified_coverage.json`: **208 accepted
comparisons across 224 PCs**, comprising 87 singleton observed sets, 106
ambiguous sets and 15 empty sets, with **16 unresolved PCs**. Qualification
excludes `00b0`, `00b4`, `00c7` despite their original passing sweep controls.
The sweep-only aggregate (211 accepted comparisons) is preserved separately.

Exact control-byte differences are independently reproduced in
`persistent_prefix_reset_controls_0000_007f_1/analysis.json`, generated by
the independent control analysis. It retains the `002b` anomaly,
all 20 captured candidate-associated post-ROM changes across 13 PCs, and
separate I/O differences, without changing source acceptance decisions.

### Calibrated program-plane mapping

`program_plane_map_1` loaded three nonexecuted, 2,048-word PRAM patterns with
identical asymmetric operands and different permutations of all six high bits.
Each mode/seed began with reset, standby and fully verified PRAM loading; all
loads used bulk writes without fallback. With `0610=10`, eight `0600` modes
were each read as two full 64 KiB maps for every seed: 24 cases / 48 maps.

Every paired map was byte-identical. The 64-word full calibration pattern
matched only at ordinary PRAM address `8000`; no packed three-byte or contiguous
prefix-byte pattern was found. All 48 ROM operand windows retained the baseline
SHA-256. Outside ordinary PRAM, 401–446 bytes per mode differed across seeds,
all below `0500`. Those differences are confounded by the separate resets and
are not evidence of opcode dependence or a ROM readout. An overstrong initial
derived label was corrected; original reports, masks, verifier and manifest are
preserved in `derivation_original/`, with a correction record. Raw maps did not
change. All 126 final manifest entries verify.

Cleanup explicitly cleared and readback-verified all PRAM, restored `0610=00`,
stock `2D02`, status `162` and errors `0000`. This closes the tested mapping
hypothesis without establishing calibrated full-word ROM access.

### ROM-only variability and separately seeded RAM states

`persistent_rom_repeat_state0_1` completed 32 reset-isolated ROM-only
primary/post-ROM pairs at `0006`, `002b`, `0096`, `00ac`, `00b0`, `00b4`, using
byte-identical images and labels from the default-state coverage sources. All
192 primary requests and 192 following ROM requests captured; all 192 PRAM
loads passed without fallback. Stock cleanup and 31 manifest entries verify.

- `0006`, `002b`, `0096`: one full execution signature each. Stable diagnostic
  results do not erase `002b`'s earlier failed ROM control or explain marker
  differences observed in other runs.
- `00ac`, `00b0`, `00b4`: four primary signatures and four post-ROM signatures
  at each PC despite no interleaved candidate requests. Within every trial the
  primary/post signatures matched. Differences involved accumulator/flag
  snapshot bytes, not markers. Thus a difference from one post-ROM reference
  cannot by itself be assigned to the preceding candidate.

`persistent_ram_009b_state_profiles_1` then tested the explicit hypothesis that
these `af64` operands depend on RAM `009b`. Five values (`00`, `28`, `6c`, `a5`,
`ff`) were host-written and readback-verified after every reset/reload, using
unchanged program images. At each value, ROM and selected candidate `04` at
`00ac`, `00b0`, `00b4` were tested in four independent repetitions each. All
eight full signatures matched within each PC/value state, and the captured
accumulator equaled the seeded byte. RAM readback after execution was unchanged.
The `0006`/candidate `0e` control remained independent of the seeded byte.

All 160 selected trials captured, all 160 loads passed without fallback, and
stock cleanup plus 25 manifest entries verify. These are explicitly **different
initial RAM states**, not complete candidate sweeps or direct opcode reads.
They establish the measured byte dependence but neither restore default-state
acceptance nor uniquely identify high opcode bits.

The qualification analysis recomputes default-state diagnostic groups and
restricts coverage at `00b0`, `00b4`; it does not import the seeded
states as replacements.

`persistent_rom_repeat_state0_2` completed 32 default-state ROM-only pairs at
`0006`, `00c5`, `00c7`, `00c9`, `00cd`, `00d8`, with 192 verified loads, no
fallbacks, all 384 captures successful, stock cleanup and 31 manifested files.
All except `00c7` had one primary and one post-ROM signature. Stable repetitions
do not rehabilitate `00c9` or `00cd`'s original failed sweep controls.

At `00c7`, primary groups had 14 and 18 trials (captured `008b/008f/0090`
bytes `00/00/00` or `04/04/04`); post-ROM groups had 23 and nine trials
(`04/04/04` or `01/01/01`). Eighteen within-trial pairs differed. Markers and
scratch remained unchanged. This excludes its provisional singleton `04` in
qualified coverage, without attributing the earlier post-ROM differences to
specific candidates. It does not establish which underlying I/O mechanism
caused the variation.

### Interrupted `00e0..00ff` batch: transport failure, cleanup unverified

Communication was lost while requesting the post-ROM control after
`00fa/prefix0a`. The console contains a captured primary line, but no complete
JSONL row for that trial. No outcome is reconstructed from the missing row,
and a transport error is not classified as a radio non-capture.

The offline transport-abort reviewer preserves and recomputes 26 completed PCs
(`00e0..00f9`) and 11 fully logged `00fa` trials through `prefix09`. Twenty-five
completed PCs passed sweep checks; `00f0` failed ROM repeatability. The passing
empty observation at `00e6` and all singleton/ambiguous observations remain raw
partial-batch evidence, not additions to the current qualified master.

`transport_abort_verification.json` records 1,727 verified loads in fully logged
rows, zero fallbacks, `aborted_pc_matching_prefixes=null`, and
`stock_cleanup_verified=false`. This is a lower bound on actual loads, not an
accounting claim for the interrupted trial. All 124 archived files verify,
including console, source, images, raw trials and the absent-device observation.
The original error is retained; no synthetic `cleanup.json` was created.

After reconnection, first verify cleanup in a separate recovery directory.
Retain this aborted run unchanged, independently rerun `00fa..00ff`, and test
the new variable references before qualifying any additional comparisons.

Every completed batch restored stock `2D02`, status `162` and errors `0000`, with
console logs, source copies and hashes retained. The previous clean checkpoint,
`evidence/verified_checkpoint_1/verification.json`, remains historical evidence
of matching operands and stock cleanup; PRAM contents must not be assumed zero
after a reset. The complete-dump flag remains **false**: aliases, additional
initial states, non-returning instructions, I/O effects and full address-space
coverage remain unresolved. Microcode-based I/Q extraction is not accepted, and
the earlier I/Q investigation remains closed.

## Measurement boundaries

GPIO observations distinguish internal pad-control behavior from externally
driven inputs. Radio outputs must not be interpreted as inputs while still being
actively driven; repurposed BUSY also cannot serve as ordinary command gating.
Digital output bit 3 was excluded from the characterized drive set.

Known returning and spinning PRAM routines validated ROM/test access primitives,
not I/Q acquisition or a full instruction decoder. Acquisition code, firmware and
measurement-system configuration are intentionally outside this knowledgebase.

The full goal is **not met** by these partial dumps, test traces, or the public
patch. A successful result must include hardware-read full instruction words,
repeatability checks, coverage/size evidence, and preserved raw data/hashes.
