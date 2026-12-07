# Arduino IR Sensor PCB

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Arduino](https://img.shields.io/badge/Platform-Arduino-00979D)
![KiCad](https://img.shields.io/badge/PCB-KiCad-blue)

A simple 5V infrared obstacle detection board for Arduino. It uses an IR LED to emit light, an IR receiver to detect reflection from an object, and an LM358 comparator to produce a clean digital output.

![PCB](docs/pcb.png)
![Schematic](docs/schematic.png)

## Features

- 5V operation, ideal for Arduino Uno / Nano
- Digital output: `HIGH` = obstacle detected, `LOW` = no obstacle
- Adjustable detection distance with on-board 10k potentiometer (RV1)
- On-board indicator LED (D3) that lights up when an obstacle is detected
- Only 3 wires needed: +5V, GND, OUT
- Compact 2-layer PCB designed in KiCad

## How It Works

### 1. IR Transmission - D1 + R1
D1 is the IR LED transmitter. It is powered from +5V through R1 (100 Ω) to GND and emits infrared light continuously.

### 2. IR Reception - D2 + R2
D2 is the IR receiver (photodiode). It is connected between +5V and a voltage divider formed by R2 (10 kΩ) to GND.

When no object is in front, D2 receives little IR light and the voltage at its node (connected to the LM358 `+` input) stays low.

When an object reflects the IR light back, D2 conducts more, and that voltage rises.

### 3. Comparison - U1 (LM358) + RV1
U1 is an LM358 dual op-amp used as a comparator. Only the first channel is used:

- Pin 3 (`+`): Input from D2 / R2 node
- Pin 2 (`-`): Threshold voltage from RV1 wiper
- Pin 1 (Output): Comparator output
- Pin 8: +5V, Pin 4: GND
- Pins 5, 6, 7: Not connected

RV1 (10 kΩ) is wired between +5V and GND, so its wiper provides an adjustable threshold between 0V and 5V. If the receiver voltage is higher than the threshold, the output goes HIGH (5V). If it is lower, the output goes LOW (0V).

### 4. Output - R3 + D3
The comparator output goes through R3 (330 Ω) to the OUT pin and to D3, the indicator LED. When the output is HIGH, D3 lights up and the Arduino reads HIGH.

## Pinout

Connector J1 (3-pin header):

| Pin | Name | Connects To |
|-----|------|-------------|
| 1 | +5V | Arduino 5V |
| 2 | GND | Arduino GND |
| 3 | OUT | Arduino Digital Pin (e.g. D2) |

> **Note:** OUT is digital, not analog. Use `digitalRead()`, not `analogRead()`.

## Components (BOM)

| Ref | Value / Part | Qty | Notes |
|-----|--------------|-----|-------|
| U1 | LM358 | 1 | DIP-8, used as comparator |
| D1 | IR LED Transmitter | 1 | 5mm, on left edge of PCB |
| D2 | IR LED Receiver | 1 | 5mm, on left edge of PCB |
| D3 | LED Indicator | 1 | 5mm, red recommended |
| R1 | 100 Ω | 1 | For IR transmitter |
| R2 | 10 kΩ | 1 | For IR receiver divider |
| R3 | 330 Ω | 1 | For indicator LED |
| RV1 | 10 kΩ Potentiometer | 1 | Sets detection threshold / distance |
| J1 | 3-Pin Header | 1 | 2.54mm pitch |

Check the KiCad files in this repo for exact footprints before ordering parts.

## Wiring to Arduino

```
Arduino        IR Sensor (J1)
------         --------------
5V      ---->  Pin 1 (+5V)
GND     ---->  Pin 2 (GND)
D2      ---->  Pin 3 (OUT)
```

## Building the Board

1. Order the PCB using the Gerber files exported from KiCad (2-layer board).
2. Solder components in this order: R1, R2, R3, U1, RV1, D3, J1, then D1 and D2.
3. Pay attention to polarity:
   - D1, D2, D3: Long leg = anode (+), short leg = cathode (-). Match the PCB silkscreen.
   - U1 (LM358): Align pin 1 dot with the PCB marking.
4. D1 and D2 are mounted on the left edge of the board, facing the same direction. They should point forward, away from the PCB.

## Calibration

1. Connect the board to Arduino and power it via USB.
2. Hold your hand or a white sheet of paper in front of D1/D2 at the distance you want to detect.
3. Turn RV1 slowly with a small screwdriver until D3 just turns on.
4. Move your hand away - D3 should turn off.
5. Test at different distances and adjust again if needed.

Turning RV1 one way raises the threshold (shorter range, less sensitive). Turning it the other way lowers the threshold (longer range, more sensitive to false triggers).

## Arduino Example Code

```cpp
const int IR_PIN = 2;      // OUT from sensor
const int LED_PIN = 13;    // Built-in LED on most Arduinos

void setup() {
  pinMode(IR_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int state = digitalRead(IR_PIN);

  if (state == HIGH) {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("Obstacle detected!");
  } else {
    digitalWrite(LED_PIN, LOW);
    Serial.println("No obstacle");
  }

  delay(100);
}
```

## Testing Checklist

- [ ] Board powers up with 5V, D3 is off with nothing in front
- [ ] D3 turns on when hand/paper is placed in front of D1/D2
- [ ] Arduino Serial Monitor prints `HIGH` / `LOW` correctly
- [ ] Detection works at the distance set by RV1

## Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| D3 always ON | Threshold too low, or D2 shorted / reversed | Turn RV1 to raise threshold, check D2 polarity |
| D3 always OFF | Threshold too high, or D1/D2 reversed | Turn RV1 to lower threshold, check D1/D2 polarity |
| Works indoors but not in sunlight | Ambient IR interfering | Reduce range with RV1, shield sensor, test indoors |
| No power | Wrong J1 wiring | Check Pin 1 = 5V, Pin 2 = GND |
| Detects dark objects poorly | Dark surfaces reflect less IR | Use white/light colored objects for testing |

## Limitations

- Short range only (typically a few cm to ~30 cm, depends on calibration and surface)
- Digital output only - it cannot measure exact distance
- Performance depends on object color, angle, and ambient light
- Not suitable for 3.3V-only boards (e.g. ESP32, STM32) without level shifting

## Project Files

```
/
├── README.md
├── docs/
│   ├── pcb.png
│   └── schematic.png
├── kicad/
│   ├── ir_sensor.kicad_sch
│   └── ir_sensor.kicad_pcb
└── gerber/          # Export these for fabrication
```

## Future Improvements

- Use the unused second channel of the LM358 for hysteresis to prevent flickering
- Add a second IR pair for wider detection
- Add analog output mode for distance estimation

## License

MIT License - feel free to use, modify, and share.
