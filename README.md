# HardIQ

Chip-focused findings, register behavior, signal formats and unresolved questions.
Research snapshot: **2026-11-05**. Results were obtained from one specimen per
chip; undocumented behavior is not guaranteed across all devices or revisions.

| Chip | Established findings | Main limitations |
| --- | --- | --- |
| [SX1276](sx1276/README.md) | LoRa RX `0x41=0x04` exposes RF-validated paired one-bit streams on DIO1/DIO2. In FSK TX, the same selector exposes a native parallel divider-control input; static words change RF with fixed frequency registers. | Native ADC and TX-word timing remain unresolved. The TX port is not demonstrated Cartesian I/Q; full-rate synchronous TX is unverified. Cold-power-up RX reproducibility remains unverified. |
| [SX1262](sx1262/README.md) | `0x0587=0x07` exposes a two-bit **single real ADC** at approximately 32 Mslots/s. Fixed-gain amplitude response, volatile microcode execution and ROM-patch comparators verified. TX is documented as direct PLL modulation. | Full paired ADC I/Q not recovered; approximately 0.295 dB RF-image rejection. No native raw TX pin interface established. ROM access yields only 8,192 low-16-bit instruction fragments, not a complete dump. |

**TX architecture:** neither inspected TX description contains a Cartesian I/Q
DAC pair. This does not mean there is no RF output or no internal DAC circuitry.
The SX1276 native TX discovery is a divider-control interface, not a symmetric
counterpart of its RX I/Q outputs. See [what is architecturally possible](TX_ARCHITECTURE.md).

## Navigation

- [Agent guide](AGENTS.md)
- [Signal interpretation](SIGNAL_INTERPRETATION.md)
- [TX architecture and DAC scope](TX_ARCHITECTURE.md),
  [SX1276 native TX proof](sx1276/TX.md) and [SX1262 TX assessment](sx1262/TX.md)
- [Evidence standards](METHODOLOGY.md) and [provenance](PROVENANCE.md)
- [Open questions and corrected interpretations](OPEN_QUESTIONS.md)
- [SX1276 register index](sx1276/REGISTERS.md) and [measurement evidence](sx1276/EVIDENCE.md)
- [SX1262 register index](sx1262/REGISTERS.md), [microcode findings](sx1262/MICROCODE.md)
  and [ROM recovery](sx1262/dump/README.md)

This repository contains **documentation and supporting images only**: no executable
code, demo software, firmware, setup guides, raw captures or device-specific integration details.
RF sources are described generically as SDRs. Numerical acquisition rates describe
measurements, not guaranteed chip capabilities. External source references and
selected hashes preserve traceability without bundling experimental tooling.

## SX1276 GQRX demo

![GQRX spectrum and waterfall of I/Q recovered from the SX1276, centered at 868 MHz](.github/sx1276-gqrx.jpg)

*SX1276 I/Q displayed in GQRX at 868 MHz, showing an SDR test tone near
868.02 MHz. Acquisition uses finite bursts, not gapless reception.*
