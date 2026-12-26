<p align="center"><img src="https://raw.githubusercontent.com/mamun01eee/mamun01eee/main/assets/banner.svg" width="100%" alt="Abdullah Al Mamun: Power Sector and Industrial Electrical"/></p>

# From Generation to Home

### The Bangladesh power system, generation to consumer

By [Abdullah Al Mamun](https://github.com/mamun01eee), Meherpur, Bangladesh. Live interactive diagrams: [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

## Overview

A single-line journey of electricity in Bangladesh: generation, step-up, PGCB primary transmission, grid and distribution substations, distribution transformer, four-wire secondary distribution, meter and main switch, and finally the home at 230 V. Voltage is stepped up for the long journey and stepped down in stages until it is safe to use.

## FIG. 01: From Generation to Home: Bangladesh Power System

![From Generation to Home: Bangladesh Power System diagram](diagrams/fig-01-from-generation-to-home-bangladesh-power-system.svg)

The single-line journey of electricity: generation → primary transmission → secondary transmission → primary distribution → secondary distribution → the home. Voltage is stepped up for the long journey and stepped down in stages until it is safe to use at 230 V.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Generation | 11-15.75 kV · 50 HZ | Alternator terminal voltage at the power station. |
| Step-Up Transformer | GENERATING STATION | Raises voltage to transmission level: 400 kV backbone, with 230 kV and 132 kV as the next steps down. |
| Primary Transmission | PGCB NATIONAL GRID | Bulk power over long distances at 400 / 230 / 132 kV. |
| Grid Substation | 132/33 kV | Steps transmission voltage down to 33 kV sub-transmission. |
| Distribution Substation | 33/11 kV TRANSFORMER | Its own transformer steps 33 kV down to 11 kV primary distribution feeders. |
| Distribution Transformer | 11 kV / 400 V | Pole or pad transformer near the load, output 400 V three-phase. |
| Secondary Distribution | 400 V · 3-PHASE 4-WIRE | Three phases plus neutral: single-phase homes take phase-to-neutral 230 V. |
| Meter & Main Switch | SERVICE LINE | Energy meter and main switch where the supply enters the building. |
| Home Loads | 230 V SINGLE-PHASE | Phase-to-neutral supply through the home distribution board with MCB/RCCB protection. |

### Sequence and checks

- **Step up first:** generation voltage is raised so the same power travels at lower current: line loss falls with I²R (P = √3 · V · I · cos φ).
- **Intermediate steps:** 400 kV backbone steps down through 230 kV and 132 kV before the grid substation output at 33 kV.
- **Step down in stages:** grid substation → distribution substation → distribution transformer, until 400 V three-phase / 230 V single-phase is safe for homes.
- **Last metres matter:** service line, energy meter and main switch, then the home board.

### Voltage-level ladder: Bangladesh

| Stage | Voltage | Notes |
| --- | --- | --- |
| Generation | 11-15.75 kV · 50 Hz | Alternator terminal voltage |
| Primary transmission | 400 / 230 / 132 kV | PGCB national grid |
| Secondary transmission | 33 kV | Grid substation output (sub-transmission) |
| Primary distribution | 11 kV | Distribution substation feeders |
| Secondary distribution | 400 V, 3-phase 4-wire | Distribution transformer output, 11 kV / 400 V |
| House supply | 230 V single-phase | Phase-to-neutral, through meter and main switch |

## Related

- All 30 electrical projects: https://github.com/mamun01eee/electrical-projects
- Live portfolio: https://mamun01eee.github.io/abdullah-al-mamun-portfolio/
- GitHub profile: https://github.com/mamun01eee
- LinkedIn: https://www.linkedin.com/in/abdullah-al-mamun-842561458
- Email: mamun01eee@gmail.com
