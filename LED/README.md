# 3-Channel LED Indicator Board

A minimal PCB with three LEDs, each driven through its own current-limiting resistor, connected via a 4-pin male header. Designed to plug directly into a microcontroller (Arduino, ESP32, Raspberry Pi, etc.) to act as simple status indicators.

## Components
| Ref | Part | Purpose |
|-----|------|---------|
| J1 | 4-pin male header | Signal input (×3) + GND |
| R1–R3 | Resistors | Current limiting for each LED |
| D1–D3 | LEDs | Indicators |

## Wiring
| Header Pin | Connects To |
|------------|-------------|
| 1 | LED 1 (via R1) |
| 2 | LED 2 (via R2) |
| 3 | LED 3 (via R3) |
| 4 | GND (common for all LEDs) |

## Usage
Connect the header to three GPIO pins and GND, then drive each pin HIGH to light the corresponding LED.

## Notes
- Resistor value depends on supply voltage — use ~330 Ω for 5 V, ~150–220 Ω for 3.3 V (standard LED, ~10–15 mA).
- Double-check LED polarity before soldering (anode toward the resistor, cathode to GND).
