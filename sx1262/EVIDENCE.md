# SX1262 evidence map

## TX architecture review, 2026-11-05

The [TX assessment](TX.md) is based on the SX1261/2 datasheet, not a new SX1262
transmit experiment: §4.2 identifies the third-order sigma-delta fractional-N
PLL, §4.3 describes the quadrature receive/ADC path, and §4.4 explicitly states
that modem output directly modulates the PLL. PA power/ramp control is documented;
a Cartesian TX DAC pair or native raw-I/Q input is not established.

The measured five-pin TX divider interface belongs to **SX1276**. It does not
validate an SX1262 pin assignment, selector, word encoding or update clock.
Existing ADC and microcode results below are not evidence of such a TX interface.
See [primary references](SOURCES.md) and [architectural possibilities](../TX_ARCHITECTURE.md).

## ADC and pin-level interpretation

| Evidence group | What it establishes |
| --- | --- |
| 52-capture ADC amplitude group | Both sign and magnitude needed; source-off, attenuation, retuning and simultaneous tones |
| 96-capture gain/IF group | Fixed-before-RX and fixed-after-RX behavior, relative linearity and 250 kHz IF shift |
| 18-capture mirror group | Approximately 0.295 dB RF-image rejection; derived complex output is not paired physical I/Q |
| 21-capture timing group | Includes 14 successful radio-clock-synchronous blocks under both edge polarities |
| Two 256-value route matrices | `0680` and `0586` did not yield an additional observed channel |
| 500-case pad matrix | No additional stream; ten communication failures retained |
| 36 dynamic-register series | No independently validated paired linear I/Q |
| Internal acquisition groups of 10/20/36 trials | Corruption, failed halted acquisition and uncalibrated bounded data; no microcode-I/Q proof |

The quantitative ADC summary explicitly classified physical paired I/Q and
continuous acquisition as **false**. Detailed measurement values are in
[ADC_AND_IQ.md](ADC_AND_IQ.md); coverage and corrections are in
[EXPERIMENTS.md](EXPERIMENTS.md).

## Microcode and ROM evidence

| Evidence group / retained identifier | Interpretation |
| --- | --- |
| Enabled operand window and independent map | Matching 16 KiB low-16-bit fragments; hashes in [MICROCODE.md](MICROCODE.md) |
| Known and one-instruction-modified patches | Exact program readback plus independent execution-side markers |
| `verified_checkpoint_1` | Historical matching operands and clean stock-state checkpoint |
| `virtual_framing_low_1`, `virtual_framing_high_1` | 17,280 distinct framing cases; no validated injected stores |
| `patch_address_probe_1` | 61 comparator cases; tested marker activation for PCs `1cb2..1cb4` |
| `patch_state_probe_2`, `patch_link_probe_1` | Corrected snapshots, preserved registers and actual PRAM vector destinations |
| `persistent_prefix_reset_state0_0000_00df_qualified_coverage.json` | Authoritative qualified coverage: 208 accepted comparisons / 224 PCs; 87 singleton, 106 ambiguous, 15 empty; 16 unresolved |
| Sweep-only coverage aggregates | Historical first/last-reference acceptance, restricted by later diagnostics |
| `persistent_rom_repeat_state0_1`, `_2` | Variability without candidate requests; limits causal interpretation |
| `persistent_ram_009b_state_profiles_1` | 160 separately seeded-state trials; measured RAM dependence, not full opcode recovery |
| `program_plane_map_1` | Three PRAM planes × eight modes, 48 full maps; no wider ROM alias |
| Interrupted `00e0..00ff` group | 26 completed PCs and 11 fully logged `00fa` trials; unverified cleanup, not promoted into qualified master |

The interrupted group's 124-entry manifest records 1,727 verified loads in complete
rows, zero fallback loads and unverified stock cleanup. An unfinished console line
is not a complete trial and must not be reconstructed as a match or non-capture.

Detailed external evidence identifiers are retained in [dump/STATUS.md](dump/STATUS.md)
and [dump/ROM_PATCH.md](dump/ROM_PATCH.md). They identify original research records;
the underlying binaries, manifests and acquisition tools are not bundled here.
