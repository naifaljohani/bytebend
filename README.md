# Bytebend

KiCad hardware designs for a base board that takes either a Microchip Curiosity Nano or an Arduino Nano, plus a set of plug-in application boards.

<p align="center">
  <img src="docs/boards.jpg" alt="Assembled base board with the 7-segment, analog, digital and EEPROM application boards, a Curiosity Nano and an Arduino Nano" width="450">
</p>

## Boards

### Base board

- Takes a Microchip Curiosity Nano (for example the PIC16F18446) or an Arduino Nano. The Arduino Nano header is labelled with the PIC pin each Arduino pin connects to.
- DC barrel-jack input: up to 16 V with a Curiosity Nano, 12 V with an Arduino Nano.
- On-board regulators (U2, and a MIC5205 3.3 V LDO as U3). Jumper headers select the supply: `POWER_IN`, `5V_IN`, `3.3V_IN`, `R_MIC5205`, `V_OUT` (5 V / 3.3 V), `ADC5V` and `ADC3.3V`.
- A mikroBUS-style socket for the application boards: AN, RST, CS, SCK, MISO, MOSI, +3.3 V, GND on one side, and PWM, INT, RX, TX, SCL, SDA, +5 V, GND on the other.

### Application boards

| Board | Folder | Parts |
|---|---|---|
| 7-segment | `7-seegment/` | 4-digit 7-segment display, BC847 digit-driver transistors (Q1–Q4), segment resistors |
| Analog | `ANALOGE/` | LM35 temperature sensor and an LDR light sensor, each with a resistor |
| Digital | `DIGITAL/` | 3 push buttons (SW1–SW3) and 3 RGB LEDs |
| Serial | `SERIAL/` | 8-pin I2C EEPROM with two resistors (R1, R2), plus an LM35 footprint |

## Layout

```
BAIS BOARD FOR Curiosity Nano/
├── BAIS BOARD FOR Curiosity Nano/     Base board
│   ├── logo.pretty/, USERLIB.pretty/  Project footprint libraries
│   └── gerb_bais/                     Gerber and drill files
└── application boards/basic apps/
    ├── 7-seegment/                    7-segment display board
    ├── ANALOGE/                       Analog sensor board
    ├── DIGITAL/                       Buttons and RGB LEDs board
    └── SERIAL/                        I2C EEPROM board
```

Each application board folder holds its schematic (`.sch`), PCB (`.kicad_pcb`), project-specific symbol (`.lib` / `.dcm`) and footprint (`.pretty`) libraries, and a Gerber output folder ready for fabrication.

## Opening the designs

Open the `.pro` / `.kicad_pro` file of a board in KiCad. The `*-cache.lib` files are kept so the schematics open with the right symbols on any machine.

KiCad backups, caches and archived copies of the Gerbers are excluded via `.gitignore`.

## License

Copyright Naif Aljohani.

Licensed under [CERN-OHL-P-2.0](LICENSE).
