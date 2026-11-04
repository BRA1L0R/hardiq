# SX1276 signal acquisition and interpretation

## Chip configuration observed to work

| Setting | Recorded value / role |
| --- | --- |
| Operating state | LoRa HF RX; `RegOpMode=0x85` |
| Receiver center | 868 MHz in the principal controls |
| LoRa bandwidth | 125 kHz; 250/500 kHz also passed later tone controls |
| `0x41` | `04`, paired DIO1/DIO2 test routing |
| `0x26` | `00`; later `04` also passed |
| `0x0c` | `23` |
| `0x57` | `0f` |
| `0x58` | `e0` in later controls; `e8` in the original proof |

`e8` is not established as a necessary enable. The recipe was reproduced across
radio resets, not validated from arbitrary cold power-up.

## Pin interpretation

DIO1 and DIO2 must be sampled simultaneously. Map each bit to −1/+1 and form
`z = (2·DIO1−1) + j·(2·DIO2−1)`. This convention reverses RF frequency orientation;
conjugation changes that convention. Apply identical low-pass filters before
decimation. Reconstructed amplitudes are arbitrary units, not volts or dBm.

## Measured acquisition limits

A uniform measurement captured 16,384 paired readings at approximately
4.532129 Mreads/s, spanning approximately 3.6 ms. This is the measurement cadence,
**not** the native ADC clock. A 513-tap 100 kHz filter and 16× decimation gave
approximately 283 kcomplex samples/s after transient removal.

A faster, nonuniform measurement reached approximately 9.06 Mreads/s, with
time-aware reconstruction near 248 kcomplex samples/s. Its approximately 2.6 dB
source-off noise improvement did not establish lossless converter capture.

Historical burst measurements delivered approximately 19.4% measured samples.
Neither processed output rate nor gap filling establishes continuous reception.
These are acquisition-system limitations, not intrinsic SX1276 throughput limits.

## Interpretation safeguards

- Native transitions may occur between recorded readings; interpolation does not
  restore them or remove quantization noise already aliased into band.
- Relative phase is trustworthy only with simultaneous data-pin acquisition.
  Reading another pin at a different time does not create a simultaneous channel.
- Independent timing-reference checks showed drift; absolute frequency accuracy
  is limited by calibration and the relative SDR/receiver frequency error.
- One-bit sampling can preserve amplitude after filtering; strong inputs still clip.
- The delta-sigma interpretation is consistent with the evidence but is not a
  decoded native quantizer format or noise-transfer function.
