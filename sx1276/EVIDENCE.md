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
560 RF/selector capture hashes plus nine clock traces. No new raw-data validation
was performed to create this knowledgebase.

## Sources

- [SX1276/77/78/79 datasheet Rev.5](https://cdn.sparkfun.com/assets/a/a/0/b/5/DS_SX1276-7-8-9_W_APP_V5.pdf):
  receiver architecture, SPI protocol, register maps and documented banking.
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
