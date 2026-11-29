# Parts to order

First order: a bench setup, one rebuilt candle and the hub. Every part is ordered from AliExpress, so search terms are given. Customs and VAT may apply on arrival, so everything goes in one order.

| Part | Qty | Search term | What it does |
|---|---|---|---|
| CC1101 868 MHz module | 6: 3 castellated boards for the candles and 3 header-pin boards from a second seller for bench and hub | "CC1101 868MHz module" | The sub-GHz radio. It sleeps and wakes itself to listen for the network's sync word. Many listings are 433 MHz, so check the stated frequency. A listing without a pinout picture needs its pads mapped with continuity before power is applied. |
| PY32F002AW15S6TU (SOP16) | 4 | "PY32F002AW15S6TU" | The candle's MCU. It runs the core logic, talks to the CC1101 over SPI, drives the LED and reads the battery. It runs down to about 2 V. SOP16 has 1.27 mm pitch, so it is hand-solderable, and it has pins for SPI, the wake line, the LED and SWD. The SOP8 variant has too few pins and the QFN16 is hard to solder by hand. |
| PY32F002A mini development board (PY32F002AF15P, TSSOP20) | 2 | "PY32F002A mini development board" | Bring-up board with SWD header, reset button and all 18 GPIOs broken out. It carries a Type-C input, a 3.3 V regulator and likely a power LED, so it is for the bench and not for the candles. Its listing says it is flashed with a DAP emulator at up to 500 kHz. |
| SOP16-to-DIP adapter board | 4 | "SOP16 to DIP adapter" | Mounts the SOP16 chip on a pitch that fits a breadboard or perfboard. |
| CMSIS-DAP (DAPLink) debug probe | 1 | "CMSIS-DAP DAPLink debugger SWD" | Flashes the PY32 over two-wire SWD, used with pyOCD. One PY32F002A core board's notes say ST-Link is not supported, so the ST-Link clone is left off until its support is confirmed. Verify that pyOCD has a PY32F002A target before ordering in volume. |
| Dupont jumper wires, male-male and male-female | 1 set | "dupont jumper wire kit" | Bench wiring on the breadboards already owned. |
| Thin silicone hookup wire, 28-30 AWG | 1 set | "30AWG silicone wire" | Short leads between the radio, MCU, LED and battery contacts inside the shell. |
| Small perfboard | 1 pack | "small perfboard 2x8cm" | Compact mounting for the MCU, the LED transistor and a few passives. |
| Heat shrink assortment | 1 | "heat shrink tubing kit" | Insulating the leads inside the shell. |
| Logic analyzer, 8-channel | 1 | "USB logic analyzer 24MHz 8 channel" | Debugging the SPI link to the CC1101. |

Order only if the wick LED test requires it:
- Warm-white LED, 3 mm, 2200 K ("3mm warm white LED 2200K"), 20 pieces: a replacement if the wick LED flickers by itself and cannot be dimmed.
- AO3400A MOSFET, SOT-23 ("AO3400A"), 10 pieces: only if a TO-92 transistor from stock does not fit.

## Already on hand

Listed in the DIY parts inventory, so none of it is ordered:
- UNI-T UT133B multimeter, with a 600.0 µA DC current range at 0.1 µA resolution.
- A variable DC bench power supply, which stands in for the NiMH cells at 2.4 V on the bench.
- A soldering iron, helping-hands clip and a soldering kit, and a cordless glue gun.
- ESP32-C3 Super Mini and ESP32 DevKit boards, either of which serves as the hub.
- A full range of 1/4 W resistors (including the 100 ohm for the wick LED test) and ceramic and electrolytic capacitors for supply decoupling.
- TO-92 NPN transistors (BC337, 2N2222A, S8050) that can switch the LED from the MCU pin through a base resistor, to be verified on the bench, and an IRLZ44N logic MOSFET for bench tests.
- 5 mm white LEDs for bench tests.

Not recorded in the inventory but owned: several breadboards (one with rows A-J and 60 columns) and a stock of small switches, any SPST one of which serves as the battery cut.

Left off the list:
- A µA meter, a regulator, battery holders and an ESP32 board.
