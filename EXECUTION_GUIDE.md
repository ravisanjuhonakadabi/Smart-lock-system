# Execution Guide – Smart Lock System

## 1. Purpose

This guide provides the steps to prepare, upload and demonstrate the Smart Lock System using the uploaded Arduino-style sketch.

## 2. Requirements

### Hardware

- XMC1100-based controller/board (confirm the exact board model used)
- TLE493D-P3B6 3D magnetic sensor
- SG90 servo motor
- Green LED and red LED
- Magnet and 3 × 3 pattern board
- Connecting wires and a suitable power arrangement

### Software

- Arduino-compatible IDE
- Correct board support package for the actual controller board
- Serial Monitor
- `Wire.h` and `math.h` headers available in the selected core/toolchain

**Before the demonstration:** Record the actual IDE version, board-package version and operating-system version. These details are not specified in the uploaded sketch.

## 3. Hardware Connection Checklist

The pin assignments defined in the sketch are:

| Device/function | Sketch pin/configuration |
|---|---|
| Sensor power control | 8 |
| Servo signal | 3 |
| Green LED | 5 |
| Red LED | 4 |
| Sensor I²C address | `0x5D` |
| I²C interface | Board SDA/SCL pins |

The sketch does not specify physical SDA/SCL pin numbers. Use the correct pins for the exact board and verify all connections with its pinout.

Check the sensor supply requirements, servo supply requirements, LED current-limiting resistors and common-ground arrangement against the component and board documentation. Do not power the servo from a controller pin.

## 4. Open and Upload the Program

1. Connect the controller board to the computer.
2. Open the Arduino-compatible IDE.
3. Open `Smart_lock_system.ino`.
4. Select the correct board model and serial/COM port.
5. Verify that the selected board package supports the controller and the sketch's I²C/serial APIs.
6. Compile/verify the sketch.
7. If compilation succeeds, upload it to the board.
8. Open the Serial Monitor and set the baud rate to **115200**.

The exact menu names can vary by IDE version and board package.

## 5. Startup Check

After reset, inspect the Serial Monitor.

The sketch should print the Smart Lock startup banner, available commands and one of the sensor status messages:

- `Sensor initialized successfully.`
- `SENSOR INITIALIZATION ERROR! Check I2C.`

If the sensor initialization fails, check the sensor power, I²C wiring, selected board and sensor address before proceeding.

## 6. Pattern Demonstration

The stored reference sequence in the uploaded source is:

`1 → 5 → 9 → 8 → 7 → 3`

The grid numbering is:

```text
1  2  3
4  5  6
7  8  9
```

1. In the Serial Monitor, send `B` to begin pattern entry.
2. Move the magnet over the grid positions in the stored sequence.
3. Observe the detected-position and pattern-so-far messages.
4. Send `S` to submit the pattern before the 10-second entry timeout.
5. Observe the result printed in the Serial Monitor.
6. For a fresh attempt, send `B` after submission.

Only demonstrate using the project hardware and the approved test pattern.

## 7. Expected Results

### Matching sequence

- Serial Monitor reports that the pattern matched.
- Servo is commanded to the 90-degree position using 2000 μs pulses.
- Green LED turns on.
- Serial Monitor reports `ACCESS GRANTED`.

### Non-matching sequence

- Serial Monitor reports `ACCESS DENIED - INCORRECT PATTERN`.
- Red LED flashes three times.
- The incorrect-pattern branch does not command the servo to unlock.

### Lock/reset command

- Send `R`.
- Green LED is turned off.
- Servo is commanded to the 0-degree position using 1000 μs pulses.
- Pattern-entry state is reset.

## 8. Available Serial Commands

| Command | Action |
|---|---|
| `B` | Begin pattern entry |
| `S` | Submit entered pattern |
| `R` | Lock and reset |
| `U` | Test servo unlock action |
| `L` | Test servo lock action |

Uppercase and lowercase commands are accepted.

## 9. Troubleshooting

| Problem | Checks |
|---|---|
| Sensor initialization error | Check sensor power, SDA/SCL wiring, I²C address and board selection. |
| I²C read errors | Check connections, power stability and I²C wiring. |
| No positions detected | Check magnet placement, sensor orientation and whether calibration matches the physical setup. |
| Incorrect positions detected | Check the reference calibration and physical grid alignment. |
| Servo does not move correctly | Check signal pin 3, servo power, common ground and mechanical movement. |
| LEDs do not operate | Check LED pins 5 and 4, polarity, resistors and the `USE_GREEN`/`USE_RED` settings. |
| Serial output is unreadable | Set Serial Monitor baud rate to 115200. |

## 10. Final Demonstration Checklist

- [ ] Correct controller board and sensor are connected.
- [ ] Servo and LEDs are connected and checked.
- [ ] Correct board and port are selected in the IDE.
- [ ] Sketch compiles and uploads successfully.
- [ ] Serial Monitor is set to 115200 baud.
- [ ] Sensor initialization succeeds.
- [ ] Pattern entry starts with `B`.
- [ ] Correct sequence is recognized and submitted with `S`.
- [ ] Unlock indication is observed.
- [ ] Lock/reset command `R` is checked.
- [ ] Repository contains the source code and all required documents.

## 11. Project Source

Main sketch: `Smart_lock_system/Smart_lock_system.ino`
