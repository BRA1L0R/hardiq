# SX1262 ADC and I/Q findings

## 1. Validated real-ADC route: `0587=07`

After normal FSK RX configuration, the selector exposes:

| Chip pin | Observed role |
| --- | --- |
| MISO | Approximately 32 MHz sample clock |
| DIO1 | Sign bit |
| BUSY | Outer-level indicator, magnitude 1 versus 3 |

Each clock slot reconstructs as `(2·DIO1−1)·(1+2·BUSY)`, giving −3, −1, +1, +3.
Both bits matter: sign-only decoding loses noise cancellation. The stream has
pronounced high-frequency quantization noise; filtering before decimation recovers
the RF-dependent waveform. Evidence strongly supports a multilevel delta-sigma
output, consistent with documented receiver architecture.

Because MISO and BUSY are repurposed, normal SPI readback and normal BUSY gating
cannot be assumed valid after routing. Quantitative radio observations were taken
before routing; early post-routing SPI/RSSI observations are invalid.

## 2. Frequency and independent-tone controls

Principal measurements used receiver center 868 MHz:

| SDR stimulus / tuning | Real ADC peak | Derived baseband peak |
| --- | ---: | ---: |
| SDR 868.020 MHz | 272.34 kHz | +22.34 kHz |
| SDR 867.980 MHz | 232.34 kHz | −17.66 kHz |
| SDR 868.020 MHz, RX 868.040 MHz | 232.34 kHz | −17.66 kHz |
| Two tones 868.020 / 867.970 MHz | 272.34 / 222.29 kHz | +22.34 / −27.71 kHz |

A selected ±100 kHz control fit gave 1.000009 Hz/Hz frequency slope, maximum
residual approximately 6.1 Hz, and IF plus relative system offset 252,329.6 Hz.
The approximately 2.34 kHz discrepancy is observed relative tuning error, not a
decoder correction chosen to force agreement. SDR quantization/readback matters.

Both tones persisted simultaneously; source-off controls removed the coherent
lines. Strong single tones reached approximately 38 dB tone/residual ratio in the
real output. At relative SDR gain −50 dB, repeats gave amplitudes 0.02157 and
0.02161; half-scale two-tone excitation gave approximately 0.011 per tone.
Source-off RMS was approximately 0.0013 after filtering to the 1 Msps real stream.

## 3. Fixed gain and amplitude response

Strong-input amplitudes depend on automatic gain state. Writing `08b6=2a`
**before RX** fixed gain in the controlled experiment:

- 20 dB additional SDR attenuation reduced decoded amplitude **19.78 dB**.
- A relative −30 to −60 dB source sweep fit **0.981 dB/dB**.
- Ordinary RSSI then remained at −127.5 dBm and was not a usable power metric.
- Writing the same value after RX also stabilized gain; the measured 20 dB-step
  reduction in that group was **18.96 dB**.

These are relative amplitude measurements in arbitrary units, not calibrated
receiver-input powers or a universal gain calibration.

## 4. IF control and RF-image ambiguity

Changing `088f..0891` from `0c0000` to `000000` moved the real ADC tone down
250 kHz. At zero IF, one real ADC cannot distinguish positive from negative RF
offsets.

For the normal low-IF stream, reconstruction used anti-alias filtering/32×
decimation to approximately 1 Msps real output, fixed 250 kHz digital mixing,
then filtering/4× decimation to approximately 250 kcomplex samples/s.
That creates quadrature in DSP; it does not capture a second physical ADC.

Explicit RF-image controls injected wanted 868.020 MHz and image 867.47534 MHz
at RX 868 MHz. Amplitudes were approximately 0.0494 and 0.0477: **0.295 dB**
measured RF-image rejection. They fold into nearly the same output frequency.
High positive/negative separation in the digitally mixed spectrum is therefore
not analog RF-image rejection.

## 5. Separate binary route: `0587=04`

BUSY supplies a roughly 16 MHz mux clock. MISO and DIO1 each carry two interleaved
binary channels at 32 Mslots/s, with each channel updating on a 1 MHz grid.
BUSY-high then BUSY-low establishes channel order independently of the stimulus.

The MISO pair gives RF-dependent quadrature and signed-frequency reversal under
source and receiver retuning. Both simultaneous tones appear. Strong-tone
amplitude approaches 1.272, consistent with a clipped square-wave fundamental.
The second pin's bit significance and an amplitude-preserving multibit encoding
were not established. This is not the same result as the validated real-ADC route.

## 6. Routing search limits

- Every value of `0680` with `0587=07` retained the same real stream; all peaks
  were 272.30–272.35 kHz and tone/residual 23–36 dB. No second channel appeared.
- Every value of `0586` likewise produced no additional observed channel.
- A 500-trial pad search covered `0580,0581,0588..058f`, ten values each under
  five selectors. No additional stream appeared on released SPI inputs.
  Ten `0581` configurations caused reset-recovered communication timeouts.
- `0588..058b` read zero; `058c..058f` accepted writes without a new observed
  route. Changed pad enables could invalidate SPI even before the final selector.
- Related-chip `FPGA_MODE_RX=0b` and two-bit I/Q assignments are leads only,
  not validated SX1262 assignments.

## 7. Timing and corrected interpretations

Radio-clock-synchronous finite acquisition captured 65,536 slots, approximately
2.048 ms at 32 Mslots/s. Both clock polarities passed controls; 14 such captures
completed without reported FIFO/descriptor errors. Retrieval gaps prevented a
continuous acquisition claim. These are measurement results, not a universal
transport specification of the chip.

Earlier slower observations aliased the MISO clock to approximately 8 MHz;
the resolved rate was approximately 32 MHz. Selector bit 4 suppresses BUSY and
bit 5 suppresses DIO1. Thus `57` loses magnitude and `54` loses binary ordering;
neither supports the full interpretation by itself.

The completed evidence establishes useful real low-IF data, not a full paired,
amplitude-preserving physical I/Q output. See [experiment inventory](EXPERIMENTS.md).
