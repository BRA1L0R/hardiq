# SX1262 experiment inventory

Counts are completed or attempted historical trials as labeled, not necessarily
successful measurements. Records retain negative results and corrected interpretations.

## Pin routing and RF controls

| Experiment group | Coverage | Interpretation / limitation |
| --- | --- | --- |
| Normal receive baseline | Reset 64 KiB map; repeated RX maps and pin observations under eight LoRa/FSK stimulus conditions | Ordinary reception/RSSI; disabled code windows are placeholders |
| Initial FSK mux search | 647 trials: all `0581`, all `0586`, first 135 `0587` values | Routing discovery; post-route MISO readbacks can be invalid |
| Early FSK / LoRa controls | 30 / 18 trials | Frequency, off, attenuation, two-tone; fast clocks aliased |
| Faster pin observations | Four initial traces; 24 follow-up controls | Exploratory timing, not complete I/Q proof |
| Released SPI-input controls | 18 trials | No additional useful stream |
| Resolved-clock controls | 24 finite traces of 65,536 readings | Resolves 32 MHz and binary route; `54/57` omit essential BUSY information |
| `0587` route matrix | 46 trials | Low-nibble/high-nibble controls; BUSY and DIO1 suppression identified |
| ADC amplitude controls | 52 captures | Off, relative gain −20 through −89 dB, frequency sign, RX retuning and two tones; two selectors and repeats |
| `0680` ADC routing | 256 trials | No second observed channel |
| Gain/IF controls | 96 captures | Normal/fixed-before-RX/fixed-after-RX/zero-IF; attenuation, ±100 kHz, retuning, two tones and off |
| `0586` ADC routing | 256 trials | No additional observed stream |
| Synchronous acquisition smoke controls | Three captures | Earlier acquisition versus both clock edges |
| Synchronous acquisition validation | 21 captures, including 14 synchronous blocks | All reported EOF/descriptor checks passed; RF/off/attenuation/two-tone controls |
| RF-image controls | 18 captures | Wanted/image folding; approximately 0.295 dB RF-image rejection |
| Pad-control route search | 500 trials, 490 traces | Ten registers × ten values × five selectors; ten communication failures recovered by reset |
| Dynamic register series | 36 captures | Six groups × six RF conditions near 78,970 transactions/s; no paired linear I/Q |

RNG bytes showed RF-dependent bias and neighboring-bit anticorrelation, but no
independently validated quadrature. RSSI and slow correction state are not raw I/Q.

## Program access and attempted internal acquisition

| Group | Coverage | Result |
| --- | --- | --- |
| Disabled code-window reads | Explicit and burst formats | Repeated placeholders, not ROM extraction |
| Enabled operand window | Explicit words and independent enabled 64 KiB map | Repeatable matching 16 KiB low-16-bit view |
| Patch-access sweep | 129 settings | No upper-opcode view |
| Control-latch test | Eight addressed reads plus snapshots | No missing opcode bits observed |
| Known/modified patch execution | Complete program readback, version and reset controls | Verified execution-side marker changes |
| Internal GPIO acquisition | Ten captures | Marker executed; all five off captures corrupted; no I/Q proof |
| Halted acquisition | 20 attempts | Invalid readout without validated completion; failed acquisition |
| Divided-clock acquisition | 36 captures | Bounded `00..3f` values; rate/divider effect and I/Q interpretation unvalidated |
| Historical final cleanup | Full PRAM zero/readback, reset and state checks | Stock ROM/standby verified at that checkpoint; later ROM work is separate |

Later ROM-recovery experiments and qualified coverage are detailed in
[dump/STATUS.md](dump/STATUS.md) and [dump/ROM_PATCH.md](dump/ROM_PATCH.md).

## Integrity and interpretation corrections

- Early approximately 8 MHz MISO estimates were aliases of approximately 32 MHz.
- `0587=57` omits ADC magnitude; `54` omits binary channel ordering.
- Post-route SPI and RSSI cannot be trusted without proving normal MISO behavior.
- Fixed gain before RX can pin RSSI at −127.5 dBm; decoded amplitude supports
  the measured gain response, not that readback.
- A largest source-off noise bin is not evidence of a coherent RF tone.
- SDR levels are relative, not calibrated chip-input power.
- No full second physical ADC route, validated multibit binary format or gapless
  acquisition was completed.
- Historical audit checked 1,515 capture references and 39 original source-manifest
  entries with no mismatches. This was not rerun for the knowledgebase; the selected
  chip-only references here intentionally omit acquisition-platform dependencies.
