# SX1262

## Findings

- **Real ADC output:** after normal FSK RX, `0587=07` exposes a roughly 32 MHz
  clock on MISO, sign on DIO1 and outer magnitude on BUSY. These encode one real
  sample at levels −3, −1, +1, +3.
- **Amplitude-preserving decoding:** fixed gain through `08b6=2a` gave 19.78 dB
  amplitude reduction for 20 dB SDR attenuation; a wider sweep fit 0.981 dB/dB.
- **Not full paired I/Q:** only one physical ADC channel was recovered. Software
  quadrature cannot resolve the measured RF-image ambiguity (~0.295 dB rejection).
- **Binary alternative:** `0587=04` exposes interleaved binary quadrature, but its
  amplitude-preserving multibit interpretation remains unresolved.
- **TX architecture (documented):** modem output directly modulates a
  fractional-N PLL. No Cartesian I/Q TX DAC pair is documented, and no native
  raw TX pin interface has been established on this chip. The SX1276 divider
  port is not an SX1262 pin-map or timing result.
- **Volatile microcode execution:** known and modified patches produced controlled
  version-marker changes; radio reset returned the stock version.
- **Partial ROM access:** `0610=10` exposes 16 KiB containing 8,192 low-16-bit
  instruction fragments. The expected six high opcode bits remain unobserved.
- **ROM-patch comparators:** four comparators redirect ROM execution to PRAM PCs
  `8000..8003`, preserving controlled register state. Execution comparisons work
  but do not constitute direct opcode recovery.

The observed version string `SX1261 V2D 2D02` is not a unique SX1262 product ID.
All results apply to one specimen and the tested states.

## Research status

The ADC/I/Q investigation and subsequent complete-ROM investigation are distinct.
No usable microcode-based I/Q acquisition or complete ROM dump was established.
Qualified ROM comparisons through `00df` include 208 accepted sets (87 singleton,
106 ambiguous, 15 empty), with 16 unresolved PCs. Those are execution observations,
not 208 recovered full instruction words.

The latest recorded ROM batch was interrupted at `00fa`; its cleanup is unverified.
This is an acquisition interruption, not evidence of a permanent chip fault.

## Documents

- [ADC decoding, RF controls and image folding](ADC_AND_IQ.md)
- [TX architecture and DAC scope](TX.md)
- [Experiment coverage and negative results](EXPERIMENTS.md)
- [Microcode access and verified instruction edits](MICROCODE.md)
- [Register and memory-access index](REGISTERS.md)
- [Reset and volatile-state findings](RESTORATION.md)
- [Evidence map](EVIDENCE.md) and [source references](SOURCES.md)
- [ROM recovery overview](dump/README.md), [detailed status](dump/STATUS.md),
  [ROM-patch primitives](dump/ROM_PATCH.md), [previous checkpoint](dump/RESULTS.md)
  and [complete-dump criteria](dump/FULL_DUMP_CRITERIA.md)
