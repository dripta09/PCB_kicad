# 12V AC to DC Converter

A simple, low-cost Full-Wave Bridge Rectifier circuit designed to convert **12V AC** to an unregulated **DC** output. 

Designed using **KiCad** with standard through-hole components, making it very easy to assemble and solder for beginners.

---

## ⚡ Specifications

* **Input Voltage:** ~12V AC (via Screw Terminal `J1`)
* **Output Voltage:** ~15V – 16V Unregulated DC (Peak: $12\text{V} \times 1.414 - 1.4\text{V} \approx 15.5\text{V}$)
* **Max Output Current:** ~1A (limited by 1N4007 diodes)
* **Board Dimensions:** Compact 2-layer PCB with 4 corner mounting holes (M3)

---

## 🔍 How It Works

1. **Full-Bridge Rectifier (D1–D4):** Four 1N4007 diodes convert the incoming AC sine wave into pulsating DC.
2. **Filtering (C1):** A 1000 µF electrolytic capacitor smooths out the voltage ripple into steady DC.
3. **Bleeder Resistor (R1):** A 10 kΩ resistor safely discharges the capacitor when power is disconnected.
4. **Power Indicator (R2, D5):** An LED with a 2.2 kΩ current-limiting resistor visually indicates when the board is powered.
5. **Screw Terminals (J1, J2):** Provide easy, screw-in wire connections for input and output.

---

## 📦 Bill of Materials (BOM)

| Designator | Component | Description / Value | Quantity |
| :--- | :--- | :--- | :---: |
| **D1, D2, D3, D4** | Diode | 1N4007 (1A, 1000V) | 4 |
| **C1** | Electrolytic Capacitor | 1000 µF (Rating: **25V or 35V**) | 1 |
| **R1** | Resistor | 10 kΩ (1/4W) | 1 |
| **R2** | Resistor | 2.2 kΩ (1/4W) | 1 |
| **D5** | LED | Standard 3mm or 5mm LED | 1 |
| **J1, J2** | Terminal Block | 2-Pin Screw Terminal (5.08mm pitch) | 2 |

---

## ⚠️ Notes & Safety

* Ensure the electrolytic capacitor **C1** is rated for **at least 25V** (35V recommended) to handle peak voltages safely.
* Pay attention to capacitor polarity (marked **+** and **-**) during assembly to prevent damage.
* This is an **unregulated** power supply. The output voltage will vary slightly depending on the load current.

---

## 📄 License
This project is open-source under the [MIT License](LICENSE).
