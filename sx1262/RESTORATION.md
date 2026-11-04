# SX1262 reset and volatile-state findings

## Verified behavior

Custom PRAM execution was volatile: hardware reset repeatedly returned the version
to `SX1261 V2D 2D02`. This does **not** prove physical PRAM erasure or initialized
data RAM. To establish cleared PRAM, the historical control wrote zeros to all
8,192 bytes and required complete readback equality.

At the closed ADC/I/Q checkpoint, recorded values were:

| Item | Recorded result |
| --- | --- |
| PRAM SPI `8000..9fff` | 8,192 bytes, all zero and readback-verified |
| Version | `SX1261 V2D 2D02` |
| `0610` | `00` |
| `0580..0587` | `00 00 00 00 00 00 00 1f` |
| `08ac` | `94` |
| `08b6..08b7` | `0a 4c` |
| `088f..0891` | `0c 00 00` |
| Status | `a2`, mode 2, standby RC |
| Device errors after clear | `0000` |
| SDR source | Off |

Mode is extracted as `(status >> 4) & 7`; status bit 7 is not part of that field.
The all-zero PRAM readback had SHA-256
`9f1dcbc35c350d6027f98be0f5c8b43b42ca52b7604459c0c42be3aa88913d47`.

An initial strict error check found `0020`, the XOSC-start error latch. The final
control recorded it, issued documented ClearDeviceErrors `07 00 00`, then verified
zero while remaining in standby. Reset-default standby is not proof of configured
external-clock startup; no RX/TX validation was part of that cleanup.

## Chronology matters

The ADC/I/Q clean checkpoint was recorded at 17:04:34 UTC on 2026-11-04. A later
ROM checkpoint at 18:10:59 UTC again recorded cleared PRAM, stock version, standby
and zero errors. Subsequent ROM work continued.

The final recorded batch was interrupted during `00fa` and its cleanup could not
be verified. Earlier clean checkpoints do not establish state after that event.
See [latest ROM status](dump/STATUS.md#current-state). The interruption alone does
not demonstrate a chip malfunction or permanent state change.
