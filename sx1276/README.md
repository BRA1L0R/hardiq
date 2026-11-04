# SX1276

## Findings

- **Paired RF I/Q:** LoRa RX with `RegDioMapping2=0x04` exposes one-bit streams
  on DIO1/DIO2. Signed frequency tracking, quadrature, two independent tones,
  relative amplitude and source-off controls passed.
- **SPI boundary effect:** read bursts crossing `0x7f` overwrite FIFO with MOSI
  dummy bytes; this does not establish extended register memory.
- **Undocumented state:** image calibration changes reserved receive-chain values.
  Their coefficient/sample interpretation is unresolved.
- **Banking and aliases:** independent HF/LF storage and an FSK bitrate-MSB alias
  at LoRa address `0x02` were write-tested.
- **Conditional control:** `0x36` changes whether low bits of `0x3a` accept software
  writes, consistent with the published high-bandwidth sensitivity workaround.
- **Additional pins:** DIO5 is ordinary programmable CLKOUT. No additional ADC bit
  was established on DIO4 or DIO5.

`RegVersion=0x12` was observed repeatedly; it does not uniquely identify the
product. Results cover one specimen. The native ADC clock, exact tap, quantizer
completeness, gain-state history and cold-power-up reproducibility remain unresolved.

## Documents

- [Investigation and quantitative RF proof](INVESTIGATION.md)
- [Signal acquisition and reconstruction](CAPTURE.md)
- [Additional DIO and clock controls](DIO_REVISIT.md)
- [Register findings index](REGISTERS.md)
- [Evidence groups and references](EVIDENCE.md)
