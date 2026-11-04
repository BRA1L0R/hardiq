# SX1276 register findings index

Addresses/values below are hexadecimal. Register page and operating state matter.
This is not an exhaustive datasheet or an endorsement of undocumented writes.
Detailed controls and exact tables are in [INVESTIGATION.md](INVESTIGATION.md).

| Address / field | Finding and confidence | Detail |
| --- | --- | --- |
| `00`, burst crossing `7f` | **Observed:** read clocks after crossing boundary write MOSI dummy bytes into FIFO. Carry into command write bit is inferred. | Investigation §1 |
| `01[6]`, `01[3]` | **Documented/confirmed:** shared FSK page `0d..3f`; HF/LF selection affects `61..73`. | §3 |
| LoRa `02` | **Write-tested alias:** FSK bitrate MSB; `03..05` only value-matched, not separately write-tested. | §3 |
| `0c=23`, `26=00` | Proven recipe LNA/AGC settings; later `26=04` also passed controls. | §8 |
| `2d,2e,32,34,35,38,3b` | **Observed:** sleep bit-toggle readback mask `ff`; functions unresolved. | §4 |
| `2f`, `30` | Sleep toggle retention `e0`/`00`; standby `ff`/`ff`. Mode versus TCXO gating not isolated. | §4 |
| `36`, `3a` | `36` mask `03`; with `36=03`, `3a` low six bits hardware-selected (`12` in test). With `36=02`, full values retained. Related to published BW500 sensitivity workaround. | §4 |
| `3d` | Apparent sleep mask `f1`; mixed/live standby state, no universal mask. | §4 |
| FSK `3b[6]` | Image calibration trigger; test state at `65,66,6b..6e,72` changes, exact formats unknown. | §2 |
| `40`, `41` | Exhaustive DIO search identified `(41 & 0e)==04` in LoRa RX. `40` mappings did not suppress the paired output. | §6 |
| `41=04` | **RF-validated:** DIO1/DIO2 paired I/Q in LoRa RX; tested standby/FSRX static. Not conventional packet DIO mapping. | §8 |
| `42=12` | Version readback; not unique chip identification. Errata associates revision V1b. | [Overview](README.md) |
| FSK `24` | **Observed:** ordinary CLKOUT control. Shared-page `07` off, `05` ~1 MHz, `04` ~2 MHz. LoRa-page `24` is HopPeriod, not RegOsc. | [DIO revisit](DIO_REVISIT.md) |
| `43=01` | Public gateway reference labels PLL-startup optimization; not evidence of IQ access. | §5 |
| `57`, `58` | Public gateway ADC fields: bandwidth/automatic control at `57`; test bits 0–3, trim bits 4–6 and low-power bit 7 at `58`. Nonzero test meanings unresolved. | §5 |
| `57=0f`, `58=e0/e8` | Both passed later IQ controls. `e8` is not a proven required enable. | §8 |
| FSK `60[5]` | Startup/preamble override interpretation supported; bitrate-tracking DIO1 is ordinary clock/data, not IQ. Separate storage from OokPeak bit-sync bit. | §5 |
| HF/LF `61` | Write test confirms retained independent bank storage. | §3 |
| `65..6e`, `72` | Calibration-responsive / bank-dependent state; I/Q offset or coefficient interpretation not proven. | §§2–3 |
| `74..7f` | Isolated reads zero in scanned states; absence of hardware not established. | §3 |

Full before/after calibration values, HF/LF tables, toggle masks and boundary byte
counts remain in the investigation. Do not interpret these empirical masks as
universal register access permissions.
