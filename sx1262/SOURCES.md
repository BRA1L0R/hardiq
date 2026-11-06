# SX1262 references

Selected chip-level sources from the original research. Test-platform dependencies
are deliberately omitted. No source code or manuals are bundled here. Hashes
identify originally retrieved reference bytes, not a fresh upstream verification.

## Primary sources

| Reference | Relevance | Historical SHA-256 |
| --- | --- | --- |
| [SX1262 datasheet](https://cdn.sparkfun.com/assets/6/b/5/1/4/SX1262_datasheet.pdf) | Receiver/ADC architecture and control interface; Rev.1.2 §4.2–4.4 explicitly describe sigma-delta fractional-N PLL synthesis and direct PLL TX modulation | `644b55f38e97309161ea0c952a3a093020d94268ca8276eca53e5aa933ae7068` |
| [SX126x register definitions](https://raw.githubusercontent.com/jgromes/RadioLib/master/src/modules/SX126x/SX126x_registers.h) | Public register names and definitions | `de0ec2b7058a278ef268689d67dd34ffe2baab06ac5b121e093c42b09b79e540` |
| [SX126x spectral-scan patch](https://raw.githubusercontent.com/jgromes/RadioLib/master/src/modules/SX126x/patches/SX126x_patch_scan.h) | Known 386-word program used for controlled execution tests | `53af23c9024d922121875a6c12cc1fd26bd07e5c9c5734dd88a755b97c1893b7` |
| [Semtech patch-loading implementation](https://raw.githubusercontent.com/Lora-net/sx1302_hal/master/libloragw/src/loragw_sx1261.c) | Published `0610`, PRAM and `d9` loading sequence | `51af264be3f95feac5011eef7847c3190ff865fa3c6053972a0583027ef23264` |
| [CoolRISC 816 reference manual v4.5](https://raw.githubusercontent.com/pelrun/ghidra-cr816/master/data/manuals/R0105-078.pdf) | Compatible encoding, test-interface and ROM-mode descriptions | `995958befd01717055e118eff533969ec8a3f0c851038ff4fc8756c877807267` |
| [Independent CoolRISC instruction description](https://raw.githubusercontent.com/pelrun/ghidra-cr816/master/data/languages/c816.slaspec) | Complemented immediate/address fields and instruction comparison | `ddb6258e852fe4a4962156760b6d1e2de8d3aec012dcac8d031675586d9420fb` |

## Related-chip leads, not SX1262 assignments

| Reference | Relevance | Historical SHA-256 |
| --- | --- | --- |
| [SX1250 receiver controls](https://raw.githubusercontent.com/Lora-net/sx1302_hal/master/libloragw/src/loragw_sx1250.c) | Related gain/IF fields and `FPGA_MODE_RX=0b` lead | `e693467dbc1e55dfce5a328f59a256a075d71097f515719b34d790e0a3066cc7` |
| [SX1250 definitions](https://raw.githubusercontent.com/Lora-net/sx1302_hal/master/libloragw/inc/loragw_sx1250.h) | Related control names | `fb98a725fd2bf9f93b137e8c6f7d159ef473d43f3d9d1605a73db3ef1d2b73bd` |
| [SX1250 datasheet](https://media.digikey.com/pdf/Data%20Sheets/Semtech%20PDFs/SX1250_rev1.2_Sept2019.pdf) | Related two-bit I/Q architecture; not a proven SX1262 pin map | `b5f1d1b805263d4aa837f5f75188900857a8ee935c1b44035b150e89c56d6426` |

The [SX1276 native TX measurements](../sx1276/TX.md) are another related-chip
lead, not proof of an SX1262 TX test interface. The transmitter conclusion in
[TX.md](TX.md) rests on the target datasheet's explicit PLL-modulation description.
The analog-front-end summary's mention of a “data converter interface” does not
by itself establish a pair of TX I/Q DACs. Neither these sources nor the current
experiments enumerate every internal DAC or exclude every hidden mode.

The CoolRISC manual does not explain how the SX1262 implements or enables its
internal test signals. A known public patch is calibration/execution material,
not a substitute for hardware-read stock ROM. Mutable upstream branches may differ
from the originally inspected bytes. Third-party licenses remain applicable.
