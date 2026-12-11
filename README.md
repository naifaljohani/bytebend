# bytebend

KiCad hardware designs for a base board built around a Microchip Curiosity Nano, plus a set of plug-in application boards.

<p align="center">
  <img src="docs/base-board.png" alt="Base board render: DC input and regulators, mikroBUS socket, Curiosity Nano and Arduino Nano headers" width="250">
</p>

## Layout

```
BAIS BOARD FOR Curiosity Nano/
├── BAIS BOARD FOR Curiosity Nano/   Base board for the Curiosity Nano
│   ├── logo.pretty/, USERLIB.pretty/  Project footprint libraries
│   └── gerb_bais/                     Gerber and drill files
└── application boards/basic apps/
    ├── 7-seegment/   4-digit 7-segment display board
    ├── ANALOGE/      Analog application board
    ├── DIGITAL/      Digital I/O board (push buttons, RGB LED)
    └── SERIAL/       Serial communication board
```

Each application board folder holds its schematic (`.sch`), PCB (`.kicad_pcb`), project-specific symbol (`.lib` / `.dcm`) and footprint (`.pretty`) libraries, and a Gerber output folder ready for fabrication.

## Opening the designs

Open the `.pro` / `.kicad_pro` file of a board in KiCad. The `*-cache.lib` files are kept so the schematics open with the right symbols on any machine.

KiCad backups, caches and archived copies of the Gerbers are excluded via `.gitignore`.
