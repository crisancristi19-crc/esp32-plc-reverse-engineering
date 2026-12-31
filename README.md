# Reverse Engineering an ESP32 PLC Board

A 2-layer PCB for a small PLC based on the **ESP32-WROOM-32E**, designed in **KiCad 10**. The board is a recreation of a real commercial board, the IoTiX HA04.3rsi, made as a learning exercise in reverse engineering and PCB design. I also added a **USB-C port** for programming the ESP32.

![3D view of the board](images/kicad-3d-view.png)

## Original board vs. KiCad recreation

| Original board (top) | Original board (bottom) |
|---|---|
| ![Original board, top side](images/original-board-top.jpg) | ![Original board, bottom side](images/original-board-bottom.jpg) |

| Routed PCB in KiCad | 3D view in KiCad |
|---|---|
| ![Routed PCB layout](images/kicad-pcb-layout.png) | ![3D view of the board](images/kicad-3d-view.png) |

## Features

- **ESP32-WROOM-32E** with Wi-Fi and Bluetooth
- **16 isolated digital inputs** for 24 V signals, using LTV-247 optocouplers
- **16 isolated digital outputs**, low-side, 24 V / 100 mA, using LTV-357T optocouplers and BC817 transistors
- Inputs and outputs read and driven over I²C through two **PCF8575** I/O expanders
- **RS-485** interface (MAX3485) with 120 Ω termination
- **I²C extension on an RJ45 connector**, buffered by a TCA9517
- **12 V supply** with fuse, TVS and reverse-polarity protection, and an AP63300 buck converter to 3.3 V
- Expansion headers for SPI and UART, plus a JTAG header
- **USB-C programming port** (my addition)

## USB-C addition

The original board is programmed through a separate UART adapter. The added USB-C circuit lets the ESP32 be programmed with just a cable:

| Part | Role |
|---|---|
| USB-C receptacle (USB 2.0) | Connector, with 5.1 kΩ resistors on CC1 and CC2 |
| CH340C | USB-to-serial converter (no crystal needed) |
| USBLC6-2SC6 | ESD protection on D+ / D− |
| 0.5 A PTC fuse | Protects the USB port |
| 2 × BC817 | Auto-reset circuit: DTR/RTS drive EN and IO0, so no RESET or BOOT button is needed for flashing |

The USB-C port is used **only for programming**. The board must be powered from the 12 V input while flashing. The SS14 diode (D26) that would let the board run from USB is marked *do not populate*.

## Board

| | |
|---|---|
| Layers | 2 |
| Size | about 174 × 96 mm |
| Footprints | 229 |
| EDA tool | KiCad 10.0 |

## Schematic

The schematic has four sheets: **MAIN** (power supply, ESP32, RS-485, I²C extension, expansion headers), **16-input**, **16-Output** and **USB**.

📄 [Full schematic (PDF)](docs/schematic.pdf)

## Opening the project

1. Install [KiCad](https://www.kicad.org/) 10 or newer.
2. Download this repository (**Code → Download ZIP**) and unzip it.
3. Open `kicad/esp32-plc.kicad_pro`.

The custom symbols, footprints and 3D models are included in the `kicad` folder, so the project opens without extra libraries.

## Project structure

```
├── README.md
├── docs/
│   └── schematic.pdf
├── images/                         Photos of the original board and KiCad screenshots
└── kicad/
    ├── esp32-plc.kicad_pro         KiCad project
    ├── esp32-plc.kicad_pcb         PCB layout
    ├── *.kicad_sch                 Schematic sheets
    ├── esp32-plc-symbols.kicad_sym Symbol library
    ├── esp32-plc-footprints.pretty/  Footprint library
    └── 3d-models/                  STEP models for the 3D view
```

## Status

The board has not been manufactured. It exists only as a KiCad design.

## Disclaimer

This is an independent recreation made for learning purposes. It is not affiliated with or endorsed by IoTiX, and the original design belongs to its owners.
