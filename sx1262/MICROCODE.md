# SX1262 microcode findings

## 1. Program access windows

Ordinary `4000..7fff` reads returned repeated `bc ee`; ordinary `8000..9fff`
reads returned repeated words, including `00 e9 85 1d`. These are not meaningful
stock firmware dumps.

In standby, `0610=10` changes the observed data view:

| SPI range | Enabled behavior |
| --- | --- |
| `4000..7fff` | 16,384 repeatable bytes, interpreted as 8,192 low-16-bit ROM instruction fragments |
| `8000..9fff` | 8,192-byte volatile PRAM window: 2,048 four-byte big-endian transport words |

Explicit two-byte-address reads and an independently acquired 64 KiB map agreed
over the entire operand window. Unaligned reads also matched byte indexing.
Disabled placeholders were therefore not simply a burst-addressing error.

| Historical artifact | Size | SHA-256 |
| --- | ---: | --- |
| Enabled operand window | 16,384 bytes | `586994aae7341c63ac6eebd46086f753990d9a2c8ac90d63f4139f7e53759ed5` |
| Independent enabled map | 65,536 bytes | `d9eb3cdc5c221437fd4f9a60506cbcdc201a4f8bf64d94b2c6156f0d8347fa62` |

First halfwords were `fff9 e211 e211 e211 e211 ffff a7fc a6df a181 a044 a3ff
a27f a5ff a465 135f ffe9`. Their operands match the compatible instruction
encoding; the upper bits are not present in this view.

A 129-setting access sweep tested zero and every byte with bit 4 set. Enabled
settings gave the same sampled ROM prefixes; bits 0–4 retained on readback,
upper bits read zero. Sampled `a000/c000` and control-latch observations did not
expose the missing opcode plane. Uninitialized PRAM contents were variable, not
an executable stock image.

## 2. Verified volatile patch execution

Semtech's public spectral-scan patch contains **386 words**. The observed loader
sequence was reset, standby RC, version check, `0610=10`, four-byte big-endian
writes at `8000+4·i`, exact full readback, `0610=00`, then opcode `d9` without
payload. This describes verified chip behavior, not a provided loader or demo.

The known patch changed `SX1261 V2D 2D02` to `SX1261 V2D 2D06`. A one-instruction
variant changed it to `SX1261 V2D 2D0X`. Reset restored `2D02` after each trial.
Readback alone would prove storage, not execution; the controlled version side
effect independently proves relevant custom code executed.

| Program image | Historical SHA-256 |
| --- | --- |
| Known public patch | `2f1a728415a38298d07b77ebb1b54c9b9cdfe21fd830bf842d79d73f23b99074` |
| Modified marker patch | `3b0ed4ff1122fd77f54204c74b91955f2002a07b968148f22822fb636623e185` |

## 3. Instruction encoding evidence

At zero-based word 57, SPI address `80e4`, `0x0eafc9` loads immediate `0x36`
and `0x0eafa7` loads `0x58`. The encoded immediate is complemented:
`c9 XOR ff = 36`, `a7 XOR ff = 58`.

| Word | Encoding | Tested meaning |
| ---: | --- | --- |
| 55 | `0ea1fc` | Load I0H with `03` |
| 56 | `0ea0df` | Load I0L with `20` |
| 57 | `0eafc9` | Load accumulator with `36` |
| 58 | `02cf0e` | Store accumulator at pointer offset `0e`, reaching `032e` |
| 59 | `23ffff` | Return |

This strongly supports relevant **CoolRISC 816-compatible 22-bit** instruction
encodings. Four-byte transport does not imply a 32-bit CPU instruction.
Compatibility beyond tested instructions was not exhaustively established.

Later code appended at word 386 mapped to program PC `8182`, SPI address `8608`.
The tested branch encoding was `0x330000 | (target XOR 0xffff)`. Additional tested
operations included `18ae00` (load R0 through I0) and `035e01` (store R0 through
I1 with postincrement). These known PRAM encodings are not recovered ROM words.

## 4. Internal GPIO acquisition attempts

A returning patch wrote marker `M`, read candidate GPIO input `0586`, copied data
to scratch/FIFO storage and restored `0587=5f`. Input enable `0583=3f` was used.
Changing internal bits did not identify a calibrated paired-I/Q interface.

- **Ten-trial group:** off/+20 kHz controls under five selectors, 256-byte reads
  into `0400..04ff`. Marker `2D0M` confirmed execution. All five off captures had
  values beyond the expected six-bit GPIO range and contiguous corruption.
  Unsolicited FSK packet/FIFO overwrite is a leading, unproven explanation.
- **Twenty-attempt halted group:** capture into `0000..03ff` followed by a spin
  produced zeros, all ones or non-GPIO data without a valid completion handshake.
  This acquisition failed; a nonserviced command path was a plausible cause.
- **Thirty-six-trial divided-clock group:** off/+20/−20/+40 kHz, selectors
  `07/04/0b`, three repeats. Packet controls reduced unsolicited FIFO overwrites;
  all values were `00..3f`. Actual timing-divider effect and I/Q decoding were
  never calibrated or validated.

No usable microcode-based paired I/Q was established. Those attempts remain
distinct from the later [ROM-patch access primitives](dump/ROM_PATCH.md).

## 5. Reset does not prove erasure

Reset repeatedly restored stock `2D02`, including after stalled programs.
It disables patch execution/update state but does not prove every PRAM byte is
zero. Historical cleanup explicitly cleared all 2,048 words, verified readback,
then reset and checked stock registers. See [reset and state findings](RESTORATION.md).
