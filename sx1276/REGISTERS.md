# SX1276 register findings index

Addresses/values below are hexadecimal. Register page and operating state matter.
This is not an exhaustive datasheet or an endorsement of undocumented writes.
Detailed RX controls are in [INVESTIGATION.md](INVESTIGATION.md); the later
native TX proof and startup correction are in [TX.md](TX.md).

| Address / field | Finding and confidence | Detail |
| --- | --- | --- |
| `00`, burst crossing `7f` | **Observed:** read clocks after crossing boundary write MOSI dummy bytes into FIFO. Carry into command write bit is inferred. | Investigation §1 |
| `01[6]`, `01[3]` | **Documented/confirmed:** shared FSK page `0d..3f`; HF/LF selection affects `61..73`. | §3 |
| FSK `01=02 → 03` | **Observed:** settled FSTX before TX enabled PA-on transmission with the native divider input; 10 ms tested, minimum delay unknown. Direct TX mode readback alone was insufficient. | [TX startup](TX.md#operating-conditions-and-startup-correction) |
| FSK `04/05=00 00`, common `06..08=d9 00 00`, `09=00` | **Recorded controls:** deviation, nominal frequency and PA setting remained fixed while native DIO words changed RF. | [TX proof](TX.md#rf-proof) |
| LoRa `02` | **Write-tested alias:** FSK bitrate MSB; `03..05` only value-matched, not separately write-tested. | §3 |
| `0c=23`, `26=00` | Proven recipe LNA/AGC settings; later `26=04` also passed controls. | §8 |
| `2d,2e,32,34,35,38,3b` | **Observed:** sleep bit-toggle readback mask `ff`; functions unresolved. | §4 |
| `2f`, `30` | Sleep toggle retention `e0`/`00`; standby `ff`/`ff`. Mode versus TCXO gating not isolated. | §4 |
| `36`, `3a` | `36` mask `03`; with `36=03`, `3a` low six bits hardware-selected (`12` in test). With `36=02`, full values retained. Related to published BW500 sensitivity workaround. | §4 |
| LoRa `36[1]` | **Observed in TX:** clearing this bit suppressed internal chirps and produced CW. This is not the RX bit-0 override or proof of a Cartesian input. | [TX controls](TX.md#other-reverse-engineering-findings) |
| LoRa `3c` | **Observed in TX:** values 1, 2, 4, etc. narrowed the transmitted spectrum; divider-like scaling is inferred, exact meaning unresolved. | TX controls |
| `3d` | Apparent sleep mask `f1`; mixed/live standby state, no universal mask. | §4 |
| FSK `3b[6]` | Image calibration trigger; test state at `65,66,6b..6e,72` changes, exact formats unknown. | §2 |
| `40`, `41` | Exhaustive DIO search identified `(41 & 0e)==04` in LoRa RX. `40` mappings did not suppress the paired output. | §6 |
| `41=04` | **RF-validated:** DIO1/DIO2 paired I/Q in LoRa RX; tested standby/FSRX static. Not conventional packet DIO mapping. | §8 |
| FSK `31=00`, `41=04` | **RF-validated native TX input:** continuous FSK, DIO0–4 word convention, approximately `32 MHz × (16+w)` for tested words 10–13. FSTX startup is material. Not Cartesian I/Q; full word range/timing unresolved. | [Native TX](TX.md) |
| `41[3:1]` | Public comments name normal/debug/FPGA/pll_tx/pll_rx/analog values. Names are leads, not complete pin or timing definitions. | [TX architecture](../TX_ARCHITECTURE.md) |
| `42=12` | Version readback; not unique chip identification. Errata associates revision V1b. | [Overview](README.md) |
| FSK `24` | **Observed:** ordinary CLKOUT control. Shared-page `07` off, `05` ~1 MHz, `04` ~2 MHz. LoRa-page `24` is HopPeriod, not RegOsc. | [DIO revisit](DIO_REVISIT.md) |
| `43=01` | Public gateway reference labels PLL-startup optimization; not evidence of IQ access. | §5 |
| `44[7]` | **Documented:** FastHopOn for frequency changes. **Observed:** changed the frequency dependence of HF `72`; it is not an I/Q-sample enable. | [TX controls](TX.md#other-reverse-engineering-findings) |
| `4d` | **Documented:** RegPaDac configures PA operating/reference options, including the high-power option. Not a Cartesian waveform-data register. | [DAC scope](../TX_ARCHITECTURE.md#architectural-evidence) |
| `57`, `58` | Public gateway ADC fields: bandwidth/automatic control at `57`; test bits 0–3, trim bits 4–6 and low-power bit 7 at `58`. Nonzero test meanings unresolved. | §5 |
| `57=0f`, `58=e0/e8` | Both passed later IQ controls. `e8` is not a proven required enable. | §8 |
| FSK `60[5]` | Startup/preamble override interpretation supported; bitrate-tracking DIO1 is ordinary clock/data, not IQ. Separate storage from OokPeak bit-sync bit. | §5 |
| HF/LF `61` | Write test confirms retained independent bank storage. | §3 |
| `65..6e`, `72` | Calibration-responsive / bank-dependent state; I/Q offset or coefficient interpretation not proven. | §§2–3 |
| HF `6f=8b`, `41=08` | **Observed:** DIO2/DIO3 diagnostic activity in TX, RX and synthesizer states. `6f=9b` instead yielded DIO0 activity in the tested state. Not TX I/Q. | [TX diagnostics](TX.md#other-reverse-engineering-findings) |
| HF `70` | PLL bandwidth field is documented; gated tests of lower fields changed pin activity and sometimes lost lock. A complete lower-field decoder is not established. | TX diagnostics |
| HF `72` in TX | **Observed:** responds monotonically to static FPGA input words, with end saturation/loss of lock; frequency dependence under FastHopOn also observed. Exact quantity/units unresolved. | TX diagnostics |
| `74..7f` | Isolated reads zero in scanned states; absence of hardware not established. | §3 |

Full before/after calibration values, HF/LF tables, toggle masks and boundary byte
counts remain in the investigation. Do not interpret these empirical masks as
universal register access permissions.
