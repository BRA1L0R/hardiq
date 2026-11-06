# TX architecture: raw divider control versus raw I/Q

Review date: **2026-11-05**. Distinguish documented architecture, measured
interfaces and unverified hidden circuitry.

## Answer to the raw-I/Q question

**Neither chip's documented transmitter uses a Cartesian I/Q DAC pair followed
by a quadrature upconverter.** Both generate transmit modulation through a
fractional-N PLL and then a power amplifier. Their quadrature receive chains do
not imply symmetric quadrature transmit chains.

This does **not** mean that there is no RF output, no raw TX control interface,
or no DAC circuitry anywhere in either chip:

- **SX1276:** a native DIO-based, parallel divider-control TX input has now been
  demonstrated. It controls frequency, not two independent Cartesian amplitudes.
- **SX1262:** direct PLL modulation is explicitly documented. No corresponding
  native raw TX pin interface has been established in these investigations.
- DAC functions inside ADC feedback or internal bias/ramping circuitry are
  different from an accessible I/Q waveform DAC pair. The complete internal
  converter inventory has not been recovered.

Accordingly, “no raw TX output” is too broad. The supported conclusion is
**no demonstrated native Cartesian-I/Q TX input, and no such DAC-pair architecture
in the inspected TX descriptions**. This is not a silicon-level proof that every
conceivable undocumented route is absent.

## Architectural evidence

| Chip | Documented TX chain | Relevant DAC distinction | Target-chip measurement |
| --- | --- | --- | --- |
| SX1276 | Digital modulation/filtering feeds the fractional-N PLL; the PLL drives the PA. The PLL has a 19-bit sigma-delta modulator. | The selector-guide block labelled **TXDAC** is in the PA-regulator branch. `RegPaDac` selects PA operating/reference options, not Cartesian sample values. | In FSK FPGA I/O mode, changing a DIO word changes RF while `RegFrf` remains fixed. |
| SX1262 | Modem output **directly modulates the fractional-N PLL**, described as third-order sigma-delta; the PA follows. | PA supply, output-power control and ramping are documented. Their detailed converter implementation is not a documented I/Q DAC interface. | This TX conclusion is a source review, not a new TX pin experiment. |

SX1276 sources: datasheet Rev.5 §3, §4.2.2.1, §5.3.3 and §5.4;
Semtech Wireless & RF Selector Guide, page 2. SX1262 sources: datasheet
Rev.1.2 §4.2–4.4. Links and attribution are in
[SX1276 evidence](sx1276/EVIDENCE.md) and [SX1262 sources](sx1262/SOURCES.md).

The phrase **sigma-delta** does not specify what quantity is converted:
an RX ADC stream represents an analog receive signal, whereas a PLL sigma-delta
stream selects feedback-divider counts. Noise shaping in both does not make
their data formats interchangeable. Likewise, an “IQ inversion” setting can
reverse chirp/frequency polarity without exposing Cartesian TX samples.

## What is architecturally possible

| Capability | SX1276 | SX1262 | Qualification |
| --- | --- | --- | --- |
| Normal modem-generated RF | LoRa, FSK/GFSK and OOK are documented. | LoRa and GFSK are documented. | Payload/modulation control is not raw-I/Q sample access. |
| Frequency / continuous-phase modulation | PLL modulation is documented; the native divider-input path is measured. | PLL modulation is documented. | Usable arbitrary control bandwidth and phase behavior depend on the available interface and PLL dynamics. |
| External noise-shaped divider words | Static words and finite asynchronous word streams have been measured. | An equivalent input has not been established. | SX1276 native sampling edge, full-rate timing and clean synchronous streaming remain unresolved. |
| Output-power and ramp control | Documented PA controls, including distinct PA paths. | Documented power/ramp and PA configuration commands. | These are not general-purpose, high-resolution baseband amplitude DACs. |
| Software polar waveform synthesis | A separate finite experiment demonstrated selected waveforms using frequency and PA updates. | Architecturally conceivable through suitable controls; not demonstrated here. | Requires conversion and characterization; it does not establish native Cartesian input. |
| Direct arbitrary Cartesian I/Q | Not established. | Not established. | Neither a paired RX tap nor microcode access proves that the required TX analog blocks exist. |

For a desired complex envelope `z(t) = A(t) exp(jφ(t))`, polar synthesis would
request instantaneous frequency `f_c + (1 / 2π) dφ/dt` and an envelope related to
`A(t)`. That mathematical representation does not guarantee implementation:
PLL tracking, phase continuity, PA dynamics, power-step quantization, minimum
output, timing and amplitude/phase alignment all matter. Deep envelope nulls,
abrupt phase transitions and arbitrary wideband QAM/OFDM cannot be assumed to
survive such a path faithfully.

The register-driven polar experiment is retained as a **side experiment**, not
the requested raw-I/Q discovery. Its two-tone RF result is insufficient to prove
an internal I/Q DAC because conversion happened before the chip received controls.
The accepted SX1276 native-port proof instead holds RF-frequency and PA registers
fixed while changing the native DIO word.

## Consequences for reverse engineering

The SX1276 finding changes the TX target from an assumed pair of I/Q DAC inputs
to a **parallel scalar divider-control interface**. Timing and noise-shaping work
on that interface can investigate native TX synthesis, but cannot be relabelled
as discovery of two physical I/Q DACs.

For SX1262, RX debug routing and verified volatile microcode execution remain
separate results. A programmable digital controller may expose or control
existing blocks; it cannot by itself establish missing analog I/Q conversion
hardware. The SX1276 port's addresses, pin assignments and word format must not
be transferred to SX1262 without measurements.

See [SX1276 native TX measurements](sx1276/TX.md),
[SX1262 TX source assessment](sx1262/TX.md), and
[remaining questions](OPEN_QUESTIONS.md).
