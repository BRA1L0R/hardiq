# Interpreting chip outputs and native TX inputs

## Low-bit-depth streams

A delta-sigma ADC can preserve amplitude through a fast stream with few levels.
Filtering combines many successive values while suppressing out-of-band
quantization noise; decimation follows filtering. Individual output bits are not
ordinary high-resolution amplitude samples.

This architecture is consistent with SX1276 observations but does not prove its
undocumented tap's identity, order or native rate. SX1262's decoded multilevel
stream has stronger direct noise-shaping and bit-significance evidence.

## SX1276: two physical streams

In tested LoRa RX states, `RegDioMapping2=0x04` exposes RF-dependent streams on
DIO1 and DIO2. Both pins must be acquired together to preserve relative phase.
The convention is `I = 2·DIO1 − 1`, `Q = 2·DIO2 − 1`, `z = I + jQ`.

This convention reverses RF spectral orientation; conjugation reverses it again.
Absolute internal I/Q labels are not assigned: sign and channel interchange can
produce equivalent conventions. Identical filtering is required for both channels.

Signed frequency tracking, receiver retuning, near-90° cross-phase, simultaneous
tones and attenuation controls establish paired RF I/Q. They do not establish
that every native converter bit was captured.

## SX1262: two bits for one real sample

With normal FSK RX followed by `0x0587=0x07`, MISO is approximately 32 MHz,
DIO1 is sign and BUSY selects outer magnitude:

| DIO1 | BUSY | Reconstructed level |
| ---: | ---: | ---: |
| 0 | 0 | −1 |
| 0 | 1 | −3 |
| 1 | 0 | +1 |
| 1 | 1 | +3 |

The formula is `(2·DIO1 − 1)·(1 + 2·BUSY)`. Both bits describe the **same real
channel**. Discarding BUSY loses essential quantization information.

Recorded reconstruction filtered and decimated 32× to approximately 1 Msps real
data. Fixed 250 kHz digital mixing, filtering and another 4× decimation produced
approximately 250 kcomplex samples/s. The quadrature there is software-generated.

Wanted RF at 868.020 MHz and an image at 867.47534 MHz fold together when tuned
to 868 MHz. Measured image rejection is only approximately 0.295 dB. A clean
complex spectrum after mixing does not recover the missing physical quadrature.

## Separate SX1262 binary route

`0x0587=0x04` exposes interleaved binary quadrature with BUSY defining ordering.
Its amplitude-preserving multibit encoding remains unresolved. Do not combine
its quadrature claim with the amplitude-linearity results from the real-ADC route.

## TX is not the inverse of the observed RX bit encoding

The same words “raw” and “sigma-delta” can describe different quantities.
RX ADC bits encode receive amplitude information. A sigma-delta PLL's output
selects integer feedback-divider counts. Neither the number of pins nor the
presence of noise shaping establishes Cartesian I and Q.

On SX1276, `41=04` is mode-dependent: paired one-bit I/Q was established in
**LoRa RX**, whereas a parallel divider-control input was established in **FSK
TX**. The working DIO0–4 word convention gives `f_RF ≈ 32 MHz × (16 + w)` for
the tested static words 10–13. Those five input bits are not five ADC bits or
two independent Cartesian TX channels. Dynamic time averaging and synchronous
sample timing are separate questions from the static frequency law.

An SDR can represent any captured RF waveform as complex samples. That does
not establish how the transmitting chip generated it. Similarly, converting
an input I/Q file into frequency and PA settings can yield two RF tones without
demonstrating a native I/Q DAC. See [TX architecture](TX_ARCHITECTURE.md) and
[the controlled native-port proof](sx1276/TX.md).
