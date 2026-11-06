# SX1276 native TX test input

Measurements: **2026-11-05**, one specimen, `RegVersion=12`, tested HF
configuration and nominal 32 MHz oscillator. Addresses/values are hexadecimal
unless stated otherwise; input words in the RF tables are decimal.

## Established result and architectural interpretation

**Observed:** in FSK continuous mode with `RegDioMapping2=04`, native DIO input
changes control transmitted RF frequency while `RegFrf` and the PA setting stay
fixed. A five-pin parallel divider-control interpretation is supported.

The working word convention is:

`w = DIO0 + 2·DIO1 + 4·DIO2 + 8·DIO3 + 16·DIO4`

DIO0 is the least-significant bit in this convention. All five pins were
pull-responsive in the tested FPGA TX states. The accepted strong-RF proof uses
words **10–13**; a complete RF truth table over all 32 words, all upper-bit weights
and all frequency bands has not been established.

For those words and the tested HF state:

`f_RF ≈ f_XOSC · (16 + w)`, with nominal `f_XOSC = 32 MHz`.

**Inferred:** the port supplies integer divider-control words to the PLL,
consistent with a point downstream of an internal sigma-delta word generator.
Its exact internal placement, synchronization and full encoding are not decoded.
Calling it a potential external sigma-delta divider-stream interface is justified;
calling the five bits I and Q, or claiming a fully validated native codec, is not.

The documented TX architecture directly modulates the fractional-N PLL. The
**TXDAC** block in the selector-guide diagram belongs to PA regulation, not a
Cartesian I/Q DAC pair. See the [architecture assessment](../TX_ARCHITECTURE.md).

## Operating conditions and startup correction

The accepted experiment used these chip-level settings:

| Register / state | Recorded value | Meaning in this experiment |
| --- | --- | --- |
| `RegOpMode`, `01` | FSK, HF page | LoRa modem disabled for the native-input proof |
| `RegFdevMsb/Lsb`, `04/05` | `00 00` | Ordinary FSK deviation removed as a competing cause |
| `RegFrf`, `06..08` | **`d9 00 00` throughout** | Nominal programmed frequency remains 868 MHz |
| `RegPaConfig`, `09` | **`00` throughout** | RFO path, low-power setting; not waveform-dependent amplitude control |
| FSK `RegOsc`, `24` | `07` | CLKOUT disabled to distinguish RF from reference-output harmonics |
| FSK `RegPacketConfig2`, `31` | `00` | Continuous data mode |
| `RegDioMapping2`, `41` | `04` | Reserved I/O routing named “FPGA” in public implementation comments |
| `RegIrqFlags1`, `3e` | `b0` in accepted TX observations | Mode-ready, TX-ready and PLL-lock bits set |

The successful state sequence was **standby → FSTX (`01=02`) → wait → TX
(`01=03`)**, with a valid input word available through weak pulls. Word 11 and
a 10 ms wait were tested. This is an observed settling allowance, not a measured
minimum setup time. After TX started, word changes were made without varying
`RegFrf` or PA power.

Direct TX requests and immediate standby/sleep-to-TX sequences did not reliably
produce PA-on RF. Some failed startup observations nevertheless read back mode
TX and later showed PLL lock. A mode-register value alone was therefore not a
sufficient TX positive control. An explicit FSTX interval produced strong RF
with both nominal 868 MHz and nominal 864 MHz register settings.

**Pin direction is state-dependent:** after the accepted TX proof entered
standby, DIO0–4 read zero despite the previous weak-bias word. The observations
do not authorize treating these pads as permanently high-impedance inputs.
External active drive must be released before transitions to states where the
chip drives them.

## RF proof

The SDR received 65,536 complex samples per observation at 3 Msps, with 1.5 MHz
RF bandwidth and fixed manual gain. Its LO was placed approximately 250 kHz
below each expected carrier. Frequencies below combine LO readback and FFT-bin
offset; bin spacing was approximately 45.78 Hz. Absolute frequency and RF power
were not laboratory-calibrated.

| Observation order | Input word | Routing / state | Nominal RF (MHz) | Measured RF (MHz) | Peak level (dBFS) |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | 11 | `41=04`, TX | 864 | 863.997923 | −30.97 |
| 2 | 12 | `41=04`, TX | 896 | 895.997833 | −32.92 |
| 3 | 13 | `41=04`, TX | 928 | 927.997787 | −36.99 |
| 4 | 10 | `41=04`, TX | 832 | 831.998016 | −30.87 |
| 5 | 11 | `41=04`, TX, return control | 864 | 863.997923 | −30.98 |
| 6 | Previous bias 11 | `41=04`, standby | — | No detected carrier | ≤−104.49 in inspected band |
| 7 | Previous bias 11 | `41=00`, normal FSK TX | 868 | 867.997925 | −32.12 |
| 8 | Previous bias 11 | `41=00`, standby | — | No detected carrier | ≤−104.19 in inspected band |

In observations 1–5, measured DIO0–4 states matched the requested words.
**All eight observations retain `06..08=d9 00 00`, `04/05=00 00` and `09=00`.**
In normal routing, those pins resume ordinary DIO functions; the previous weak
bias is not an accepted divider word there.

The return-to-word-11 control reproduces the carrier. Standby suppression is
greater than 73 dB relative to that carrier peak. Restoring normal I/O routing
restores the frequency programmed in `RegFrf`. CLKOUT remained disabled. These
controls establish a native, routing-dependent input to the RF synthesis path;
weak lines at oscillator harmonics alone would not have sufficed.

The approximately 2 kHz absolute offsets include relative oscillator/SDR error.
Different receive levels at widely separated RF frequencies do not establish
input-word-controlled amplitude. The tested frequencies and formula are specimen
observations, not an extension of guaranteed operating specifications.

## Dynamic divider-word input

Finite streams switching between words 11 and 12 were tested after successful
FSTX startup. Only native data inputs changed during the stream; the frequency
and PA registers stayed fixed. Ten captures covered five requested fractions
under `RegPll= d0` and `10`.

| Time-weighted mean word | Mean-model RF (MHz) |
| ---: | ---: |
| 11.000000 | 864.000000 |
| 11.062326 | 865.994423 |
| 11.124651 | 867.988846 |
| 11.187395 | 869.996654 |
| 11.249721 | 871.991076 |

These are **model predictions from the supplied word durations**, not five
measured clean carriers. RF was observed near the corresponding regions, but the
nonconstant streams produced substantial spectral spreading. At mean word
11.124651, for example, `RegPll=d0` gave approximately −32.55 dBFS total captured
RMS power and only −55.50 dBFS in the strongest inspected FFT bin.

The source averaged approximately **9.05 Mword updates/s** on the three changing
data bits, with the other two held. Updates were nonuniform and asynchronous to
the radio: the time-weighted mean, not a simple population count, is relevant.
These captures do not establish clean arbitrary modulation, a native sample
rate, or a completed external sigma-delta encoder. Timing mismatch, word sampling,
quantization and loop behavior were not separately resolved.

The 32 MHz code-to-frequency factor is **not a measurement of the native word
clock or its accepting edge**. DIO5 is programmable CLKOUT; using it as a reference
does not establish the required data setup/hold relationship. A clock-referenced
multibit source and timing characterization are the next prerequisite for testing
lossless native-rate operation.

## Other reverse-engineering findings

| Area | Observation | Interpretation / limit |
| --- | --- | --- |
| I/O field `41[3:1]` | Public comments name values 0–5 as normal, debug, FPGA, pll_tx, pll_rx, analog. | Source lead, not a complete target-chip pin/timing specification. |
| PLL diagnostics | `41=08` with HF `6f=8b` exposes activity on DIO2/DIO3; default `6f=0b` was static in those tests. | Activity also occurs in FSTX, FSRX and RX, and disappears in sleep/standby; it is not TX-I/Q proof. |
| Diagnostic variations | `6f=9b` produced DIO0 activity. Selected lower-field changes at `70` produced DIO0 or DIO1 activity, sometimes with loss of PLL lock. | Output-monitor routing and altered PLL state are not fully separated; no complete field decoder. |
| HF `72` | Static FPGA words changed the readback monotonically, saturating near 0/31 with loss of lock. Ordinary frequency changes also affected it when FastHopOn was set. | PLL tuning-associated state; not decoded I/Q samples or a calibrated voltage. |
| LoRa `36[1]` | Clearing the bit suppressed the internally generated chirps and left CW in the tested LoRa TX configuration. | TX modulation-control effect; not evidence of an I/Q sample register. Separate from the known RX `36[0]→3a` override. |
| LoRa `3c` | Values 0, 1, 2 and 4 reduced the measured 1%–99% spectral span to approximately 119.2, 61.5, 42.0 and 26.4 kHz. | Divider-like modulation scaling is an inference; exact field meaning and timebase behavior unresolved. |
| Manual-TX register survey | With LoRa `36=01`, most tested reserved writes retained CW; some values muted or disturbed RF. | No pair of Cartesian sample registers was identified. |
| Analog I/O mode `41=0a` | Injected patterns produced weak, approximately symmetric sidebands. DIO1-only stimulus was about −52 to −53 dBc; DIO2-only was about −68 to −73 dBc. | Sideband phase products were near 180°, and input conjugation did not swap sidebands: consistent with phase perturbation, not demonstrated independent I/Q control. |

The diagnostic clock-like traces were undersampled. Their observed aliases must
not be reported as native clock frequencies. Pin-voltage exploration also did
not establish an analog I/Q TX input.

## Superseded and scoped negative results

- Early FSK FPGA-mode searches included all static five-pin words, paired and
  dual-rail patterns, alternate pin pairs, clocked patterns, modulation encodings,
  register gates and both PA paths. **PA-on startup had not been established.**
  Their lack of nearby RF cannot exclude the subsequently demonstrated port.
- Their spectral windows often surrounded the programmed 868 MHz, whereas a
  static native divider word can place RF tens of MHz away. This further limits
  interpretation of early “no signal” captures.
- LoRa trials that visibly retained normal chirps are valid scoped observations:
  the particular injected patterns/settings did not establish I/Q control there.
  They do not prove that every hidden configuration is absent.
- A failed stimulus-transfer attempt produced static pins, not the intended
  waveform; another run lost valid register access during restoration. Those
  records remain failed/partial, rather than negative chip evidence. Corrected
  low-rate pin-level repeats had zero observed mismatch or timing overrun.
- A one-off stronger observation during dual-rail testing did not reproduce
  across twelve repeats; it is not accepted as a native I/Q response.

## What remains unresolved

Native latch clock/edge, setup and hold, exact internal tap, full code range,
other bands, clean synchronous dynamic operation, achievable modulation bandwidth
and noise performance remain unverified. No Cartesian I/Q TX input or TX I/Q DAC
pair has been established. The [architectural possibilities](../TX_ARCHITECTURE.md)
must not be confused with completed interface demonstrations.

Accepted proof records, startup controls, experiment counts and selected hashes:
[TX evidence](EVIDENCE.md#tx-investigation-2026-11-05).
