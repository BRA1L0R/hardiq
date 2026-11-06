# SX1276 evidence and references

## Measurement groups

Labels identify historical research groups, not bundled files or runnable tools.

| Group | Evidence and limitations |
| --- | --- |
| FIFO boundary controls | Known FIFO patterns, varied MOSI dummy values, pointer and ordinary readback checks |
| Calibration controls | Before/after reserved-register values, repeated image calibrations |
| Clean register-bank scans | Six mode/band combinations, repeated isolated reads, selected write/restoration controls |
| Reserved-register toggles | Sleep/standby retention masks and conditional `36→3a` override |
| Expanded selector search | Six early batches, 8,736 trials; negative DIO results scoped to tested traces |
| FSK startup controls | 64-case RxConfig matrix, bitrate tracking, separate bit-sync storage and corrected 832-case sweep |
| DIO routing discovery | 2,048 trials at `40,41,44,4b`; identifies `41` low-nibble condition |
| SDR paired-I/Q proof | Nine signed frequency offsets, nine off controls, attenuation, two tones and independent receiver tuning |
| Additional-DIO revalidation | Stronger four-offset RF proof, two tones, 64 ADC-control trials and nine CLKOUT controls |
| Partial selector survey | 25 completed trials, not a complete 32-case matrix |

The full measured tables are in [INVESTIGATION.md](INVESTIGATION.md) and
[DIO_REVISIT.md](DIO_REVISIT.md). Historical acquisition validation checked
560 RF/selector capture hashes plus nine clock traces. The initial receiver
documentation import did not perform a new raw-data validation. The subsequent
TX update includes the separately described offline checks below.

## TX investigation, 2026-11-05

The accepted findings and architectural qualifications are in [TX.md](TX.md).
Identifiers below refer to external records under `evidence/tx_path_20261105/`;
they are not bundled files or tool-running instructions.

| Evidence group | Coverage / result | Qualification |
| --- | --- | --- |
| `native_tx_word_proof` | Eight observations: five native-word TX measurements, native standby, normal-routing TX and normal standby | Accepted strong-RF proof; fixed FRF/deviation/PA, disabled CLKOUT, measured pin words and return control |
| `fpga_start_order` | Eight startup/center-frequency cases | FSTX settling enabled PA-on RF; direct/immediate TX sequences did not reliably do so |
| `native_divider_stream` | Ten finite word-11/12 captures, two PLL settings | Dynamic RF response with substantial spectral spreading; mean-frequency models are not clean-carrier measurements |
| `static_fpga` / `pll_code_vs_frequency` | Static five-pin words and 42 normal-frequency/FastHop observations | Tuning-associated `72` behavior; exact units not established |
| `taps_debug` | 1,024 TX diagnostic mapping cases | Ordinary status/clock activity, not recovered TX I/Q |
| `taps_pll` / `taps_pll_gated` | 2,008 / 2,560 observations | `6f` gate and further PLL-dependent DIO activity; some configurations changed state or lost lock |
| `native_lora_gates` / `native_fsk_gates` | 634 recorded RF observations each | Includes LoRa `36[1]`/`3c` effects; early FSK PA-startup limitation applies |
| `manual_tx_registers` | 60 observations with LoRa `36=01` | No Cartesian register-pair input identified; some settings disturbed or muted RF |
| `native_analog` / `native_analog_channels` | 32 routing/pattern observations and 15 individual-channel/repeat observations | Weak symmetric phase-like sidebands; conjugation did not establish independent I/Q control |
| `selectors` / `upper_mapping` / `static_fpga` | 128 / 64 / 128 TX observations, plus an off control in each group | Pin-state and routing coverage; FSK RF-absence interpretations are restricted by startup |
| `wide_fpga` / `lo_probe` / `fpga_integer_words` | Coarse frequency/weak-line searches | Weak lines alone are insufficient; the settled-FSTX, CLKOUT-disabled proof supersedes the early RF-absence interpretation |
| `native_fast_first` / `native_modulations` / `native_allpairs` | 64 / 72 / 160 observations | Paired bits, modulation encodings and alternate pin pairs; FSK PA-on condition was not established |
| `native_clocked` / `native_clock4` / `native_controls` | 24 / 48 / 48 observations | Clock/framing/control-pattern trials, not validated native-rate streaming |
| `native_dualrail` / `native_dual_repeat` | 120 observations and 12 repeats of an outlier | Stronger outlier did not reproduce; no accepted I/Q response |
| `native_boost` / `native_pll_gate` | 48 alternate-PA observations / 24 gate-input observations | Does not remove the early FSK startup limitation |
| `gpio_single_fixed` / `gpio_bus` | 20 / 32 low-rate pin-verified observations, zero observed mismatch/overrun | Valid stimulus verification does not by itself establish an active RF path |
| `dynamic_fpga` / `gpio_single` | Absent intended stimulus / interrupted restoration | Failed or partial, not negative chip evidence |
| `pin_voltages` | 36 exploratory mode/frequency observations | No analog I/Q TX input established |
| `polar_first` / `polar_proof` | Separate finite frequency/envelope-update experiment | External conversion, not a native Cartesian input; excluded as proof of the requested interface |

### Offline verification and fingerprints

During this documentation update, all eight `native_tx_word_proof` captures were
checked offline: each contained 65,536 complex samples, and recomputed Hann-window
FFT peak frequencies and levels matched the records. All eight records retained
`04/05=00 00`, `06..08=d9 00 00` and `09=00`; the five native TX pin readbacks
matched their requested words. No hardware was operated for this update.

The following SHA-256 values were computed from the retained bytes during that
review. They identify the reviewed artifacts, not a claim of new RF validation
or of comparison against an earlier signed manifest.

| External artifact, relative to the TX evidence group | Bytes | SHA-256 |
| --- | ---: | --- |
| `native_tx_word_proof/rows.json` | 8,387 | `f7644b79f5fa29d803dc706cc8055ca45ad7120d12a384e845bbe98a8b46ceea` |
| `native_tx_word_proof/0.cs16` — word 11 | 262,144 | `ffd25deb0b4ce742cac57a9d9ac1a7a78f6223775be3454936d8f5dd62b4cd8f` |
| `native_tx_word_proof/1.cs16` — word 12 | 262,144 | `0ffc5e53e35ac4854dd65e3d661d11d8973674506877e98f38aea460d4fc0fe4` |
| `native_tx_word_proof/2.cs16` — word 13 | 262,144 | `3c6c6c0ae44a9c2a4448dd4c6338e9053852346bd704de7a45c5eef7b59f21dc` |
| `native_tx_word_proof/3.cs16` — word 10 | 262,144 | `31d6898efda5ac18874a1c57bf70b43ae5855dbc6d7bd66f55179aa1be2859ac` |
| `native_tx_word_proof/4.cs16` — return to word 11 | 262,144 | `072c5f2abbf7f32f47ddebbb911052388124c65b5ce54d2cb824e40b885dddbc` |
| `native_tx_word_proof/5.cs16` — native-routing standby | 262,144 | `11a71b627b0e5b14e1646c2923f839e04644f9fbe49486d0a0e9248d7f48dad7` |
| `native_tx_word_proof/6.cs16` — normal TX | 262,144 | `45dfa23f7390c545e96b0deee638ae6dd2a1b4b5de8f07988c988ea242bc65e2` |
| `native_tx_word_proof/7.cs16` — normal standby | 262,144 | `d52e87cfd89d508fd3061c8e261a75a353ce0245e3cbf5af87a1bed7ab795a4c` |
| `fpga_start_order/rows.jsonl` | 2,999 | `c70d6babc5f6fdab152f00c68a3d4c824285cfaee7f5aa6512dcace962f738eb` |
| `native_divider_stream/rows.jsonl` | 7,694 | `6e970a91f903e63d0766dde64eebd1fb86857207da208109364e683ae5caff8e` |

## Sources

- [SX1276/77/78/79 datasheet Rev.5](https://cdn.sparkfun.com/assets/a/a/0/b/5/DS_SX1276-7-8-9_W_APP_V5.pdf):
  receiver architecture, SPI protocol, register maps and documented banking;
  §3, §4.2.2.1, §5.3.3 and §5.4 distinguish direct PLL TX modulation, the
  19-bit sigma-delta synthesizer and PA bias/ramping from RX I/Q conversion.
- [Semtech Wireless & RF Selector Guide](https://www.semtech.com/uploads/design-support/SG-SEMTECH-WIRELESSRF.pdf),
  page 2: SX1276 diagram places TXDAC in the PA-regulator branch; the digital
  modulation path feeds the fractional-N PLL.
- [Public SX127x register comments, fixed revision](https://github.com/dudmuck/sx127x_qt/blob/e14ee14ea337d00422e6f6d7054af19f38d2ac22/sx127x/sx12xx-common_regs.h#L182-L200):
  names the `41[3:1]` I/O modes and describes PA DAC reference-current options.
  Other addresses in this source include SX1272 definitions and are not
  automatically SX1276 assignments. These comments do not specify the native
  TX input timing or establish a Cartesian I/Q port.
- [Semtech SX1276 driver](https://github.com/Lora-net/LoRaMac-node/blob/master/src/radio/sx1276/sx1276.c):
  IF/spurious-response, high-bandwidth and IQ-inversion settings.
- [Semtech errata mirror](https://www.digchip.com/datasheets/download_datasheet.php?id=8756306&part-number=SX1276DVK1JAS):
  revision association and published receiver workarounds.
- [Semtech gateway radio setup](https://github.com/Lora-net/lora_gateway/blob/master/libloragw/src/loragw_radio.c):
  ADC controls at `57/58` and PLL-startup optimization at `43`.

Related architecture references, **not measurements of the SX1276 tap**:

| Reference | Historical PDF SHA-256 |
| --- | --- |
| [SX1257 v1.2](https://static.chipdip.ru/lib/959/DOC018959156.pdf), §§3.7.2/3.7.4 | `4c0bfceff986b87e7787a188e58bc47de1ace332c0d6b7d80790a26ce1c14153` |
| [SX1231](https://cdn-shop.adafruit.com/product-files/3076/sx1231.pdf), §3.5.5 | `44215b1710b52865764467a4e4b4988096e2d3ab32ef235b644c5dfe303d0593` |

Both related references describe one-bit fifth-order continuous-time sigma-delta
I/Q conversion. SX1257 specifies 32/36 Mslots/s; that rate must not be imported
as an SX1276 observation.
