# SX1276 and SX1262 reverse-engineering knowledgebase

Chip-focused findings, register behavior, signal formats and unresolved questions.
Research snapshot: **2026-11-04**. Results were obtained from one specimen per
chip; undocumented behavior is not guaranteed across all devices or revisions.

| Chip | Established findings | Main limitations |
| --- | --- | --- |
| [SX1276](sx1276/README.md) | LoRa RX `0x41=0x04` exposes paired RF-dependent one-bit streams on DIO1/DIO2. Signed frequency tracking, quadrature, independent simultaneous tones and amplitude controls passed. | Native ADC clock, exact internal tap and complete quantizer format unresolved; arbitrary cold-power-up reproducibility unverified. |
| [SX1262](sx1262/README.md) | `0x0587=0x07` exposes a two-bit **single real ADC** at approximately 32 Mslots/s. Fixed-gain amplitude response, volatile microcode execution and ROM-patch comparators verified. | Full paired ADC I/Q not recovered; approximately 0.295 dB RF-image rejection. ROM access yields only 8,192 low-16-bit instruction fragments, not a complete dump. |

## Navigation

- [Agent guide](AGENTS.md)
- [Signal interpretation](SIGNAL_INTERPRETATION.md)
- [Evidence standards](METHODOLOGY.md) and [provenance](PROVENANCE.md)
- [Open questions and corrected interpretations](OPEN_QUESTIONS.md)
- [SX1276 register index](sx1276/REGISTERS.md) and [measurement evidence](sx1276/EVIDENCE.md)
- [SX1262 register index](sx1262/REGISTERS.md), [microcode findings](sx1262/MICROCODE.md)
  and [ROM recovery](sx1262/dump/README.md)

This repository contains **Markdown documentation only**: no executable code,
demos, firmware, setup guides, raw captures or device-specific integration details.
RF sources are described generically as SDRs. Numerical acquisition rates describe
measurements, not guaranteed chip capabilities. External source references and
selected hashes preserve traceability without bundling experimental tooling.
