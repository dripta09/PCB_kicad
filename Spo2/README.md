# Heart Rate & SpO₂ Monitor — Arduino Nano

A DIY pulse oximeter that measures **heart rate (BPM)** and estimates **blood oxygen level (SpO₂)** using an optical sensor, and shows the readings on a small OLED display.

> ⚠️ **Disclaimer:** This is an educational / hobby project — **not a medical device.** Do not use it for medical decisions or diagnosis.

---

## Features
- Measures heart rate (BPM) and estimated SpO₂
- Readings shown on a 0.96" OLED display
- 3 push buttons for user control
- Status LED
- Low-cost, built from common breakout modules

## Hardware Used

| Component | Purpose |
|-----------|---------|
| Arduino Nano V3.x | Main microcontroller — reads sensor, runs the code, drives the display |
| MAX30102 module | Optical pulse sensor (red + infrared LEDs and photodetector) |
| SSD1306 module | 0.96" I²C OLED display (128×64) |
| SW1–SW3 | Push buttons (menu / navigation) |
| R1–R3 (1 kΩ) + C1–C3 (100 nF) | Button pull-ups and filtering |
| D1 + R4 (1 kΩ) | Status LED |

## Wiring

Both the sensor and the display share the same I²C bus.

| Signal | Arduino Nano Pin |
|--------|------------------|
| MAX30102 SDA | A4 |
| MAX30102 SCL | A5 |
| SSD1306 SDA  | A4 (shared bus) |
| SSD1306 SCL  | A5 (shared bus) |
| Buttons SW1–SW3 | Digital pins (set in firmware) |
| Status LED      | Digital pin (set in firmware) |

## How It Works
1. Place your fingertip gently on the MAX30102 sensor window.
2. The sensor shines red and infrared light into the skin and measures the reflected light.
3. The Arduino processes this signal to calculate pulse rate and estimate SpO₂.
4. The results appear on the OLED display.
5. Buttons are used for control (functions depend on the firmware).

## Getting Started
1. Assemble the PCB and plug in the OLED and MAX30102 modules.
2. Upload the Arduino firmware to the Nano.
3. Power the board via the Nano's USB port or VIN.
4. Place a finger on the sensor and wait a few seconds for stable readings.

## Important Notes
- **Voltage check:** The bare MAX30102 chip is **not 5 V tolerant**. Use a breakout module that supports 5 V (with onboard regulator / level shifting), or adapt the design for 3.3 V.
- I²C pull-up resistors are usually included on the modules — verify before use.
- Keep the sensor window clean and shield it from ambient light for better readings.
- Results can be affected by finger position, movement, skin temperature, and lighting.

## License
This material is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license (CC-BY-NC-SA 4.0)

http://creativecommons.org/licenses/by-nc-sa/4.0/
