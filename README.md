# Servo Motor Tester 🎛️

A simple, compact, and reliable **Servo Motor Tester** built around the classic **NE555 timer IC**. This device generates a variable PWM signal to manually control and test the full range of motion of hobby servo motors without the need for a microcontroller or programming.

---

## 📖 Introduction

A **Servo Motor Tester** is an essential tool for hobbyists, engineers, and robotics enthusiasts working with RC servos. Servo motors are widely used in:

- 🤖 **Robotics** (robotic arms, grippers, walking robots)
- ✈️ **RC Vehicles** (airplanes, cars, boats, drones)
- 🎯 **CNC and Automation** (pan-tilt mechanisms, actuators)
- 🏠 **Home Automation** (smart blinds, locks, valves)
- 🎥 **Camera Gimbals** and animatronics

Before integrating a servo into a project, it's important to verify:
- Whether the servo is working correctly
- Its full range of motion (0° to 180°)
- Its center (neutral) position
- Mechanical binding or jitter issues

This tester allows you to do all of the above with just a **power supply, a knob, and a servo** — no code, no Arduino, no complex setup.

---

## ⚙️ How It Works

The circuit is based on the **NE555 timer IC configured in astable mode** to generate a **PWM (Pulse Width Modulation) signal** with a variable duty cycle.

- Hobby servos accept a PWM signal with pulse widths typically between **1 ms (0°)** and **2 ms (180°)**, repeating every **~20 ms (50 Hz)**.
- By rotating the **100K potentiometer (RV1)**, the pulse width changes, allowing full manual control of the servo's angular position.
- The **diode (D2, 1N4148)** ensures independent control of the charge and discharge paths of the timing capacitor, allowing an asymmetric duty cycle suitable for servo control.
- An **LED (D1)** indicates power status.

---

## 🧰 Features

- ✅ Powered by a simple **6V DC supply**
- ✅ Manual control of servo position via potentiometer
- ✅ Compatible with standard hobby servos (SG90, MG90S, MG995, etc.)
- ✅ No microcontroller or programming required
- ✅ Compact PCB design
- ✅ Power ON indicator LED
- ✅ Low component count — easy to assemble

---

## 📐 Schematic Overview

The circuit is built around the **NE555 timer** operating in **astable multivibrator** mode.

**Key Signal Flow:**
```
6V Input → NE555 (Astable Mode) → PWM Output → Servo Signal Pin
                 ↑
          Potentiometer (RV1) adjusts pulse width
```

---

## 🧾 Bill of Materials (BOM)

| Reference | Component        | Value / Part No. | Qty | Description                          |
|-----------|------------------|------------------|-----|--------------------------------------|
| U1        | IC               | NE555P           | 1   | Timer IC (DIP-8)                     |
| R1        | Resistor         | 1 kΩ             | 1   | Current-limiting resistor for LED    |
| R2        | Resistor         | 3.3 MΩ           | 1   | Timing resistor                      |
| R3        | Resistor         | 56 kΩ            | 1   | Timing resistor                      |
| RV1       | Potentiometer    | 100 kΩ           | 1   | Pulse width control                  |
| C1        | Capacitor        | 22 nF            | 1   | Timing capacitor                     |
| D1        | LED              | 3mm / 5mm        | 1   | Power indicator                      |
| D2        | Diode            | 1N4148           | 1   | Duty cycle control diode             |
| J1        | Connector        | 2-pin header     | 1   | 6V power input                       |
| J2        | Connector        | 3-pin header     | 1   | Servo output (SIG / VCC / GND)       |

---

## 🔌 Connections

### Input (J1) — Power Supply
| Pin | Description |
|-----|-------------|
| 1   | +6V         |
| 2   | GND         |

### Output (J2) — Servo Motor
| Pin | Signal | Description      |
|-----|--------|------------------|
| 1   | SIG    | PWM Signal       |
| 2   | VCC    | +6V Power        |
| 3   | GND    | Ground           |

> ⚠️ **Note:** Always check the servo's pin order before connecting. Standard color code: **Orange/Yellow = Signal, Red = VCC, Brown/Black = GND**.

---

## 🖼️ PCB Layout

The PCB is a compact **2-layer design** created in **KiCad**. All components are through-hole, making it beginner-friendly for hand soldering.

**Dimensions:** Compact square form factor  
**Layers:** 2 (Top + Bottom)  
**Component Type:** Through-hole (THT)

---

## 🛠️ Assembly Instructions

1. **Solder low-profile components first:**
   - Resistors (R1, R2, R3)
   - Diode (D2) — observe polarity
2. **Install the IC socket** for U1 (recommended, so NE555 can be replaced if damaged).
3. **Solder the capacitor (C1)**.
4. **Install the LED (D1)** — observe polarity (long leg = anode = +).
5. **Solder the potentiometer (RV1)**.
6. **Install the connectors (J1, J2)**.
7. **Insert the NE555 IC** into its socket — ensure correct orientation (notch aligned).
8. **Visually inspect** for solder bridges or cold joints.

---

## 🚀 Usage

1. Connect a **regulated 6V DC supply** to the input connector (J1).
2. Connect the **servo motor** to the output connector (J2), observing pin orientation.
3. The **power LED (D1)** should light up.
4. **Rotate the potentiometer (RV1)** slowly — the servo should rotate accordingly.
5. Verify that the servo reaches both extreme positions and the center position smoothly.

---

## ⚡ Specifications

| Parameter          | Value               |
|--------------------|---------------------|
| Input Voltage      | 5V – 6V DC          |
| Output Signal      | PWM (~50 Hz)        |
| Pulse Width Range  | ~1 ms to ~2 ms      |
| Servo Compatibility| Standard Hobby Servos |
| Current Draw (idle)| < 20 mA             |

---

## 🧪 Troubleshooting

| Issue                             | Possible Cause                         | Solution                                  |
|-----------------------------------|----------------------------------------|-------------------------------------------|
| LED doesn't turn on               | Reversed power supply / LED polarity   | Check connections                         |
| Servo doesn't move                | Wrong servo wiring                     | Verify SIG/VCC/GND pin order              |
| Servo jitters                     | Noisy power supply                     | Use a stable regulated 6V supply          |
| No full range of motion           | Timing component mismatch              | Verify R2, R3, C1 values                  |
| Servo only moves in one direction | Potentiometer wiring issue             | Check RV1 soldering                       |

---

## 📜 License

This project is released under the **MIT License** — feel free to use, modify, and share.
