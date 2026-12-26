# SUZ-HELICHARGE

**One USB-C PD brick in, three always-on 5 V USB-C ports out.** Built to charge three RC helicopter packs at once.

![SUZ-HELICHARGE v0.1 board](images/hero.jpg)

> [!WARNING]
> The outputs are **not USB-C compliant**. They supply 5 V all the time, whether or not anything is plugged in. Never connect an output to a charger, a power bank, a laptop or anything else that can supply power.

## Why

The batteries for the RC ERA C123 (a small EC135) charge over USB-C. Just not from USB-C chargers.

The packs have a USB-C socket but no CC pull-down resistors, so a proper USB-C charger never sees a device and never switches the power on. They only charge through an A-to-C cable or from a "dumb" USB-C brick, and nobody advertises those.

Each pack is good for about 15 minutes in the air. Charging three at once would take three dumb bricks, so this board does it from one ordinary PD brick instead.

## How it works

```mermaid
flowchart LR
    IN[USB-C PD input] --> PD[TPS25730<br/>PD sink, asks for 9 V]
    PD --> BUCK[SiC437A<br/>buck, 9 V to 5 V]
    BUCK --> L1[TPS2553<br/>limiter 1] --> O1[USB-C out 1]
    BUCK --> L2[TPS2553<br/>limiter 2] --> O2[USB-C out 2]
    BUCK --> L3[TPS2553<br/>limiter 3] --> O3[USB-C out 3]
```

The first plan was a plain 5 V pass-through. Then I measured the packs: 600 to 1000 mA each. Three of those can pull 3 A at 5 V, which is everything a standard USB-C source will give at that voltage, with nothing to spare. So the board takes 9 V in and makes its own 5 V.

## Specifications

| | |
| --- | --- |
| Input | USB-C PD, 9 V. Falls back to 5 V if that's all the source has |
| Outputs | 3 × USB-C, 5 V, always on |
| Current limit | About 0.96 A nominal per port (TPS2553, 27 kΩ on ILIM) |
| Recommended brick | 27 W or more (9 V at 3 A), which is what the PD sink asks for. A 20 W brick may still work, but expect `DUMDUM` to blink |
| Fuse | v0.1: 4 A, 5×20 mm. v0.2: 2920L330/24GR resettable PPTC |
| PD sink | TPS25730DREFR |
| Buck converter | SIC437AED-T1-GE3 |
| Port limiters | 3 × TPS2553DBVR |
| Connectors | 6-pin USB-C receptacles (power and CC only, no data) |

## LEDs

| LED | Meaning |
| --- | --- |
| `5V` | The 5 V output rail is up |
| `FLT1` to `FLT3` | Fault on that port: over-current or over-temperature |
| `DUMDUM` (`PWR` on v0.2) | Blinking: the source can't offer 9 V at 3 A. It may be running from 5 V, or from 9 V at lower current |

There is no charge indicator on the board. The packs have their own.

## Using it

1. Plug a USB-C PD brick into the input.
2. Connect up to three packs to the outputs with USB-C to USB-C cables.
3. Watch the lights on the packs to see when they're done.

If `DUMDUM` is blinking, the board still charges, but three packs may be more than the brick can feed. Charge fewer at a time or use a brick that can supply 9 V at 3 A.

This board only supplies 5 V. The charging itself is handled inside the packs, so it is not a charger for bare LiPo cells.

## Building one

Have it assembled. My hot plate and I produced two boards' worth of solder bridges and rework damage before I gave up and ordered two from JLCPCB (Standard PCBA). Both of those worked.

If you do build by hand, the TPS25730 and the SiC437A are the parts to worry about. Check around both for bridges before applying power.

## Status

| Version | State |
| --- | --- |
| v0.1 | Built and working. **Order this one** |
| v0.2 | Designed, never built or tested |

> [!CAUTION]
> The v0.2 files are included for reference. Nobody has built that version yet, so if you order it, you are the test.

v0.2 replaces the bulky 5×20 mm fuse holder with a resettable PPTC (2920L330/24GR), which makes the board about 20% smaller. It also renames `DUMDUM` to the more dignified `PWR`. Neither change makes it charge any better, and v0.1 does the job, so the project is complete as it stands.

## Safety

This board is used around lithium batteries. Don't leave packs charging unattended, and don't charge damaged or swollen ones. The design comes with no warranty of any kind. Build and use it at your own risk.

## Licence

© 2026 Suzuran. The hardware design is released under the [CERN Open Hardware Licence Version 2 - Permissive](https://ohwr.org/cern_ohl_p_v2.txt) (CERN-OHL-P-2.0).

Build it, change it, sell it. You don't need to ask. Keep the copyright and licence notices with the design, and if you share a modified version, say that you changed it.

**The name and logo are separate.** SUZURAN is a registered UK trade mark, and the Suzuran name and logo are not covered by the licence, even though they appear in the design files.

- **Making the board as published, for yourself:** leave the name and logo on. That's fine.
- **Selling boards, or changing the design:** take the Suzuran name and logo off the silkscreen first. Saying "based on SUZ-HELICHARGE by Suzuran" in your documentation is welcome.

---

Designed by [Suzuran](https://suzuran.uk).
