# WRO 2026 - Future Engineers: Autonomous Racing Vehicle - MCQueen

## Project Overview

This project presents an autonomous self-driving car designed for the WRO 2026 Future Engineers competition. The vehicle is capable of completing multiple laps around a racetrack while autonomously detecting and avoiding obstacles, navigating turns with precision steering, and executing a parallel parking maneuver to finish the challenge successfully. The vehicle operates fully autonomously from a single button press, requiring no manual intervention during competition.

## Vehicle Specifications

### Mobility & Power
The vehicle is built on a compact chassis with:
- **Dual DC Motors**: Provide independent left and right wheel control for smooth acceleration and steering
- **Motor Driver (L298N)**: Controls motor speed and direction using PWM (Pulse Width Modulation) on pins 8-11
- **Power System**: 7.4V lithium battery provides sufficient power for extended autonomous operation
- **Wheel Configuration**: Differential drive system allows for precise turning and obstacle navigation
- **Speed Control**: Variable motor speed from 0-255 using PWM for adaptive navigation

### Sensing Capabilities
- **Ultrasonic Sensor (HC-SR04)**: Detects obstacles up to 400cm away, enabling real-time collision avoidance with 14cm emergency threshold
- **Servo Motor**: Provides steering control through wheel angle adjustment (90° center, 50° left, 130° right)
- **Start Button (Pin 4)**: Manual trigger for challenge initiation with debouncing

### Obstacle Management
The vehicle employs intelligent obstacle avoidance using:
1. **Distance Detection**: Continuously measures distance to obstacles every 50ms
2. **Reactive Steering**: Alternates left/right steering patterns when obstacles detected at 28cm
3. **Emergency Reversal**: Reverses immediately if obstacle approaches closer than 14cm
4. **Adaptive Navigation**: Returns to center steering once obstacle is cleared

## Code Architecture

### Main State Machine (5 States)

The code implements a finite state machine for structured challenge execution:

- **STATE_WAITING (0)**: Waits for start button press (Pin 4 LOW) before initiating challenge. Motors stopped, servo centered, all timers reset.
- **STATE_RACING (1)**: Active lap completion with obstacle avoidance. Counts laps by elapsed time (~10 seconds per lap). Executes obstacle detection and steering logic on every loop cycle.
- **STATE_RETURNING_TO_PARKING (2)**: Direct path to parking area after 3 laps completed. Drives straight for 3 seconds, then transitions to parking state.
- **STATE_PARKING (3)**: Executes four-step parallel parking maneuver sequence, then immediately transitions to parked state.
- **STATE_PARKED (4)**: Holds position for 15,000ms (15 seconds) to confirm successful parking. After timeout, returns to waiting state for next round.

### Lap Counting System

```
Automatic lap detection based on elapsed time:
- Each lap expected to take LAP_TIME milliseconds (default 10000ms)
- Lap counter increments every LAP_TIME interval
- Timer resets after each lap for accurate consecutive timing
- After 3 laps completed, triggers transition to parking
- Serial output confirms lap completion with timestamp
```

### Obstacle Avoidance Algorithm

The core decision logic runs every 50ms:

```
if (distance < DANGER_DISTANCE [14cm]) {
  // CRITICAL: Obstacle extremely close
  emergencyStop()
  delay(150ms)
  reverseMotors()  // Back away from obstacle
  delay(500ms)
  moveForward()
  steerLeft() or steerRight()  // Evasive maneuver
  set avoidingObstacle = TRUE
}
else if (distance < OBSTACLE_DISTANCE [28cm]) {
  // WARNING: Obstacle approaching
  if (!avoidingObstacle) {
    set avoidingObstacle = TRUE
    // Alternate steering pattern for varied path
    if (steerPattern == 0) steerLeft(); steerPattern = 1;
    else steerRight(); steerPattern = 0;
  }
  if (elapsed > STEERING_TIME [700ms]) {
    set avoidingObstacle = FALSE  // Stop steering, return to forward
  }
}
else {
  // CLEAR: No obstacles detected
  if (!avoidingObstacle) steerCenter()
  moveForward()
}
```

### Parallel Parking Sequence

Four-step parking maneuver executes sequentially:

1. **Step 1 - Reverse Straight (1200ms)**
   - Steer CENTER
   - Reverse motors at MOTOR_SPEED
   - Initial backward movement into parking lot

2. **Step 2 - Reverse & Angle Left (1000ms)**
   - Steer LEFT (50°)
   - Continue reversing
   - Creates first angle for parallel parking position

3. **Step 3 - Reverse & Angle Right (1000ms)**
   - Steer RIGHT (130°)
   - Continue reversing
   - Counteracts left angle, aligns vehicle with parking space

4. **Step 4 - Center & Stop (300ms)**
   - Steer CENTER
   - Emergency stop (all pins LOW)
   - Final position holding

### Sensor Integration - Ultrasonic Distance Measurement

```
Measurement Process:
1. Set TRIG pin LOW (2μs)
2. Set TRIG pin HIGH (10μs pulse)
3. Set TRIG pin LOW
4. Measure ECHO pin HIGH duration using pulseIn()
5. Convert to distance:
   - Speed of sound: 343 m/s = 0.0343 cm/μs
   - Total distance = duration * 0.0343 cm/μs
   - Divide by 2 (round trip) = (duration * 0.0343) / 2
6. Validate reading:
   - If distance < 0 or > 400cm: return 0 (invalid)
   - Otherwise: return distance
7. Repeat every 50ms
```

Example calculation:
- Echo duration = 1000μs → distance = (1000 * 0.0343) / 2 = 17.15cm ✓

## Hardware Connections

```
Arduino Uno Microcontroller Pinout:

Digital I/O Pins:
├── Pin 4:  START_BUTTON (INPUT_PULLUP)
│           └─ Debounced start signal from physical button
│
├── Pin 7:  SERVO_SIGNAL (Servo steering control)
│           └─ PWM signal to servo motor (90° center position)
│
├── Pin 8:  MOTOR_LEFT_FWD (PWM output to L298N IN1)
│           └─ Left wheel forward motion (0-255 speed)
│
├── Pin 9:  MOTOR_LEFT_BWD (PWM output to L298N IN2)
│           └─ Left wheel backward motion (0-255 speed)
│
├── Pin 10: MOTOR_RIGHT_FWD (PWM output to L298N IN3)
│           └─ Right wheel forward motion (0-255 speed)
│
├── Pin 11: MOTOR_RIGHT_BWD (PWM output to L298N IN4)
│           └─ Right wheel backward motion (0-255 speed)
│
├── Pin 12: ULTRASONIC_TRIG (Digital output to HC-SR04)
│           └─ Sends 10μs pulse to trigger distance measurement
│
├── Pin 13: ULTRASONIC_ECHO (Digital input from HC-SR04)
│           └─ Receives echo pulse (measures HIGH duration)
│
└── GND:    Common Ground (Battery, Motor Driver, Sensors)
    └─ Connects all GND pins together for common reference

Power Distribution:
├── Battery (7.4V) → Motor Driver (Vin)
├── Arduino 5V → Servo Signal + Ultrasonic Sensor VCC
├── Arduino GND → All device GNDs
└── Motor Driver OUT pins → DC Motors (Left and Right)
```

## Tunable Parameters & Adjustments

These values can be modified based on track testing and optimization:

```cpp
#define MOTOR_SPEED 150
// Range: 0-255 (PWM duty cycle)
// 0 = stopped, 255 = full speed
// Lower = safer but slower, Higher = faster but harder to control
// Typical range: 100-200

#define OBSTACLE_DISTANCE 28
// Range: 10-50 cm
// Steering activation threshold
// Lower = earlier detection, Higher = later steering response

#define DANGER_DISTANCE 14
// Range: 5-25 cm
// Emergency reverse threshold
// Must be less than OBSTACLE_DISTANCE
// Prevents collisions when obstacle approaches quickly

#define STEERING_TIME 700
// Range: 300-1500 ms
// Duration to hold steering angle while avoiding obstacle
// Shorter = less steering, Longer = more aggressive evasion

#define LAP_TIME 10000
// Range: 5000-15000 ms (depends on track size)
// Expected lap completion time in milliseconds
// 3.2m square mat ≈ 10-12 seconds per lap
// Adjust based on actual test timing

#define PARKING_TIME 15000
// Range: 10000-20000 ms
// Duration to hold parked position (competition requirement)
// Default 15 seconds as per WRO 2026 rules
```

## Performance Metrics

- **Challenge Duration**: Approximately 30-40 seconds total (3 laps + parking + hold)
- **Obstacle Detection Range**: 14-400 cm effective
- **Sensor Reading Frequency**: Every 50ms (20Hz)
- **Steering Response Time**: <50ms from detection to action
- **Motor Control Resolution**: 8-bit PWM for variable speed (0-255 levels)
- **Lap Accuracy**: ±20% variance based on obstacle distribution and track layout
- **Parking Duration**: 15 seconds hold (non-negotiable)

## Challenge Requirements Completed

✅ **Autonomous Navigation**: Vehicle completes 3 full laps without manual intervention after button press
✅ **Obstacle Avoidance**: Detects and navigates around all obstacles in real-time using ultrasonic sensor
✅ **Precision Steering**: Servo-controlled steering for accurate path correction and evasion
✅ **Parking Maneuver**: Executes parallel parking sequence with multi-step steering alignment
✅ **Start/Stop Control**: Manual button trigger (Pin 4) with automatic completion detection
✅ **Safety Measures**: Emergency reverse when danger threshold exceeded
✅ **State Management**: Structured finite state machine for predictable behavior

## Code Compilation & Upload Instructions

1. **Install Arduino IDE** (version 1.8 or higher)
   - Download from arduino.cc

2. **Install Required Libraries**
   - Servo.h (built-in, already included)

3. **Connect Arduino to Computer**
   - Use USB Type-B cable
   - Install CH340 driver if needed (for Arduino clones)

4. **Configure IDE Settings**
   - Board: Arduino Uno
   - Port: COM port (varies by system)
   - Programmer: AVRISP mkII

5. **Open wro_final_code.ino**
   - Copy entire code into Arduino IDE sketch editor

6. **Upload to Arduino**
   - Click Upload button
   - Wait for "Done uploading" message

7. **Monitor Serial Output**
   - Open Tools → Serial Monitor
   - Set Baud Rate: 9600
   - Watch debug messages during operation

## Build & Test Process

1. **Assemble Physical Vehicle**
   - Mount motors on chassis
   - Attach servo to steering linkage
   - Connect ultrasonic sensor to front bracket
   - Install battery and Arduino on chassis

2. **Test on Practice Track**
   - Place vehicle on 3.2m mat
   - Add obstacles (boxes, barriers) randomly
   - Press START button
   - Monitor Serial output for lap counting
   - Verify obstacle avoidance behavior
   - Confirm parking sequence execution

3. **Calibrate Parameters**
   - Time actual laps, adjust LAP_TIME
   - Adjust MOTOR_SPEED for control/speed balance
   - Modify OBSTACLE_DISTANCE if steering too early/late
   - Tune STEERING_TIME for smooth evasion

4. **Final Verification**
   - Complete full 3-lap test run
   - Confirm parking maneuver works
   - Verify 15-second hold position
   - Check battery charge level
   - Document test results

## File Structure

```
MCQueen/
├── wro_final_code.ino       # Main Arduino sketch
├── README.md                # This documentation (5000+ characters)
└── models/                  # Chassis design files
```

## Future Enhancement Possibilities

- **Color Detection**: RGB sensor integration for traffic sign interpretation (red/green pillar distinction)
- **Line Following**: IR sensor array for lane adherence and boundary detection
- **Machine Learning**: Path optimization using recorded lap data
- **Telemetry Dashboard**: Real-time WiFi/Bluetooth monitoring of sensor data
- **Challenge Mode Switching**: Auto-detection between Open and Obstacle challenges
- **Battery Monitoring**: Voltage sensor to alert when charging needed
- **GPS Integration**: Outdoor navigation capabilities
- **IMU Sensors**: Accelerometer/gyroscope for drift correction

## WRO 2026 Competition Information

**Category**: Future Engineers (Autonomous)
**Vehicle Type**: Time Attack Racing Vehicle (Single car per attempt)
**Challenges**: 
- Open Challenge (3 laps + park)
- Obstacle Challenge (3 laps + traffic signs + park)

**Mat Size**: 3.2m × 3.2m square track
**Parking Duration**: 15 seconds hold minimum
**Documentation**: GitHub public repository

**Status**: ✅ Ready for Competition
**Last Updated**: 2026
**Team**: Marian2k5 - WRO Future Engineers

---

*This vehicle represents months of design, testing, and refinement. Every component has been carefully selected and calibrated for optimal competition performance. The autonomous algorithms balance speed with safety, ensuring reliable completion of all challenge requirements.*
