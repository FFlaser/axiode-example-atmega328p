# ATmega328P board

An example project for [Axiode](https://axiode.app): a small ATmega328P microcontroller board with USB-C for power and data, a USB to serial chip and two rows of pin headers, on two layers.

## Open it

1. Clone this repository or download it as a ZIP file.
2. Open the folder as a project in Axiode 0.8.0 or newer.

| File | What it is |
|---|---|
| `schematic-atmega328p.axd` | the schematic, with the parts table and notes |
| `board-atmega328p.axd` | the two-layer board |
| `build.axb` | makes the Gerber, drill, assembly and PDF files in `out/` |

## Program it

A new ATmega328P has no bootloader and runs at 1 MHz. Load a bootloader for a 16 MHz crystal through J2 first, with an ISP programmer. After that, programs can be loaded over USB: U2 turns USB into a serial port, and its DTR pin resets U1 when an upload starts.

## Connectors

| Connector | Pins 1 to 14 |
|---|---|
| J3 | D0, D1, D2, D3, D4, D5, D6, D7, D8, D9, D10, D11, D12, D13 |
| J4 | 5V, GND, RESET, A5, A4, A3, A2, A1, A0, A7, AREF, A6, 5V, GND |

J2 is the usual 6-pin ISP connector: D12 (MISO), 5V, D13 (SCK), D11 (MOSI), RESET, GND.

D0 to D7 are PD0 to PD7, D8 to D13 are PB0 to PB5, and A0 to A5 are PC0 to PC5. A6 and A7 are analog inputs only. The yellow LED D2 is on pin D13, and the green LED D1 shows that the board has power.

## Parts

| Designator | Value | Package | Part number |
|---|---|---|---|
| U1 | ATmega328P | TQFP-32 | ATMEGA328P-AU |
| U2 | CH340C | SOIC-16 | CH340C |
| Y1 | 16 MHz | 3225 | X322516MLB4SI |
| J1 | USB-C, 16 pins | SMD | UJ20-C-H-G-SMT-2A-P16-TR |
| J2 | 2x03 pin header | 2.54 mm | 61300621121 |
| J3, J4 | 1x14 pin header | 2.54 mm | 61301411121 |
| SW1 | reset button | 6x6 mm SMD | TS04-66-73-BK-160-SMT |
| F1 | 0.5 A, resettable | 1206 | JK-nSMD050-13.2 |
| C1 | 10u | 0805 | CL21A106KAYNNNE |
| C2 to C7, C10 | 100n | 0603 | CC0603KRX7R9BB104 |
| C8, C9 | 12p | 0603 | any C0G |
| R1, R2 | 5k1 | 0603 | 0603WAF5101T5E |
| R3, R4, R6, R7 | 1k | 0603 | 0603WAF1001T5E |
| R5 | 10k | 0603 | 0603WAF1002T5E |
| D1 | green LED | 0805 | KT-0805G |
| D2 | yellow LED | 0805 | KT-0805Y |

## Use

This is an example for learning. Not for commercial use.
