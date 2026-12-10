# USB to UART Converter 🔌

A compact, reliable, and modern **USB to UART (Serial) Converter** based on the popular **Silicon Labs CP2102N** bridge IC with a **USB Type-C** connector. This board enables seamless communication between a computer (USB) and any microcontroller or embedded system that uses UART serial communication.

---

## 📖 Introduction

A **USB to UART converter** (also called a **USB-to-Serial adapter**) is one of the most essential tools in any embedded systems developer's toolkit. Modern computers no longer come with legacy RS-232 serial ports, but countless microcontrollers, modules, and embedded devices still rely on UART (Universal Asynchronous Receiver/Transmitter) for communication, programming, and debugging.

This converter bridges that gap by appearing as a **virtual COM port** on your computer, allowing you to send and receive serial data over USB.

### 🎯 Common Use Cases

- 💻 **Programming microcontrollers** (ESP8266, ESP32, ATmega, STM8, STM32 bootloader, etc.)
- 🐞 **Debugging and logging** via serial console
- 📡 **Communicating with modules** (GPS, GSM, Bluetooth, LoRa, RFID)
- 🖥️ **Interfacing with Raspberry Pi / BeagleBone** serial console
- 🔧 **AT command interface** for Wi-Fi/BT modules
- 🛠️ **Firmware flashing** for routers, IoT devices, and development boards

With a **USB Type-C connector**, this board is future-proof and works with modern laptops, phones, and cables.

---

## ⚙️ How It Works

At the heart of the board is the **CP2102N** — a single-chip USB-to-UART bridge from Silicon Labs.

1. The **USB Type-C port** connects to a host computer, providing 5V power and USB data lines (D+, D−).
2. The **CP2102N** handles the USB protocol internally and converts the data stream into standard UART signals (TX, RX).
3. The **virtual COM port driver** on the host OS makes the device appear as a regular serial port (e.g., `COM3` on Windows or `/dev/ttyUSB0` on Linux).
4. **TX and RX LEDs** blink to indicate active data transmission.
5. The **RST pin** allows the connected microcontroller to be reset externally.

---

## 🧰 Features

- ✅ **USB Type-C** connector (reversible, modern)
- ✅ **CP2102N** USB-to-UART bridge (reliable, widely supported)
- ✅ **Plug and play** — drivers available for Windows, macOS, and Linux
- ✅ **TX / RX activity LEDs** for visual data indication
- ✅ **Power indicator LED**
- ✅ **ESD protection** on USB data lines
- ✅ **Breakout pins:** VBUS, GND, TX, RX, RST
- ✅ **Compact PCB** with clear labeling
- ✅ Supports baud rates up to **3 Mbps**
- ✅ Compatible with **CC1/CC2** pull-down resistors for Type-C power negotiation

---

## 📐 Schematic Overview

The design consists of three main sections:

```
[USB Type-C Connector] → [CP2102N Bridge IC] → [External UART Header]
         ↓                         ↓
   ESD Protection            TX / RX LEDs
```

### Key Design Highlights
- **5.1 kΩ CC resistors (R1, R2)** on CC1/CC2 pins for proper USB Type-C 5V power negotiation.
- **ESD protection diodes (D1, D2, D3)** on VBUS, D+, and D− for electrostatic discharge protection.
- **10 kΩ pull-up (R3)** on the RST pin for stable reset operation.
- **100 nF decoupling capacitors (C1, C2, C3, C4)** for stable power delivery.
- **LED indicators** for power, TX, and RX activity with 1 kΩ current-limiting resistors.

---

## 🧾 Bill of Materials (BOM)

| Reference      | Component         | Value / Part No.             | Qty | Description                                |
|----------------|-------------------|------------------------------|-----|--------------------------------------------|
| U1             | IC                | CP2102N-A0x-xQFN28           | 1   | USB-to-UART Bridge IC                      |
| J1             | USB Connector     | USB Type-C (USB 2.0, 16-pin) | 1   | USB Type-C Receptacle                      |
| J2             | Header            | 1×5 Pin Header               | 1   | UART breakout (GND, VBUS, RX, TX, RST)     |
| R1, R2         | Resistor          | 5.1 kΩ                       | 2   | USB Type-C CC pull-down                    |
| R3             | Resistor          | 10 kΩ                        | 1   | RST pull-up                                |
| R4, R5, R6, R7 | Resistor          | 1 kΩ                         | 4   | LED current-limiting                       |
| C1, C2, C3, C4 | Capacitor         | 100 nF                       | 4   | Decoupling capacitors                      |
| D1, D2, D3     | ESD Diode         | LESD5D5.0CT1G                | 3   | ESD protection on USB lines                |
| D4, D5         | LED               | SMD LED (0603/0805)          | 2   | TX / RX activity indicators                |

---

## 🔌 Pinout — External UART Header (J2)

| Pin | Signal | Description                              |
|-----|--------|------------------------------------------|
| 1   | GND    | Ground reference                         |
| 2   | VBUS   | +5V output from USB (for powering MCUs)  |
| 3   | RX     | UART Receive (connect to TX of target)   |
| 4   | TX     | UART Transmit (connect to RX of target)  |
| 5   | RST    | Reset output (active low)                |

> ⚠️ **Important:** TX of this board connects to **RX of your target device**, and RX connects to **TX of your target device** (crossover connection).

> ⚠️ **Voltage Note:** This board operates at **3.3V logic level** on TX/RX (CP2102N output). It is **5V tolerant** on inputs, but do not connect directly to 5V logic-only targets without level shifting if needed.

---

## 🖼️ PCB Layout

The PCB is a compact **2-layer design** created in **KiCad**, featuring:

- **SMD components** for a sleek, compact form factor
- **USB Type-C connector** on one end
- **5-pin UART breakout header** on the opposite end
- **Mounting holes** for secure installation
- Clear **silkscreen labels** for all breakout pins (GND, VBUS, RX, TX, RST)

---

## 🛠️ Assembly Instructions

1. **Start with the CP2102N (U1)** — the QFN28 package. Use a hot-air station or reflow method. Ensure the exposed thermal pad is well-soldered to GND.
2. **Solder the SMD passive components:**
   - Resistors (R1–R7)
   - Capacitors (C1–C4)
   - ESD diodes (D1, D2, D3) — observe polarity
3. **Solder the LEDs (D4, D5)** — observe polarity.
4. **Solder the USB Type-C connector (J1)** — careful alignment is critical.
5. **Solder the 5-pin header (J2)** for the UART breakout.
6. **Visually inspect** under magnification for solder bridges, especially on the QFN and USB-C pins.
7. **Test continuity** between VBUS and GND (should NOT be shorted).

---

## 💻 Driver Installation

The CP2102N is widely supported:

### Windows
- Drivers are typically installed automatically via Windows Update.
- Manual driver download: [Silicon Labs CP210x VCP Drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

### macOS
- Download the macOS VCP driver from the Silicon Labs website.

### Linux
- Drivers are built into the Linux kernel (no installation required).
- Device appears as `/dev/ttyUSB0` (or similar).

---

## 🚀 Usage

1. **Plug the board into your computer** using a USB Type-C cable.
2. The **power LED** will light up.
3. On your computer, identify the new COM port:
   - **Windows:** Device Manager → Ports (COM & LPT)
   - **Linux/macOS:** `ls /dev/tty*`
4. **Wire the UART header** to your target device:
   ```
   Converter TX   →  Target RX
   Converter RX   →  Target TX
   Converter GND  →  Target GND
   Converter VBUS →  Target VCC (optional, if powering from USB)
   ```
5. **Open a serial terminal** (PuTTY, Tera Term, minicom, Arduino Serial Monitor, etc.) and select the correct COM port and baud rate.
6. **Begin communication!** TX/RX LEDs should blink during data transfer.

---

## ⚡ Specifications

| Parameter               | Value                            |
|-------------------------|----------------------------------|
| USB Connector           | USB Type-C (USB 2.0 Full Speed)  |
| Interface IC            | CP2102N                          |
| Logic Level             | 3.3V (5V tolerant inputs)        |
| Max Baud Rate           | 3 Mbps                           |
| Power Supply            | 5V via USB                       |
| VBUS Output Current     | Up to ~500 mA (USB limit)        |
| Operating Temperature   | −40°C to +85°C                   |
| Supported OS            | Windows, macOS, Linux, Android   |

---

## 🧪 Troubleshooting

| Issue                              | Possible Cause                        | Solution                                       |
|------------------------------------|---------------------------------------|------------------------------------------------|
| Board not detected                 | Missing driver / bad cable            | Install CP210x driver; try a data-capable cable|
| LED doesn't light up               | USB-C CC resistors missing/wrong      | Verify R1, R2 = 5.1 kΩ                         |
| No data on serial terminal         | TX/RX swapped                         | Swap TX and RX wires                           |
| Garbled characters                 | Baud rate mismatch                    | Match baud rate on both ends                   |
| Target device not powered          | VBUS not connected                    | Connect VBUS to target VCC                     |
| Short circuit / board heats up     | Solder bridge on QFN or USB-C         | Inspect and rework soldering                   |

---

## 📜 License

This project is released under the **MIT License** — free to use, modify, and distribute.

Designed with ❤️ using **KiCad**.

If you find this project useful, please consider giving it a ⭐ on GitHub!
