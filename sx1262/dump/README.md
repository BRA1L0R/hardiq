# Complete SX1262 microcode dump investigation

> Chip-level findings from the recorded investigation, not an instruction to resume.
> `evidence/` paths identify external research records, not bundled artifacts.
> See [provenance](../../PROVENANCE.md).

**Status: incomplete; full microcode not obtained.** Reset-isolated execution
comparisons cover `0000..00df`; calibrated full-word readout is still missing.
The last acquisition was interrupted by loss of communication during `00fa`;
cleanup of that interrupted batch is unverified. See `STATUS.md` before resuming.
The earlier negative results did not establish a need for user intervention.
See [STATUS.md](STATUS.md) for current work and [RESULTS.md](RESULTS.md) for the
previous checkpoint.

Objective investigated: recover complete instruction words from SX1262. This is
separate from the earlier I/Q investigation. This directory documents access
behavior and evidence without distributing code or acquisition tools.

See [STATUS.md](STATUS.md) for completed controls, current hardware work, and
the distinction between verified operand bits and still-missing opcode bits.
The current qualified report is
`evidence/persistent_prefix_reset_state0_0000_00df_qualified_coverage.json`:
208 accepted execution comparisons and 16 unresolved PCs. Sweep-only aggregates
are preserved separately; later ROM variability can restrict their acceptance.

Known starting point: `../evidence/code_access_1/4000.bin` contains 8,192
16-bit instruction fragments. Full instruction width is believed to be
CoolRISC-compatible 22 bits. Missing opcode bits must be read from hardware,
not guessed from instruction patterns or copied from a public patch.

The CoolRISC reference manual describes a serial test interface and ROM-dump
mode. Experiments examined the chip's digital CPU/test control registers and
their relationship to that interface. Completed batches verified reset/standby;
the last interrupted batch has no verified cleanup. External evidence identifiers
are retained in the detailed records.
