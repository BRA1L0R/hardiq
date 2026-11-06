# SX1262 transmitter architecture and DAC scope

Assessment: **documented architecture**, reviewed 2026-11-05. This review does
not add a hardware-validated SX1262 TX test-port assignment.

## Documented signal path

The SX1261/2 datasheet Rev.1.2 §4.4 states:

> The transmit chain uses the modulated output from the modem bank which directly
> modulates the fractional-N PLL.

Section 4.2 describes a **fractional-N third-order sigma-delta PLL** serving the
receiver and transmitter local oscillators, referenced to the nominal 32 MHz
crystal. Frequency modulation occurs inside its loop bandwidth. Optional
prefiltering shapes the modulation stream.

Section 4.3 separately describes quadrature receive mixers, low-pass filtering
of I and Q, and continuous-time feedback sigma-delta ADC conversion. That RX
architecture does not imply an I/Q DAC pair on TX.

The transmitter then uses the PA, its supply/regulation and programmable power
and ramp controls. The datasheet specifies nominal 1 dB output-power steps.
These controls do not establish a Cartesian waveform-sample interface.

## Does it have a hardware DAC?

**No Cartesian I/Q TX DAC pair is documented in this signal path.** There is no
demonstrated native raw-I/Q TX input in the available SX1262 investigation.

This is narrower than “the chip has no DAC anywhere.” Feedback conversion in a
sigma-delta ADC and conversion involved in internal analog control are distinct
from a pair of transmit waveform DACs. The complete internal converter inventory
and detailed PA-control converter implementation have not been recovered. No
silicon-level exclusion of every possible hidden block is claimed.

The supported architectural conclusion is that the ordinary TX waveform is
generated through **PLL modulation**, not through two baseband DACs followed by
a quadrature TX mixer. The term “sigma-delta” in the PLL description refers to
frequency synthesis/divider control, not proof of Cartesian sample conversion.

## What can be pursued without assuming an I/Q DAC

- Documented modem-generated LoRa and GFSK transmission.
- Investigation of native frequency/phase control into the PLL. A suitable raw
  TX input has **not** been identified on SX1262; documented operation does not
  by itself expose arbitrary sample-level control.
- PA power and ramp control within the documented interface and analog limits.
- In principle, selected complex waveforms can be represented in polar form and
  approximated through frequency and envelope controls. That requires separate
  validation of timing, bandwidth, phase behavior and amplitude response, and
  does not count as discovering a native Cartesian-I/Q input.

The verified RX routes at `0587=07` and `0587=04` are not TX pin assignments.
Likewise, volatile microcode execution proves control of existing digital logic,
not the existence of an otherwise undocumented analog I/Q transmitter.

The SX1276 five-pin divider-input finding must not be imported as an SX1262
register, pin map, word format or native clock. It is an architectural research
lead only. No new SX1262 native TX streaming or waveform-fidelity result is claimed.

See [cross-chip architecture and possibilities](../TX_ARCHITECTURE.md),
[SX1276 measured native input](../sx1276/TX.md), and the
[primary-source reference](SOURCES.md#primary-sources).
