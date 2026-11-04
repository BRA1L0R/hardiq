# Verified ROM-patch and single-instruction capture primitives

> Detailed archived findings. Evidence paths refer to original `sx1262/dump/`.
> "Verified" here describes the recorded experiments, not a new run. Latest
> transport/cleanup warning is in [STATUS.md](STATUS.md#current-state).

This is a new, hardware-verified access path. It does not yet constitute a full
microcode dump or a direct readout of the missing opcode plane.

## Patch address registers

The following behavior is observed on the attached `SX1261 V2D 2D02` radio:

| Slot | ROM address comparator | Enable bit in `0610` | Execution destination |
| --- | --- | --- | --- |
| 0 | `0608..0609` | 0 | program PC `8000` |
| 1 | `060a..060b` | 1 | program PC `8001` |
| 2 | `060c..060d` | 2 | program PC `8002` |
| 3 | `060e..060f` | 3 | program PC `8003` |

Comparator addresses are **big-endian, uncomplemented program-word PCs**.
They are not SPI byte addresses. `0610` bit 4 independently permits the
previously observed program-memory data access.

`patch_address_probe_1` tested 61 configurations. Six activated a marker:
PCs `1cb2`, `1cb3`, `1cb4`, each with enable `0f` or `1f`. Disabled, complemented,
little-endian, byte-addressed and low-eleven-bit alternatives did not trigger.
Every vector was directed to verified PRAM code that writes `55 aa 33` into a
guarded RAM buffer and spins. D9 was used only in the separate positive control,
not to trigger the comparator trials.

## State preservation and actual destination PC

`patch_state_probe_2` establishes that all four slots preserve all 16 controlled
registers, including `IP=beef`, when their vector jumps to the snapshot routine.
Flags are retained as raw SFLAG output rather than assuming flag conventions.

`patch_link_probe_1` replaces the vector jumps with CALLS. The captured return
pointers are `8001`, `8002`, `8003`, `8004` for slots 0..3. Thus execution really
moves to the corresponding PRAM PC; the injected instruction is not executed
at the original ROM PC. PC-sensitive instruction comparisons must account for
this distinction.

Writing `0605..0606=8100` did not relocate the observed vector or PRAM path:
`patch_base_probe_1` still recorded `IP=8001` and the same physical PRAM capture
routine. Do not assume that field is a programmable patch-vector base.

Testing `0600=0..7` with actual comparator hits, with and without `0610` bit 4,
did not change the observed destination or expose a full-word latch in the
sampled CPU register block (`patch_control_modes_1`).

## Snapshot memory selection matters

The low address space is not uniformly writable RAM. The original snapshot at
`0040..0050` lost bytes at `0047..0049`. Both CPU and host writes to those bytes
read back zero in the tested cases. A corrected snapshot at `0080..0090`
preserves all controlled registers.

Some low addresses alias peripheral registers: writes to `0580` and `0583`
also change the reads at `0010` and `0013`, respectively. Read patterns expose
other compact I/O aliases. Do not use `0000..007f` as generic scratch RAM or
assume writes there have no hardware effects.

## Single-instruction measurements

The capture harness runs from PRAM. It initializes registers, enables patch
slots for the ROM fall-through address, the possible direct branch target,
and an IRQ guard, then jumps to one ROM instruction. The next trap snapshots
the state and remains in PRAM until hardware reset. SPI memory reads continue
to work while the CPU is stopped in that loop.

`single_step_probe_1` compared five ROM locations with explicit PRAM encodings:

- PC `0000`, operand `fff9`: same measured branch/state result as `33fff9` for
  the tested initial state. This alone does not distinguish every conditional
  branch encoding.
- PC `0006`, operand `a7fc`: same measured result as `0ea7fc`.
- PC `0008`, operand `a181`: same measured result as `0ea181`.
- PC `1cb3`, operand `bcee`: **different** from the proposed `0cbcee` OR encoding.
  That tempting disassembly guess is rejected by the hardware result.
- PC `1fc0`, operand `0000`: same measured register/memory result as `000000`,
  including RAM byte `00ff` changing from `00` to `ff`.

These are comparisons, not a fully recovered opcode list. A complete recovery
must uniquely distinguish all competing high-bit encodings and account for
PC-sensitive behavior, aliases, I/O side effects and non-returning instructions.

## Exhaustive execution comparisons

A reset-isolated experiment completed the PC `0006` comparison against
**all 64 possible high-six-bit values** for operand `a7fc`. Controlled scratch
memory is initialized inside the PRAM routine, after entry, so candidate memory
reads do not accidentally equal the immediate value. The ROM reference was
captured before and after the sweep and was repeatable. Only prefix `0e` matched
in that initial state. This remains an execution result, not a direct bit read.

`stack_control_probe_1` independently verifies PUSH/POP and RET and demonstrates
bounded stack draining without issuing another POP after the empty flag appears.
`halt_mailbox_probe_3` verifies a persistent PRAM routine that releases BUSY,
sleeps, wakes on a command and updates RAM. These primitives are combined in the
persistent comparison method:

- Every request drains the hardware stack, pushes one `capture2` sentinel and
  initializes all controlled registers and 576 scratch bytes at `00c0..02ff`.
- The mailbox target is `0404..0405`, the commit flag is `0406`, and the capture
  marker is `0400..0402`. The host clears the output, writes the target, then
  commits only after those writes are visible.
- The idle loop uses the verified `0581=00`, `0944=02`, `0e2a03`, `0bdfff`
  handshake, then restores `0944=03` and BUSY after wake. DIO3 digital output
  remains disabled through `0580` bit 3.
- All 64 candidate stubs are preloaded. A non-capture causes a controlled reset
  and PRAM reload rather than being treated as a match or converted to an opcode.
- The execution signature contains the 17-byte register/SFLAG snapshot, three
  marker bytes and all 576 scratch bytes. I/O bytes are also preserved.

The mailbox target requires independently initialized pointers for `0404` and
`0405`: the tested offset and post-increment loads both returned the low target
byte twice. `persistent_prefix_pc0006_state0_1` and diagnostics 1--7 retain the
failed dispatch evidence and must not be interpreted as candidate non-captures.
`persistent_prefix_diagnostic_8` verifies the corrected dispatch and ROM capture.

### Completed persistent runs

| Evidence | Result |
| --- | --- |
| `persistent_prefix_pc0006_state0_2` | Sole match `0e`; 64/64 captures; repeatable ROM references; one PRAM load; 4.716 s |
| `persistent_prefix_pc0006_state1_1` | Sole match `0e` with independent registers; 64/64 captures; repeatable ROM references |
| `persistent_prefix_pc0008_state0_1` | Sole match `0e`; 64/64 captures; repeatable ROM references |
| `persistent_prefix_pc1cb3_state0_1` | Candidate set `{00,01,03,08,09,0a,0b,24,25,26,27,2c,2d,2e,2f,34,35,36,37,3d,3f}`; `0c` rejected; unresolved |

For PC `0006` state 0, fast ROM and `prefix0e` captures equal the slow snapshots
in scratch and in every register except capture IP and SFLAG bit 4. IP differs
because the two PRAM layouts use different `capture2` addresses (`841a` versus
`8644`). The slow capture has the empty-stack bit set; the persistent capture
has it clear because the deliberately pushed sentinel is still present when
the ROM fall-through patch or explicit candidate branch enters capture0. After
normalizing exactly those fields, both pairs match. See
`persistent_prefix_pc0006_state0_2/comparison.json`.

Every final persistent run saved its source, PRAM image, labels, trials, hashes,
elapsed time, PRAM-load count, console log and stock-ROM/standby cleanup. No run
sets `complete_microcode_dump_verified`; a unique match in one or two states
still does not by itself exclude every alias or PC-sensitive behavior.

### Batch coverage and acquisition controls

`persistent_prefix_pc0006_state0_3` replaced five reads with one contiguous
snapshot. Against `persistent_prefix_pc0006_state0_2`, all 66 execution
signatures and the program hash matched. I/O snapshots differed and remain
separate from the execution signature. The saved `verification.json` records
this as an acquisition validation, not additional opcode coverage.

The historical sequential method resets once per PC and then executes candidates
sequentially. It records raw trials and the PRAM image and verifies complete
PRAM readback after every bulk load. A
mismatch invokes the original verified word-at-a-time loader. The first 14-PC
batch used full word loads; later sequential loads passed bulk readback without
fallback. Independent verification recomputes candidate sets,
ROM-reference equality, non-captures and PRAM hashes and verifies cleanup.

The sequential state-0 sweeps cover `0000..003f`, and state 1 was measured for
18 historically ambiguous PCs in `0000..001f` plus PC `1cb3`. No state
intersection became unique. State 1 removed only prefix `31` at PC `0004`,
prefixes `18,19` at PCs `000a` and `000c`, and prefixes `18,19` at PC `0019`.
These sets are retained in `state_intersection.json` and
`persistent_prefix_state0_0000_003f_coverage.json`, but are **historical**: every
primary candidate must be confirmed with reset/reload isolation before use.
Narrowing by execution equivalence is not a direct opcode read and does not
resolve aliases or PC sensitivity.

The historical sweep also preserves candidate non-captures at
`0024/prefix01`, `0037/prefix01` and `003e..003f/prefix0b`, an empty set at
`0032`, and default-state ROM non-capture at `0033`.
`persistent_prefix_wake_pc0033_state0_2` used the distinct event/I/O setup
`0581=00`, `0944=02` and event clear before register restoration; it captured the
ROM and 23 matching candidates. This does not replace or explain away the
default-state non-capture. The same setup left `0032` empty.

### Reset isolation for every primary trial

The reset-isolated method performs reset, standby and a complete verified PRAM
reload before every ROM reference and candidate, with 5 MHz SPI. A captured primary request is
followed by a separate ROM request, whose result is diagnostic and never used as
the candidate signature. Non-captures cause immediate controlled reload and
remain unresolved. The normal 66 loads per PC take about 16 seconds; bulk
readback is mandatory and the original word loader remains the fallback.

The PC `0006` control in `persistent_prefix_reset_pc0006_state0_1` reproduced all
66 established primary signatures, and all 66 post-ROM controls captured with the
fresh-ROM signature. This validates the acquisition mechanics at that PC only.
Reset isolation later removed candidate `04` at `005e` despite previously
repeatable sequential ROM references and no detected post-ROM change. Thus ROM
repeatability alone is not evidence of trial-state independence.

#### Reset-isolated `0000..003f`

`persistent_prefix_reset_state0_0000_003f_coverage.json` verifies 59 accepted
comparisons: 30 singleton observed sets, 28 ambiguous sets and the unexplained
empty set at `0032`. The two source runs preserve all completed trials and the
initial default-ROM non-capture at `0033`, including its verified recovery load.
PC `0033` has `matching_prefixes=null`; it is not an empty candidate set.

Five PCs remain unaccepted: `002b` has nonrepeatable ROM controls despite complete
captures; `0033` has no captured default reference; and `0037/prefix01`,
`003e/prefix0b`, `003f/prefix0b` repeated their historical primary non-captures.
The historical `0024/prefix01` non-capture did not repeat under reset isolation;
its complete comparison now has sole observed candidate `0e`.

Every changed observed set lost exactly `04`, with no additions:

| PC | Historical sequential set | Reset-isolated observed set | Accepted comparison |
| --- | --- | --- | --- |
| `000e`, `001c`, `002a` | `04,0c` | `0c` | yes |
| `001e` | `00,01,03,04,08..0b,24..27,2c..2f,34..37,3d,3f` | `00,01,03,08..0b,24..27,2c..2f,34..37,3d,3f` | yes |
| `0038` | `00,01,03,04,08..0c,24..27,2c..2f,34..37,3d,3f` | `00,01,03,08..0c,24..27,2c..2f,34..37,3d,3f` | yes |
| `003e`, `003f` | `04,0c` | partial `0c` | no: `prefix0b` non-capture |

For the removed `04` matches at `000e`, `001c`, `001e`, `002a`, the last two
register-snapshot bytes changed respectively from `00c0→dc8c`, `00c0→de8e`,
`5a0a→0202`, `00c0→dc8c` between sequential and isolated execution. Marker and
scratch were unchanged. Earlier `prefix00..03` primary signatures were unchanged,
and none of these PCs had a flagged isolated post-ROM change. This establishes
sequence dependence of the old matches, but does not identify its originating
candidate.

Captured post-ROM differences at `001d/prefix16,prefix1b`, `0023/prefix14` and
`0031/prefix39` are all marker-only: `0402: 01→00` (`55aa01→55aa00`), with
registers and scratch unchanged. Separate I/O snapshots were unchanged at `001d`
and `0023`; at `0031` they changed at `0011: 01→00` and `001c: 03→02`. These are
associations with isolated trials, not decoded mechanisms. Earlier state-1
intersections remain historical; these state-0 comparisons do not establish
direct opcode bits.

At `002b`, first/last primary ROM registers, scratch and I/O matched, but marker
`0402` changed `01→00`. First/last post-ROM signatures matched (`55aa01`), with
only the separate I/O snapshot changing at `0011: 01→00` and `001c: 03→02`.
Thus only `rom_primary_repeatable` failed; all captures succeeded, and no
candidate had a flagged post-ROM signature difference. The final primary's own
post-ROM request returned to `55aa01`. The raw evidence does not identify a
candidate causing this variability. The provisional set
`30,31,32,33,38,39,3c` remains unaccepted.

The repeated `0006` control matched all 66 primary and 66 post-ROM signatures
from `persistent_prefix_reset_pc0006_state0_1`, with the same PRAM hash. The
`0000..0033` partial batch verified 3,368 loads, including the `0033` recovery,
with zero word-loader fallbacks and stock cleanup. PC `0033`'s failed acquisition
also matched the historical default failure byte-for-byte.

#### Reset-isolated `0040..007f`

Consolidated reset-isolated state-0 coverage for `0040..007f` is in
`persistent_prefix_reset_state0_0040_007f_coverage.json`, with a companion hash.
The generator checks all input manifests, linked raw trials, result files and
PRAM hashes. The results are:

| Classification | PCs / count |
| --- | --- |
| Accepted, one observed candidate | 23 PCs; exact sets in the coverage report |
| Accepted, ambiguous | 30 PCs |
| Accepted, empty observed set | `0046`, `0053`, `005f`, `0066`, `0075`, `0077`, `007e` |
| Unaccepted, repeated primary non-captures | `0041`, `0043`, `005c`, `005d` |

There are 60 accepted comparisons. `0060..007f` contributes 32, all with complete
captures and repeatable ROM controls. Empty sets remain unresolved hardware
evidence, and a unique execution-equivalence candidate is not a direct opcode
read.

Two independent reset-isolated acquisitions repeated all six unresolved primary
non-captures: `0041/prefix0b`, `0043/prefix00,prefix0b`,
`005c/prefix00,prefix01`, and `005d/prefix01`. Both runs retained the same
observed candidate sets and ROM controls. The candidate sets remain incomplete
and unaccepted; non-captures are never treated as matches or mismatches.

Reset isolation changed four sequential sets:

| PC | Historical sequential set | Reset-isolated observed set |
| --- | --- | --- |
| `004b` | `06,07,18..1f` | `04..07,18..1f` |
| `0052` | `06,07,18..1f` | `04..07,18..1f` |
| `005b` | empty, with failed ROM reference | `04` |
| `005e` | included `04` | `04` removed |

At `004b`, `0052` and `005b`, isolated `prefix00` and `prefix01` each altered the
following ROM signature; isolated `prefix04` did not. The sequential candidate
sets were therefore contaminated by persistent state. Ten PCs have 16 captured
post-ROM trials whose execution signature differs from the fresh-ROM control:

| PC | Candidate labels | Changed signature component |
| --- | --- | --- |
| `004b` | `prefix00`, `prefix01` | registers |
| `0052` | `prefix00`, `prefix01` | registers |
| `0053` | `prefix15`, `prefix26` | marker only |
| `005b` | `prefix00`, `prefix01` | registers |
| `0064` | `prefix00`, `prefix01` | registers |
| `0066` | `prefix02` | marker only |
| `0073` | `prefix00`, `prefix01` | registers |
| `0074` | `prefix27` | marker only |
| `0076` | `prefix21` | marker only |
| `007b` | `prefix35` | marker only |

No scratch-signature change occurred in these trials. The originally derived
post-ROM-change labels at `0041`, `0043`, `005c` and `005d` were correction
errors involving missing captures, not observed state changes. All genuine
post-ROM observations and all empty sets require further interpretation rather
than being converted into opcode bits.

An aborted `0040..005f` runner retained PC `0040` and all 66 raw PC `0041` trials
before a `NoneType` derivation error. The corrected runner and offline verifier
exclude missing captures from the derived post-ROM-change list. Original results,
raw trials and correction records are preserved; the four affected candidate
sets and acceptance flags were not changed. Expected nonzero verifier exits for
unaccepted non-captures occur only after reports and hashes are written.

#### Reset-isolated `0080..009f`

`persistent_prefix_reset_batch_0080_009f_state0_1` completed 32 accepted
comparisons, with no non-captures or nonrepeatable ROM controls. All 2,112 PRAM
loads passed without fallback. The coverage report
`persistent_prefix_reset_state0_0080_009f_coverage.json` contains nine singleton
observed sets, 20 ambiguous sets and three unexplained empty sets at `0086`,
`008f`, `009a`.

The three candidate-associated post-ROM changes are:

| PC / candidate | Changed signature bytes | Separate I/O bytes |
| --- | --- | --- |
| `0085/prefix00` | registers `008b: 00→54`, `008f: 00→54`, `0090: 00→04` | `0011: 00→01` |
| `0085/prefix01` | registers `008b: 00→03`, `008f: 00→03`, `0090: 00→03` | `0011: 00→01` |
| `0096/prefix1f` | marker `0402: 01→00` | `0011: 00→01` |

Scratch is unchanged in all three; the first two markers are unchanged. Exact
control comparisons are hash-verified in
`persistent_prefix_reset_controls_0080_009f_1/analysis.json`.

The historical master `persistent_prefix_reset_state0_0000_009f_coverage.json` checks all
160 PC evidence links and source manifests. It records 151 accepted comparisons:
62 singleton observed sets, 78 ambiguous sets and 11 empty sets. Nine PCs are
unaccepted: `002b`, `0033`, `0037`, `003e`, `003f`, `0041`, `0043`, `005c`, `005d`.
The distinct default-ROM, candidate non-capture and nonrepeatable-control
statuses are retained.

#### Reset-isolated `00a0..00bf` and acceptance qualification

The 32 sweeps in `persistent_prefix_reset_batch_00a0_00bf_state0_1` initially
passed 30 comparisons: 13 singleton sets, 13 ambiguous sets and four empty sets
(`00a3`, `00a4`, `00b0`, `00bd`). PC `00ac` failed primary and post-ROM
repeatability at snapshot `008f: 28→68`; PC `00b5/prefix0b` did not capture and
received a verified recovery load. All 2,113 loads passed without fallback,
stock cleanup passed, and all 144 manifest entries verify.

The exact control analysis preserves 108 captured post-ROM differences:

| PC | Candidate labels / count | Signature components |
| --- | --- | --- |
| `00a1`, `00aa`, `00ae` | `prefix00`, `prefix01` each | registers only |
| `00ac` | 54 labels in raw analysis | registers only |
| `00b0` | 21 labels in raw analysis | registers only |
| `00b4` | 26 labels in raw analysis | registers only |
| `00ba` | `prefix24` | marker only |

Scratch is unchanged. `persistent_prefix_reset_controls_00a0_00bf_1/analysis.json`
contains every label, byte delta and separate I/O difference. These are
reference-relative differences, not proof that candidates caused them.

`persistent_rom_repeat_state0_1` repeated ROM-only primary/post-ROM pairs 32
times per PC with identical default-state images. Controls `0006`, `002b`,
`0096` each had one full signature; `00ac`, `00b0`, `00b4` each had four.
Every within-trial primary/post pair matched, and all 384 captures succeeded.
This demonstrates variability without candidate requests, despite the passing
first/last references at `00b0`, `00b4` in their sweeps.

The qualified `persistent_prefix_reset_state0_0000_00bf_qualified_coverage.json`
is the current acceptance view: 179 accepted comparisons, 74 singleton observed
sets, 91 ambiguous sets, 14 empty sets, 13 unresolved PCs. The sweep-only master
retains 181/75/91/15/11 respectively as historical sweep-check results. New
diagnostics restrict `00b0` and `00b4`; they never promote failed sweeps such as
`002b`. Original raw results and candidate sets are preserved.

#### RAM `009b` dependence: distinct controlled states

The three variable PCs share operand `af64`; candidate `04af64` accesses direct
byte `009b`, which the default harness does not initialize. In
`persistent_ram_009b_state_profiles_1`, host-written values `00`, `28`, `6c`,
`a5`, `ff` were readback-verified after reset/verified reload, without changing
the program images. For each PC/value, four ROM and four candidate `04` trials
had identical full execution signatures; accumulator `008f` equaled the seeded
byte and post-execution RAM remained unchanged. The `0006`/candidate `0e`
control was unaffected. All 160 trials captured and all loads/cleanup verified.

This supports the measured RAM-byte dependence, not a full-word decoder. These
seeded states do not replace default-state failures, establish complete
candidate sets or resolve instruction aliases. The 31-file ROM-only and 25-file
seeded-state manifests retain source, raw trials, images, console and cleanup.

#### Reset-isolated `00c0..00df`

`persistent_prefix_reset_batch_00c0_00df_state0_1` completed 30 passing sweep
comparisons, with 14 singleton observed sets, 15 ambiguous sets and an accepted
unexplained empty set at `00d8`. All 2,113 PRAM loads passed without fallback;
stock cleanup and all 144 manifest entries verify.

`00c9` failed first/last primary repeatability solely at marker `0402: 00→01`;
registers/scratch and first/last post-ROM signatures matched. `00cd` has a
complete primary candidate sweep with no matches, but a following ROM request
after captured `prefix00` did not capture (`a5a5a5`), requiring recovery reload.
That empty observation is unaccepted; it is not interchangeable with `00d8`'s
passing empty comparison, nor is it an incomplete primary candidate sweep.

Captured post-ROM differences from the fresh reference are preserved at:

| PC | Candidate labels | Signature components |
| --- | --- | --- |
| `00c7` | `00,02,0a,0b,10,12,13,1b,1c,1e,20,21,23,24,26,28,29,2a,2c,34,36,37,3a,3d` | registers only |
| `00cd` | `3e` | marker `0402: 01→00` |
| `00d8` | `2e` | marker `0402: 01→00` |

Labels above mean `prefixXX`. Scratch is unchanged in all 26 trials. Exact
bytes and separate I/O snapshots are in
`persistent_prefix_reset_controls_00c0_00df_1/analysis.json`.

`persistent_rom_repeat_state0_2` tested 32 ROM-only pairs at `0006`, `00c5`,
`00c7`, `00c9`, `00cd`, `00d8`. All 384 captures succeeded, all 192 loads passed
without fallback, and stock cleanup plus 31 manifest entries verify. The five
controls other than `00c7` each had a single primary/post-ROM signature, without
erasing previous sweep failures.

`00c7` primary signatures grouped 14/18 trials, with snapshot
`008b/008f/0090` values `00/00/00` and `04/04/04`. Post-ROM signatures grouped
23/nine trials, with values `04/04/04` and `01/01/01`. Eighteen pairs differed
within a trial; markers/scratch matched throughout. This demonstrates variation
without candidate requests, so its passing sweep singleton `04` is unaccepted
in qualified coverage. The mechanism remains unidentified.

The qualified checkpoint through `00df` has 208 accepted comparisons across
224 PCs: 87 singleton observed sets, 106 ambiguous sets, 15 empty sets and
16 unresolved PCs. Original sweep-only coverage has 211 passing comparisons;
the independently variable `00b0`, `00b4`, `00c7` are excluded by qualification.
Further contradictory diagnostic evidence must restrict this acceptance view.

#### Interrupted `00e0..00ff`: no cleanup claim

Communication was lost at `00fa` while requesting the post-ROM control
after `prefix0a`; the cleanup reset failed on the same lost transport. The
device path was absent when checked. There is no `cleanup.json` for this batch.

Independent review checked 26 completed
PCs (`00e0..00f9`) and 11 fully logged `00fa` trials through `prefix09`. Twenty-five
completed results passed their sweep checks; `00f0` failed ROM repeatability.
The aborted PC has no inferred candidate set. The console's unfinished-trial
line is preserved but not turned into a complete trial or radio non-capture.

The 124-file manifest includes `transport_abort_verification.json`, raw logs,
images, source, console and the device-presence observation. It records 1,727
verified loads in complete rows and explicitly unverified cleanup. None of this
partial run is promoted into qualified master coverage. Reconnection must be
followed by separately recorded stock recovery before further acquisitions.

`persistent_prefix_reset_controls_0000_007f_1/analysis.json` records exact
first/last primary and post-ROM byte differences, final-primary-to-post-ROM
differences, and every captured candidate-associated post-ROM change. Its
generator verifies the coverage hash, source manifests and raw results; I/O
differences remain separate from the execution signature. All 13 affected PCs
and 20 candidate-associated changes are preserved with source hashes.

Every final reset-isolated batch saved source, PRAM images, labels, raw trials,
console logs, verification reports, hashes and stock cleanup. No result sets
`complete_microcode_dump_verified`; calibrated direct full-word readout remains
necessary to resolve aliases, empty sets and PC-sensitive outcomes.

## Rejected readout interpretation

`latched_program_bus_1` filled PRAM with two independent signature tables.
With external program access disabled, PRAM reads followed the host's last
prefetched PRAM word and its chosen signature seed. They did not expose a full
ROM instruction word. This rules out treating those repeated 24-bit values as
the missing ROM opcode plane.

### Differential full-map calibration

`program_plane_map_1` tested three nonexecuted PRAM planes, each covering all
64 high-bit values with identical asymmetric operands, in every `0600=00..07`
mode with `0610=10`. The 24 reset-isolated cases saved 48 full 64 KiB maps;
every within-case pair was identical. All 2,048 ordinary PRAM high-byte positions
followed the written planes. The complete first-64-word pattern matched only
at `8000`; no packed 24-bit or contiguous prefix-byte alias was found. The
entire operand ROM window remained identical to the verified baseline in all
48 maps.

Cross-seed differences outside PRAM were confined below `0500` (401–446 bytes
per mode). Because each seed followed its own reset, these are not calibrated
opcode-dependent values. The corrected verifier uses `cross_seed` labels;
`derivation_original/` preserves the initial overstrong labels, reports, masks,
source and manifest. Raw maps and pattern-match results were unchanged.

The final manifest covers 126 files, including source/firmware, written patterns,
maps, console, corrected report, correction history and verified stock cleanup
with PRAM cleared. This tests the enabled SPI map only; it does not establish
the serial test interface or recover any missing ROM bits.
