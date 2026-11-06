# SX1262 register and code-access index

Hexadecimal addresses/values; experimental meanings apply to tested states.
Related-chip names are leads unless independently controlled on the target chip.

| Address / command | Observed or qualified interpretation | Detail |
| --- | --- | --- |
| `0320..032f` | Version storage; stock `SX1261 V2D 2D02`. `032e` receives patch marker. Host-written marker alone is not execution proof. | [Microcode](MICROCODE.md) |
| `0580` | GPIO output disable; bit 3 digital-drive behavior was not characterized in these searches. | [Dump status](dump/STATUS.md) |
| `0581`, `0586` | GPIO output/input behavior; selector `0e` allows tested output bits 0,1,2,4,5 to follow output register. | Dump status |
| `0583`, `0584`, `0585` | Input enable, pull-up/down behavior. Weak pulls reached bits 0,1,4,5; bit 2 did not reach high under tested conditions, with loading not isolated. | Dump status |
| `0587=07` | ~32 MHz MISO clock; DIO1 sign/BUSY magnitude for one real ADC. BUSY checking must be bypassed after routing. | [ADC](ADC_AND_IQ.md) |
| `0587=04` | BUSY ~16 MHz mux reference; two interleaved binary channels on each MISO/DIO1 at 32 Mslots/s, updates on ~1 MHz grid. | ADC |
| `0587[4]`, `[5]` | Suppress BUSY / DIO1 respectively. `57` loses ADC magnitude; `54` loses binary channel order reference. | ADC, [inventory](EXPERIMENTS.md) |
| `0586`, `0680` | All 256 values under ADC selector preserve same observed channel; no second connected-pin route. | Inventory |
| `0588..058b`, `058c..058f` | First group reads zero; second accepts writes in pad search without new route. Pad changes can invalidate SPI. | Inventory |
| `05d4` | Affects SPI framing; not established CPU-test enable. | Dump status |
| `0600..0613` | CPU/test/control mask searches; `0600=0..7` did not yield upper opcode plane or relocate observed vector. | Dump status / [ROM patch](dump/ROM_PATCH.md) |
| `0605..0606=8100` | Did not relocate tested patch vector; not proven programmable vector base. | ROM patch |
| `0608..0609`, `060a..060b`, `060c..060d`, `060e..060f` | Four big-endian **uncomplemented program-PC** ROM comparators; map to PRAM PC `8000..8003`. | ROM patch |
| `0610[3:0]` | Corresponding comparator enables; controlled register state preserved on redirection. | ROM patch |
| `0610[4]` | Program-memory data/update access enable. Does not itself stop CPU command handling. | Microcode / dump status |
| SPI `4000..7fff` | Enabled: 16 KiB low-16-bit ROM operand window. Disabled repeated `bcee` is placeholder, not a full dump. | Microcode |
| SPI `8000..9fff` | 2,048 volatile PRAM words transported in four-byte big-endian slots. Word `i` executes at PC `8000+i`, not SPI address `8000+4*i`. | Microcode |
| `08b6=2a` | Fixed gain before RX, validated amplitude response; ordinary RSSI sticks at −127.5 dBm. After-RX write also stabilizes gain with different measured result. | ADC |
| `088f..0891` | `0c0000` to zero shifts real ADC tone down 250 kHz; zero-IF real data loses sign discrimination. | ADC |
| `0944`, `0e2a03`, `0bdfff` | Verified persistent sleep/wake mailbox sequence; see exact harness conditions, not a standalone user API. | ROM patch |
| Opcode `d9` | Apply/init uploaded patch after `0610=00`; demonstrated public and custom code execution. | Microcode |
| Opcode `5d` | Aliases ordinary `1d` read in tested command-space controls; no extra instruction bits. | Dump status |
| Opcode `07 00 00` | Documented ClearDeviceErrors; clears historical post-reset XOSC latch `0020`. | [Restoration](RESTORATION.md) |
| `SetRfFrequency`, `SetTxParams`, `SetPaConfig` | **Documented controls:** RF frequency, TX power/ramping and PA configuration. They are not Cartesian I/Q sample inputs or evidence of an I/Q DAC pair. | [TX architecture](TX.md) |

## Address-space hazards

Low `0000..007f` is not generic scratch RAM: some bytes are unwritable and others
alias peripherals (`0010↔0580`, `0013↔0583`). Corrected register snapshots use
`0080..0090`; harness scratch is `00c0..02ff`. Mailbox marker is `0400..0402`,
target `0404..0405`, commit `0406`. Target bytes require independently initialized
pointers in the verified implementation. Uninitialized RAM `009b` changes selected
ROM execution signatures; reset does not imply a known value there.

The tested CPU encoding is CoolRISC 816-compatible 22-bit; four-byte SPI transport
does not imply a 32-bit instruction. Missing six bits cannot be inferred merely
from the known low operand, a successful patch or an execution-equivalent stub.
