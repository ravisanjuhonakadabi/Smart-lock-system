# Procedural Document – Smart Lock System

## 1. Objective

To implement a smart-lock prototype in which a magnet is moved over a 3 × 3 pattern board. A TLE493D-P3B6 magnetic sensor measures the X, Y and Z magnetic-field components. The program recognizes the sequence of grid positions and controls a servo and status LEDs according to the result.

## 2. Algorithm and Execution Procedure

### Step 1: Initialize the controller

- Start serial communication at 115200 baud.
- Initialize the sensor power-control pin (pin 8).
- Apply the sensor power sequence implemented in `setup()`.
- Initialize the I²C interface using `Wire.begin()`.
- Configure the I²C clock to 400 kHz.

### Step 2: Configure the magnetic sensor

- Send the sensor configuration bytes to I²C address `0x5D`.
- Check the result of the I²C transmission.
- Set `sensorReady` according to whether the transmission succeeds.
- Print the sensor initialization status to the Serial Monitor.

### Step 3: Prepare calibrated references

- The program stores 25 calibrated X, Y and Z reference vectors.
- References 0–8 represent grid positions 1–9.
- References 9–24 represent transit locations between/around grid cells.
- `computeRadii()` calculates an acceptance radius for each reference using the nearest-reference distance and the configured fraction.

### Step 4: Begin pattern entry

- The user sends `B` or `b` through the Serial Monitor.
- `beginPattern()` clears the previous entry, visited-cell flags, candidate-cell state and smoothing buffer.
- The program records the start time and activates pattern entry.
- The maximum entry time is 10 seconds.

### Step 5: Read magnetic-field values

- While pattern entry is active, the main loop samples the sensor at the configured 5 ms interval.
- `readSensor()` requests eight bytes from the sensor over I²C.
- The received bytes are assembled into signed X, Y and Z raw values.
- Each raw value is divided by `LSB2mT` to produce the values used by the recognition logic.
- If the expected bytes are not received, the function reports a failed read to the caller.

### Step 6: Smooth and classify readings

- `processSample()` places the new X, Y and Z values into a two-sample moving-average buffer.
- It calculates the smoothed values.
- `classify()` first checks whether the magnetic reading is close to the measured idle field, indicating that the magnet is absent.
- Otherwise, it calculates distances to the nine cell references and sixteen transit references.
- A cell is accepted only when its distance is within its calculated radius and the transit-point rejection condition is satisfied.
- A transit point is identified separately and is not recorded as a password digit.

### Step 7: Confirm and record a cell

- The program uses candidate-cell and consecutive-sample tracking to confirm a detected cell.
- A cell is confirmed after the configured minimum number of samples.
- `confirmCell()` converts the zero-based cell index into a grid position from 1 to 9.
- A position already visited during the current entry is not recorded again.
- For subsequent positions, `isLegalMove()` checks the movement rule.
- A legal move is either to a neighbouring cell or a permitted straight jump whose middle cell has already been visited.
- Accepted positions are stored in `enteredPattern[]` and printed on the Serial Monitor.

### Step 8: Submit the pattern

- The user sends `S` or `s` to submit the entry.
- If the 10-second entry period expires, the main loop calls the same submission function automatically.
- `submitPattern()` checks that exactly six positions were entered.
- It then compares every entered position with the corresponding value in `savedPattern[]`.

### Step 9: Perform the lock decision

**If the pattern matches:**

- Print the successful-match message.
- Call `unlockSystem()`.
- Send the configured 2000 μs servo pulses for the movement duration.
- Turn on the green LED.
- Print the access-granted message.

**If the pattern does not match:**

- Print the access-denied message.
- Call `blinkRed3()`.
- Flash the red LED three times.
- The incorrect-pattern branch does not call the servo unlock function.

### Step 10: Reset or test the system

- `R` locks the system and resets pattern-entry state.
- `U` tests the unlock action.
- `L` tests the lock action.
- `B` begins another pattern entry after the current entry has ended.

## 3. Main Functions and Their Roles

| Function | Purpose |
|---|---|
| `setup()` | Initializes serial communication, sensor power, I²C and calibrated recognition radii. |
| `loop()` | Handles serial commands, timeout and periodic sensor sampling. |
| `readSensor()` | Reads and converts the magnetic sensor data. |
| `computeRadii()` | Calculates acceptance radii for calibrated references. |
| `classify()` | Identifies a cell, transit point or no-magnet condition. |
| `processSample()` | Smooths readings and manages cell confirmation. |
| `confirmCell()` | Validates and stores a detected grid position. |
| `isNeighbour()` | Checks whether two grid cells are neighbours. |
| `isLegalMove()` | Checks the permitted movement rule. |
| `submitPattern()` | Compares the entered sequence with the stored sequence. |
| `unlockSystem()` | Commands the servo to the unlock position and activates the green LED. |
| `lockSystem()` | Deactivates the green LED and commands the servo to the lock position. |
| `blinkRed3()` | Flashes the red LED three times. |
| `resetPattern()` | Clears the current pattern-entry state. |

## 4. Decision Logic

```text
Start
  |
Initialize controller, I2C and sensor
  |
Sensor initialized?
  | No
  +----> Report error / wait
  |
 Yes
  |
Receive B command
  |
Read X, Y, Z magnetic values
  |
Smooth readings and classify position
  |
Valid new cell?
  | Yes
  +----> Check movement rule and store position
  |
Receive S command or 10-second timeout
  |
Compare entered sequence with stored sequence
  |
Pattern correct?
  | Yes                    | No
  v                        v
Servo to unlock         Red LED flashes 3 times
Green LED ON            Access denied
  |                        |
  +----------> Ready for next command
```

## 5. Parameters Used by the Program

| Parameter | Value in uploaded source |
|---|---:|
| Sensor I²C address | `0x5D` |
| Sensor conversion constant | `118.0` |
| Sensor sampling interval | 5 ms |
| Maximum entry duration | 10 seconds |
| Moving-average length | 2 samples |
| Minimum cell-confirmation samples | 2 |
| Grace interval | 20 ms |
| Pattern length | 6 |
| Number of magnetic references | 25 |
| Servo lock pulse | 1000 μs |
| Servo unlock pulse | 2000 μs |
| Servo movement duration | 1500 ms |

## 6. Notes

- The reference vectors and idle-field values are calibration data from the source code.
- The actual physical wiring and development-board configuration must be checked against the prototype.
- The document describes the uploaded source implementation. Any changes to the code should be reflected in this document.
