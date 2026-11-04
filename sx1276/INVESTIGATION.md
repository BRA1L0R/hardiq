# SX1276 reverse-engineering findings

All hexadecimal values refer to chip registers or SPI data. Observations apply
to one specimen and the stated operating conditions.

## 1. SPI reads crossing `0x7f` modify FIFO

**Observed; internal mechanism inferred.** In LoRa HF standby, FIFO was initialized
with `a0 a1 … bf`, its pointer reset to zero, and 20 data bytes clocked in one
read transaction. Ordinary FIFO readback then showed:

| Read start | MOSI dummy | FIFO pointer after clocks | FIFO contents |
| --- | --- | --- | --- |
| `00` | `00` or `55` | `14` | Original first 20 bytes preserved |
| `7e` | `00` | `12` | First 18 bytes replaced by `00` |
| `7e` | `55` | `12` | First 18 bytes replaced by `55` |
| `7f` | `00` | `13` | First 19 bytes replaced by `00` |
| `7f` | `aa` | `13` | First 19 bytes replaced by `aa` |

The untouched trailing bytes remained correct. An incrementing address/command
state carrying into the write bit at `0x80` explains this behavior, but internal
circuitry and exact MISO timing were not established. MISO became abnormal and
dummy-dependent; it must not be interpreted as extra memory. The ordinary SPI
address is seven bits; a direct `0x80` command requests a FIFO write.

## 2. Calibration-responsive receive-chain state

**Changes observed; field meanings unknown.** In FSK HF standby near 866 MHz,
image calibration through FSK `0x3b[6]` completed with the running bit clear.

| Address | Before | After first controlled calibration |
| --- | --- | --- |
| `65` | `00` | `0e` |
| `66` | `01` | `7f` |
| `6b` | `00` | `3f` |
| `6c` | `00` | `dd` |
| `6d` | `00` | `3f` |
| `6e` | `00` | `fc` |

Documented `RegFormerTemp (0x5b)` changed `00→f2`. Repeats changed `6c`, `6d`,
`6e`, `72`; examples include `6c: dd→db→dc→dd` and `72: 10→0f→10→0f`.
These are calibration-associated state, not identified I/Q samples or decoded
offset/gain/phase coefficients. Signed-word interpretations remain hypotheses.

## 3. Register banks and aliases

Repeated isolated reads covered `01..7f` in six sleep configurations: LoRa,
LoRa shared-FSK access, and FSK, each HF/LF. FIFO `00` was excluded.
Documented `RegOpMode[6]` exposes FSK `0d..3f`; bit 3 selects band-specific `61..73`.

| Address | HF before explicit calibration | LF |
| --- | --- | --- |
| `65` | `00` | `0e` |
| `66` | `01` | `81` |
| `67` | `50` | `20` |
| `68` | `00` | `04` |
| `69` | `00` | `47` |
| `6a` | `00` | `af` |
| `6b` | `00` | `3f` |
| `6c` | `00` | `cd` |
| `6e` | `00` | `40` |
| `71` | `00` | `01` |

HF `61` write `1c→1d` left LF at `19`, confirming independent retained storage.
Writing FSK bitrate-MSB `1a→1b` changed LoRa reserved `02` accordingly; restoration
reversed it, establishing an alias. `03..05` only matched values; their aliasing
was not independently write-tested. No extra page selector was identified.
Isolated `74..7f` reads were zero in tested states, not proof of absent hardware.

## 4. State-dependent reserved-register write behavior

Each trial toggled one bit, read it and restored it. These are observed retention
masks, not universal access masks:

| LoRa address | Sleep | Standby |
| --- | --- | --- |
| `2d,2e,32,34,35,38,3b` | `ff` | Not individually retested |
| `2f` | `e0` | `ff` |
| `30` | `00` | `ff` |
| `36` | `03` | `03` |
| `3a`, with `36=03` | `c0` | `c0` |
| `3d` | Apparent `f1` | Mixed/live; no fixed mask |

Mode and clock conditions were not independently isolated; the `2f/30` difference
cannot be assigned conclusively to clock gating.

With `36=03`, writing `00,55,aa,ff,64,7f` to `3a` returned
`12,52,92,d2,52,52`: low six bits stayed hardware-selected. With `36=02`, all
values read back exactly. This agrees with Semtech's published high-bandwidth
sensitivity workaround (`36=02`, `3a=64/7f`), not a wholly new feature.

## 5. Early searches and FSK corrections

Eight continuous-LoRa-RX snapshots near 866 MHz, BW250, SF12 changed only at
documented RSSI locations `1b/2c`. Wideband RSSI varied `00..1f`; this is not I/Q.
Ordinary FSK continuous-mode clock/data is sliced demodulated data, not raw I/Q.
IQ inversion controls `33/3b` also do not expose underlying samples.

An initial 1,089 single-bit search and 256-value FSK `60` search preceded six
expanded batches totaling 8,736 trials:

| Search | Trials | Result |
| --- | ---: | --- |
| Common LoRa patterns | 832 | No DIO0–3 edges; some operating-state disturbances |
| Common FSK patterns | 832 | Clock/data, with startup caveat |
| Digital LoRa patterns | 608 | No DIO0–3 edges |
| LoRa selectors `27,2b,3c,3e,3f` | 2,560 | All values under two mappings; no edges |
| Common selectors `43,54,55,56,59,60` | 3,072 | All values under two mappings; no edges |
| Common LoRa patterns after RX | 832 | No edges; 812 RX / 20 sleep initial modes |

Activity statistics covered finite 1,024-reading traces, not every possible
output. Repeated FIFO patterns surviving reset are not sample evidence.

The original FSK baseline used `RegRxConfig=1e` and often stayed mode `04`, IRQ1
`18`. A 64-trial `RxConfig=00..1f`, `60=00/20` matrix showed bit-1-set startup
states remained `04` without the override, while other settings reached RX `05`,
IRQ1 `d8`. With `60=20`, all reached `05`; bit-1-set settings also asserted
PreambleDetect (`da`). This supports a startup/preamble override interpretation.

DIO1 tracked bitrate: approximately 1,199 Hz at 1,200 baud, 4,796 at 4,800,
38,356 at 38,400. `60[5]` and documented OokPeak bit-sync control retained
separate storage. This is conventional clock/data, not I/Q. A corrected 832-trial
FSK batch with `RxConfig=08` gave 784 initial `05`, 24 `04`, 20 `00`, four `01`;
three cases at `49=55` had isolated transitions, not sustained streams.

Inspected public software did not provide a validated raw-I/Q interface. Public
gateway code names ADC bandwidth/automatic control at `57` and the packed fields
`AdcTest | (AdcTrim << 4) | (AdcLowPwr << 7)` at `58`; it uses test value zero.
Nonzero test meanings remain undocumented there. `43=1` is labeled PLL-startup
optimization. Missing optional test libraries did not establish any hidden feature.

## 6. Paired-output routing discovery

A 2,048-trial search covered all values of `40,41,44,4b` under two baseline DIO
mappings. Rapid DIO1/DIO2 activity appeared when `(41 & 0e)==04`, including low
nibble `4/5`. Other tested even selectors were static. LoRa RX passed; standby
and FSRX were static. DIO mapping 1 did not suppress the output.

An initial 16,384-reading trace had 7,706 DIO1 and 7,568 DIO2 edges. This alone
was activity evidence; controlled SDR measurements below established RF I/Q.

## 7. Controlled RF coupling

At requested SDR RF 868.020 MHz, RX 868 MHz/BW125, ordinary RSSI changed reversibly:

| SDR source condition | Receiver RSSI |
| --- | ---: |
| Off | −120.05 dBm |
| Relative gain −50 dB | −119.80 dBm |
| −35 dB | −116.93 dBm |
| −20 dB | −104.34 dBm |
| Off again | −119.91 dBm |

Conversion used documented HF `raw−157`; receiver-input RF power was not externally
calibrated. Relative SDR settings are not antenna-port power measurements.

## 8. RF I/Q demonstrated on DIO1/DIO2

At RX 868 MHz, `41=04`, `26=00`, `0c=23`, `57=0f`, `58=e8`, simultaneous pins
decoded as `I=2·DIO1−1`, `Q=2·DIO2−1` gave:

| Requested SDR offset | Complex tone | Cross-phase | Image rejection |
| ---: | ---: | ---: | ---: |
| −60 kHz | +58,067 Hz | 80.8° | 21.8 dB |
| −40 kHz | +38,077 Hz | 84.9° | 26.0 dB |
| −20 kHz | +18,074 Hz | 94.8° | 27.1 dB |
| −10 kHz | +8,067 Hz | 95.4° | 26.4 dB |
| 0 | −1,929 Hz | 89.5° | 46.7 dB |
| +10 kHz | −11,933 Hz | 83.2° | 24.4 dB |
| +20 kHz | −21,936 Hz | 85.7° | 27.6 dB |
| +40 kHz | −41,918 Hz | 93.8° | 27.8 dB |
| +60 kHz | −61,904 Hz | 97.4° | 23.6 dB |

Fit: `f_complex=−0.999846·f_requested−1926.0 Hz`, maximum residual 13.3 Hz.
The sign reflects the channel convention. The offset includes relative SDR and
receiver errors, possibly IF; its components were not isolated. Requested and
actual source frequencies differ through quantization, so the distinction matters.

Nine source-off controls lacked the frequency-tracking line. A 10 dB attenuation
step changed coherent amplitude `0.3436→0.1115`, a 9.78 dB reduction. Strong input
saturated near 1.22 and generated odd harmonics; linearity is limited to the weaker
tested range. Selectors `00,02,06` removed the tone and produced static pins.

### Independent simultaneous tones

SDR tones 867.980 and 868.030 MHz appeared together at +18,062 / −31,965 Hz,
amplitudes 0.3019 / 0.2846, cross-phases 87.1° / 89.6°, image rejection
29.9 / 32.1 dB. With 10 dB additional attenuation, amplitudes became
0.0957 / 0.1007 (9.98 / 9.03 dB reduction). Each single-tone control contained
its own line; both disappeared with source off. This is not a packet bitstream
or a simple clock.

### Independent receiver tuning

With the SDR fixed at 868.020 MHz, RX centers 867.980, 868.000, 868.020, 868.040,
868.060 MHz gave complex tones −41,968, −21,940, −1,911, +17,983, +38,028 Hz,
cross-phase 87.6–94.0°. The signal therefore tracks receiver tuning as well as
source frequency.

### State dependence and limits

Early LoRa/FSK runs did not show coherent tones. A `58=e0..ef` sweep first found
clear quadrature at `e8`, with stronger settings clipping. Later explicit
`57=0f,58=e0` also reproduced I/Q after radio resets. Thus `e8` is not a proven
necessary enable and individual ADC-test bit meanings remain unresolved.

Gain or coupling changed during the investigation. Retained analog state,
experiment ordering and source/coupling changes were not isolated. No cold
power-cycle control established a universal initial-state recipe. Post-breakthrough
FSK did not show a coherent line at the same source power; proven operation is LoRa RX.

The paired streams are consistent with a sigma-delta ADC tap. Their native rate,
full bit format and noise-transfer function are not established. See
[acquisition limits](CAPTURE.md) and [additional DIO controls](DIO_REVISIT.md).
