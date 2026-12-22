# STM32F4 Flight Controller PCB

A custom flight controller PCB based on the STM32F405, designed for research.

> **Warning:** Experimental hardware. Check the board for shorts before powering it, and remove the propellers during bench testing.

## Main Components
| Function | Part |
|---|---|
| MCU | STM32F405RGTx |
| IMU | BMI270 |
| Flash memory | W25Q128JVPIQ |
| Buck converter | TPS54331 |
| 3.3 V regulator | MIC5219-3.3 |
| 1.8 V regulator | ME6211C18 |
| USB ESD protection | USBLC6-2SC6 |
| Crystals | 8 MHz and 32.768 kHz |

## Connections
- USB-C
- 4 motor pads (M1 to M4)
- 2 serial ports (TX1/RX1, TX3/RX3)
- I2C (SCL1/SDA1)
- SWD test points

## Files
- `bom.csv`: bill of materials
- Schematic and PCB layout design files
