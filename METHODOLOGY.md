# Evidence standards

## Classification

| Label | Meaning |
| --- | --- |
| Observed | Supported by recorded chip measurements and stated controls |
| Documented | Stated in an inspected source; not necessarily measured |
| Inferred | Explanation consistent with evidence, not directly demonstrated |
| Unresolved | Required discrimination or measurement is missing |
| Failed / partial | Attempt did not produce complete valid evidence |
| Superseded | Later controls corrected an earlier interpretation |

Absence in inspected documentation is not proof of global novelty. Negative
results constrain only tested conditions, not every possible undocumented path.

## RF validation

Paired I/Q requires signed SDR-frequency tracking, independent receiver-frequency
tracking, near-quadrature, simultaneous independent tones, amplitude controls and
source-off disappearance. A clock, RSSI trace, packet bitstream or changing register
alone is insufficient. The largest FFT bin in noise is not a detected tone.

Record SDR frequency readbacks rather than assuming requested values are exact.
Attenuation settings are relative, not calibrated receiver-input powers. Strong
inputs may clip or alter automatic gain. Amplitude units remain arbitrary unless
independently calibrated.

Digital quadrature produced from one real ADC is not equivalent to capturing two
physical quadrature channels. RF-image rejection requires an independently injected
RF-image control; positive/negative spectral separation after DSP is not enough.

## Native TX-interface validation

A native-input claim requires a demonstrated active RF path and controlled
input-to-RF dependence. Record mode, register page, routing, input levels,
startup/settling and RF-frequency/PA readbacks. A TX mode request or later PLL
lock indication alone may not establish that the PA actually started.

For the SX1276 divider-input claim, the discriminating controls are changing
native input words with fixed `RegFrf` and PA configuration, returning to a
previous word, standby disappearance, and restoration of normal register-defined
RF by normal I/O mapping. Disabled CLKOUT helps reject reference-output harmonics.
An acquisition window around programmed RF can miss a divider-selected carrier.

Native **Cartesian I/Q** is a stronger claim: the interface itself must accept
independent Cartesian components, with appropriate amplitude, phase, conjugation
and simultaneous-tone controls. External I/Q-to-frequency/envelope conversion
cannot be counted as evidence of an internal I/Q DAC. A scalar divider-control
word or weak symmetric sidebands do not establish two Cartesian channels.

Separate static code-to-frequency gain from dynamic sample rate. Nonuniform word
durations change the effective mean; asynchronous multibit transitions and loop
dynamics can distort RF. A nominal oscillator frequency does not prove the
native input's accepting edge or setup/hold. Invalid or absent stimuli and
unestablished PA startup limit negative results, even if later trials succeed.

## Timing and reconstruction

Distinguish native converter clock, acquisition cadence and processed output rate.
Filter before decimation. Use signed arithmetic for bipolar reconstruction.
Nonuniform acquisitions require actual timestamps; an average-rate FFT cannot
establish the native bitstream format. Interpolation cannot recover missing bits.

Finite block acquisition is not gapless reception. A high output sample rate or
zero-filled gaps do not increase measured RF information. Timing calibration against
an independent reference does not imply laboratory-traceable absolute accuracy.

## Microcode evidence

Full ROM recovery requires measured instruction bits, calibrated framing and
address-space coverage. Matching low operands or executing known PRAM instructions
does not reveal the missing ROM opcode bits.

Execution-equivalence comparisons must consider aliases, relocated PCs, stack,
flags, uninitialized RAM, I/O effects and non-returning instructions. A non-capture
is neither match nor mismatch. Reset plus verified PRAM reload does not establish
initialized data RAM. ROM-only variability can invalidate first/last-reference
acceptance; separately seeded states do not replace failed default states.

See [complete-dump criteria](sx1262/dump/FULL_DUMP_CRITERIA.md).
