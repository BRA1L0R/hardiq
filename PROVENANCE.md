# Provenance and scope

This knowledgebase consolidates SX1276 and SX1262 investigation records available
at the **2026-11-04** snapshot. It is a synthesis, not a new experimental validation.
Original measurements covered one specimen per chip.

## What is preserved

- Chip register values, pin-level behavior, memory windows and instruction encodings.
- RF-control measurements, acquisition assumptions, negative results and corrections.
- Important experimental coverage counts and selected raw-data fingerprints.
- Distinctions between observation, interpretation and incomplete recovery.

Test-platform identities, controller details, local wiring, device addresses,
application tooling and demo instructions are intentionally excluded. **SDR**
identifies the generic RF stimulus source. Acquisition timing remains explicitly
measurement-dependent; it must not be promoted into an intrinsic chip specification.

## Reading evidence references

Evidence labels in the chip indexes identify historical experiment groups. Where
an original identifier is retained, it is a traceability label, not a bundled file
or an instruction to run a tool. Raw data, firmware, scripts and manifests are not
distributed in this repository. A recorded hash is a historical fingerprint, not
an assertion that its underlying artifact has been reverified here.

The detailed ROM records retain original evidence-group names to distinguish
sequential, reset-isolated and qualified comparisons. Their `evidence/` paths
refer to external research records, not to files in this knowledgebase.

## Historical precedence

1. [SX1262 dump status](sx1262/dump/STATUS.md) and
   [ROM-patch findings](sx1262/dump/ROM_PATCH.md) govern the latest ROM-recovery
   checkpoint. Qualified acceptance supersedes sweep-only aggregates.
2. The interrupted final ROM batch has no verified cleanup. Earlier clean
   checkpoints do not establish state after that interruption.
3. SX1262 ADC/I/Q work and later ROM-recovery work are separate investigations.
   Failed microcode-based I/Q acquisition does not invalidate verified patch
   execution, and verified patch execution does not establish usable I/Q.
4. SX1276 additional-DIO controls supersede early assumptions about unavailable
   pins and the identity of the observed clock.
5. Early aliased clocks, incomplete ADC-bit captures and invalid post-routing
   SPI measurements remain superseded, not silently treated as valid evidence.

## References and rights

Chip-specific source links are listed in [SX1276 evidence](sx1276/EVIDENCE.md) and
[SX1262 sources](sx1262/SOURCES.md). Related-chip manuals provide architectural
comparisons only. No third-party documents or code are bundled or relicensed.
No project-wide reuse license has been selected in the underlying research records.
