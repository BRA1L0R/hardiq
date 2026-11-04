# SX1276 additional DIO and clock findings

## RF revalidation

Additional DIO observations did not invalidate the DIO1/DIO2 paired-I/Q result.
The stronger SDR controls measured:

| Requested RF offset | Complex tone | Cross-phase | Image rejection |
| ---: | ---: | ---: | ---: |
| −60 kHz | +58,122 Hz | 89.0° | 38.9 dB |
| −20 kHz | +18,073 Hz | 90.6° | 36.9 dB |
| +20 kHz | −21,919 Hz | 90.3° | 41.6 dB |
| +60 kHz | −61,879 Hz | 90.6° | 40.3 dB |

Fit: `f_out = −0.9999847·f_requested − 1900.7 Hz`, maximum residual 26 Hz.
A 10 dB SDR attenuation step reduced coherent amplitude by 9.70 dB.
Two tones appeared simultaneously at +18,089 / −31,977 Hz, amplitudes
0.436 / 0.471 and cross-phases 89.9° / 86.6°. Bracketing source-off coefficients
near those frequencies were at most 0.0275.

## DIO5 is ordinary CLKOUT

FSK-page `RegOsc (0x24)` controlled the observed DIO5 output:

| FSK-page value | Output |
| --- | --- |
| `07` | Off |
| `05` | Approximately 1 MHz |
| `04` | Approximately 2 MHz |

This worked in FSK CLKOUT, normal LoRa CLKOUT (`0x41=0x10`) and the paired-output
test mapping (`0x41=0x04`). In LoRa, access the shared FSK register page;
**LoRa-page `0x24` is RegHopPeriod, not RegOsc**.

Multiple DIO1/DIO2 transitions occurred within individual DIO5 clock periods.
In one recorded control, approximately 34%/37% of observed periods contained
at least three transitions. Exact boundary placement was approximate; repeated
multiple transitions establish that this clock is not a validated native sample
reference for either stream.

## DIO4 and format limits

DIO4 remained static in the tested LoRa low-nibble mappings and in the 64-trial
ADC-control matrix. FSK states produced DIO4 activity, but activity alone did not
identify an additional ADC bit. No complete extra converter bit was established.

The receiver's documented sigma-delta architecture does not identify this test
tap. Related SX1257/SX1231 descriptions of one-bit fifth-order I/Q conversion
show architectural plausibility, not the SX1276 native rate or converter order.
SX1262's sign/magnitude decoder must not be transferred to these pins by analogy.

## Faster acquisition comparison

Filtered source-off complex RMS changed from 0.266/0.265 to 0.199/0.196,
approximately 2.6 dB lower. Successive traces differed in length and filtering;
this is not a same-realization subtraction, calibrated sensitivity gain or ENOB.
Asynchronous nonuniform readings still miss native transitions.

Weak-input controls and gain history require care. A fourfold SDR waveform-scale
difference is 12 dB and must not be mistaken for chip failure. Visibility also
changed with experiment history; no individual ADC-control bit was isolated as
the cause, and cold-power-up reproducibility remains unverified.

## Coverage qualifications

The initial selector survey completed **25**, not 32, trials: source-off `00..0f`
and source-on `00..08`. Its interruption required separate cleanup. Later strong
RF, 64-trial ADC and nine CLKOUT controls completed. A historical verification
checked 560 captured-data hashes across RF/selector groups and the nine clock
traces. The final recorded SX1276 state was LoRa standby `0x81`, SDR source off;
this is historical evidence, not a current-state claim.
