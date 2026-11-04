# Open questions and corrected interpretations

## SX1276

- Native ADC bit clock, complete quantizer format, internal tap and noise-transfer
  order remain unresolved. Paired I/Q is established, not lossless native capture.
- `0x58=e8` coincided with the first clear proof, but later `e0` also passed.
  A single necessary enable bit was not identified.
- Receive-gain/state history remains unexplained. Cold-power-up reproducibility
  was not established; radio resets alone do not resolve retained analog state.
- DIO5 is programmable CLKOUT, not a proven native ADC clock. No additional
  ADC bit was established on DIO4.
- Faster acquisition improved measured filtered noise by approximately 2.6 dB;
  it did not prove native-bit completeness or an intrinsic chip sensitivity gain.
- Calibration-responsive registers are not decoded I/Q correction coefficients.
  Sleep/standby write differences do not isolate clock gating.
- SPI reads crossing `0x7f` modify FIFO; they are not a second register bank.

## SX1262 ADC / I/Q

- The validated two-bit route provides one real ADC, not two physical channels.
  RF-image rejection is approximately 0.295 dB despite DSP-generated quadrature.
- Binary-interleaved quadrature lacks a validated amplitude-preserving multibit
  interpretation; the second pin's bit significance remains unknown.
- Early approximately 8 MHz clock estimates were aliases of approximately 32 MHz.
  `54`/`57` selectors suppress BUSY, losing ordering or magnitude information.
- Post-routing SPI readbacks can be invalid when MISO carries debug output.
- No complete second physical ADC route or continuous acquisition was established.
  Microcode acquisition attempts did not establish usable paired I/Q.

## SX1262 microcode

- The verified dump is 16,384 bytes: 8,192 **low-16-bit fragments**, not complete
  22-bit instructions. Six expected opcode bits remain unobserved.
- Qualified `0000..00df` coverage has 208 accepted execution comparisons:
  87 singleton, 106 ambiguous and 15 unexplained empty sets; 16 PCs unresolved.
  These are not 208 directly recovered instruction words.
- At `1cb3`, the proposed `0cbcee` encoding is rejected by execution controls.
- Reset does not initialize all RAM. Explicitly seeding `009b` explains selected
  state-dependent signatures but does not rehabilitate default-state failures.
- Serial test entry remains unvalidated after 17,280 distinct 24/32-bit framing
  cases. Program-prefetch artifacts are not the missing ROM opcode plane.
- A measurement-system interruption at `00fa` left the last batch incomplete and
  cleanup unverified. It is not evidence of a chip non-capture or permanent fault.

These are unresolved research questions, not instructions to operate hardware.
