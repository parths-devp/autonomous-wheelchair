# Autonomous Wheelchair Prototype

An experimental assistive-mobility prototype exploring person detection, monocular distance estimation, ultrasonic proximity sensing, and stepper-driven motion on a small four-wheeled platform. The project was developed as a third-year Robotics & Automation mini project at Walchand College of Engineering, Sangli.

> **Status and safety:** This is an unoccupied research prototype tested in controlled indoor conditions. It is not a certified wheelchair, autonomous navigation system, or collision-prevention device. Do not use it to transport a person or rely on it for safety.

## Overview

The system combines two separate perception paths with a prototype drive-control path:

- **Vision:** A Raspberry Pi 4 and OV5647 camera run YOLO11n (NCNN) for the COCO `person` class. A linear-regression model estimates the distance to a detected person from bounding-box height and area.
- **Proximity:** Three HC-SR04 ultrasonic sensors measure front/centre, left, and right ranges. The current automatic motor-control logic uses only the front reading.
- **Motor control:** The Raspberry Pi sends serial commands over USB to an **Arduino Uno**. The Uno generates STEP and DIR signals for a TB6600 driver and a NEMA 23 drive stepper.
- **Steering:** A separate NEMA 17 stepper, printed gear pair, shaft, and linkage form a mechanical steering assembly. The Pi motion-control software does not command this steering actuator yet.

The camera and ultrasonic systems are not fused, and camera person detections do not directly command the motor. The current automatic movement rule is a front-ultrasonic forward/stop controller, not full navigation.

## System architecture

```mermaid
flowchart TD
    A[OV5647 Camera] --> B[Pi 4 / Picamera2]
    B --> C[YOLO11n NCNN Person Detection]
    C --> D[Bounding Box Height + Area]
    D --> E[Person Distance Regression]
    F[HC-SR04 Front / Left / Right] --> G[Pi GPIO / gpiozero]
    G --> H[Timestamped JSON in /dev/shm]
    H --> I[Front Sensor Obstacle Controller]
    I --> J[USB Serial F / B / S + Heartbeat]
    J --> K[Arduino Uno]
    K --> L[TB6600 Driver]
    L --> M[NEMA 23 Drive Motor]
    N[NEMA 17 Steering Motor] -. separate, not Pi-integrated .-> O[Gear / Linkage / Front Casters]
```

## Hardware

| Component | Purpose / notes |
|---|---|
| Raspberry Pi 4 Model B Rev 1.5 | Main processing computer |
| Raspberry Pi Camera Module Rev 1.3 (OV5647) | Person detection and person-distance estimation |
| HC-SR04 ultrasonic sensors × 3 | Front/centre, left, and right proximity |
| Arduino Uno | Receives Pi serial commands; generates STEP/DIR pulses |
| TB6600 stepper driver | Drive motor driver; 12 V supply used in the prototype test setup |
| NEMA 23 stepper | Traction motor; one rear wheel is driven |
| NEMA 17 stepper | Separate steering actuator for printed gears and linkage |
| Four-wheeled platform | Steel-tube frame, plywood deck, two front swivel casters and rear wheels |
| Printed steering gears/link parts | PLA, FDM; discussed print settings include 15% rectilinear infill |

Confirm exact model numbers, wiring, supply ratings, current settings, and dimensions against the actual hardware before reproducing the build. The steering motor and traction motor are distinct subsystems.

## Perception and calibration

### Camera calibration

- Calibration resolution: **1296 × 972 px**
- Checkerboard: **11 × 7 internal corners**, **20 mm squares**
- RMS reprojection error: **0.36 px** (target ≤ 0.5 px)
- Intrinsic parameters and distortion coefficients are documented in [camera calibration](calibration/camera/README.md).

The current person-distance inference script does not apply the stored intrinsic calibration or lens-distortion correction.

### Person detection and distance estimation

- Model: YOLO11n exported to NCNN; COCO class 0 (`person`) only
- Camera frame: 640 × 480
- Inference input size: 320
- Detection confidence configured in scripts: **0.3** (the report's requirement was 0.5; the requirement is not met)
- Distance features: person bounding-box height and area
- Training dataset: **120 samples**, 30 each at **1.0, 1.5, 2.0, and 2.5 m**
- Train/test split used in the report: 90 training samples and 30 held-out samples, drawn from the same four distance groups

Reported held-out results for the combined linear-regression model:

| Metric | Reported result |
|---|---:|
| MAE | 9.95 cm |
| RMSE | 12.0 cm |
| R² | 0.9539 |
| Samples within 15 cm | 22 / 30 (73%) |
| Maximum absolute error | 22.1 cm |

The report notes systematic distance-dependent bias, including about −11.9 cm at 1.0 m, +18.6 cm at 1.5 m, +0.4 cm at 2.0 m, and −10.0 cm at 2.5 m (sign convention: predicted minus reference). These results are limited to the person, fixed camera, indoor capture setup, and four reference distances; they do not establish general accuracy or safety.

### Ultrasonic calibration

- Sensors: HC-SR04 × 3, read sequentially
- Reported calibration: linear correction `d_cal = 1.0346 × d_raw − 1.7707 cm`
- Calibration RMS error: **0.99 cm** (target ≤ 2 cm)
- Correction constants are **not applied in the current sensor program**; the control thresholds therefore use raw values.
- The report documents dropouts at some calibration points and incomplete characterization of repeatability/material dependence.

Calibration notes and GPIO mapping are in [ultrasonic calibration](calibration/ultrasonic/README.md).

## Obstacle-control logic

The current Pi-side controller reads the timestamped sensor JSON and uses **front/centre HC-SR04 only**:

| Front distance / data state | Current action |
|---|---|
| ≤ 15 cm | STOP |
| ≥ 25 cm | FORWARD |
| 15–25 cm | Retain previous state (hysteresis) |
| Missing, invalid, or stale data | STOP |

The sensor process writes `/dev/shm/ultrasonic_distances.json`. A sensor record older than 5 seconds is treated as stale. The Pi sends serial command bytes to the Arduino Uno at 115200 baud:

| Command | Meaning |
|---|---|
| `F` | Forward |
| `B` | Backward (manual test path) |
| `S` | Stop |
| `H` | Heartbeat |

The Uno uses D2 for STEP and D3 for DIR, with 800 µs step interval, 5 µs pulse width, and a 750 ms heartbeat timeout. The automatic obstacle controller currently issues forward/stop only. Left and right sensors are read and logged, but their side-response rules are not implemented in the Pi motor controller. Steering is not integrated.

**Timing limitation:** the sequential three-sensor averaging cycle is reported to take roughly 1.7–1.9 seconds. The report estimates that the 15 cm stop is effective only at approximately 0.075–0.08 m/s under that delay. This is an analysis, not a measured integrated stopping-distance result.

## Mechanical platform

The prototype is a reduced-scale, unoccupied test vehicle, approximately **7 kg**:

- Steel-tube frame approximately 50 × 30 cm with a plywood deck.
- Front swivel casters connected by linkage to a central steering shaft.
- One rear wheel directly driven by the NEMA 23; the other rear wheel is free-running.
- NEMA 17 motor drives a 20-tooth pinion and 78-tooth steering gear (nominal 3.9:1) to turn the steering shaft and linked casters.
- The geometry is Ackermann-type; caster angles were not measured, so ideal Ackermann behaviour is not verified.

Selected design calculations in the report (not demonstrations):

| Design check | Calculated value |
|---|---:|
| Prototype mass used in load model | 7 kg |
| Wheelbase | 0.43 m |
| Track | 0.50 m |
| Wheel radius | 0.05 m |
| Level-floor traction torque (single driven wheel) | 0.103 N·m |
| 8° ramp traction torque estimate | 0.58 N·m |
| Steering motor torque required (estimate) | 0.227 N·m |
| Steering design torque with 2.5 factor | 0.568 N·m |
| NEMA 17 holding torque used for comparison | 0.40 N·m |
| Steering torque margin vs. 0.40 N·m | 1.8 (below 2.5 target) |

The ramp traction calculation requires a friction coefficient of about 0.68 at the single driven rear wheel, which exceeds the assumed smooth-floor plastic-wheel friction. Ramp operation is not demonstrated. Printed gear strength, wear, fatigue, and steering performance need physical verification.

## Test results and status

| Subsystem / objective | Reported evidence | Status / caveat |
|---|---|---|
| Camera calibration | 0.36 px RMS at 1296 × 972 | Target met; calibration not used in current distance script |
| Ultrasonic calibration | 0.99 cm RMS | Target met for calibration fit; dropouts remain and correction not applied in code |
| Person distance regression | MAE 9.95 cm, RMSE 12 cm, R² 0.9539 | Limited dataset; only 22/30 held-out samples within 15 cm; maximum error 22.1 cm |
| YOLO confidence / FPS | Confidence set to 0.3; no report test result for ≥0.5 or 30 FPS | Requirement not demonstrated |
| Integrated obstacle-stop response | No recorded integrated measurement | Not verified |
| NEMA 23 drive motor and TB6600 | Test code present; report has no recorded motor-test results | Not verified |
| NEMA 17 steering mechanism | Built/mechanically assembled; no recorded steering test result | Not verified |
| Dead-reckoning localization | No encoders, steering-angle feedback, or IMU-based pose tracking in the report | Not implemented/verified |

## Project details and budget

The report identifies this as Mini Project (1VSRA345), Semester V, Theme T5 (Dead reckoning localization system), Group G03, academic year 2026–2027. The work was submitted on 16 November 2026 at Walchand College of Engineering, Sangli.

The report's priced prototype items total **₹12,730** (pricing dated 16 November 2026): ₹7,610 in laboratory-stock items, ₹3,921 in purchased items, and ₹1,199 in printing filament. Fabricated frame/deck parts, workshop hardware, and some shared facilities are not fully costed, so this is not a complete project cost.

## Limitations and safety

- No human occupant was used during testing; no occupied-wheelchair testing is supported.
- The camera model was trained and tested on a limited, repeated-person dataset at four distances with a fixed camera.
- Detection threshold is 0.3, not the 0.5 target; FPS/confidence requirements were not formally recorded.
- Ultrasonic sensors can miss echoes; calibration dropouts and material/angle dependence need further testing.
- Calibration constants for ultrasonic range are not currently applied by the sensor script.
- The camera and ultrasonic paths are independent and not fused or associated.
- The front sensor alone currently triggers automatic stop/resume; side sensors do not steer.
- Motion control is open loop; no encoder feedback, steering-angle sensor, or dead-reckoning pose estimate is implemented.
- Breadboard/jumper wiring remains a prototype-level arrangement.
- The prototype has no validated integrated emergency-stop system or occupant-safe braking performance.

Use only for unoccupied, supervised, low-speed research testing in a controlled area. Keep wheels raised for initial motor checks, verify motor direction and watchdog behaviour, and provide a reachable physical power cut-off. Never test with a person seated on the platform.

## Repository guide

- `calibration/` — camera and ultrasonic calibration scripts/procedures
- `docs/` — architecture, project, setup, and wiring notes
- `hardware/` — component list, CAD folders, circuit documentation, and calibration records
- `machine_learning/` — dataset and regression training code
- `media/` — project photos and demonstration videos
- `software/arduino/` — Arduino Uno firmware
- `software/raspberry_pi/` — person detection, distance estimation, ultrasonic sensing, and motor control
- `tests/` — software, hardware, and integration test checklists

## Reproducing the software

### 1. Train the distance model

From the repository root, using an environment with the required ML packages:

```bash
python3 machine_learning/training/training.py
```

This generates `person_distance_model.pkl` in the root. It is not committed.

### 2. Person detection / camera distance inference

Use the Pi camera/YOLO environment (Picamera2 available through system site packages):

```bash
source ~/yolov8_pi/venv/bin/activate
python3 software/raspberry_pi/object_detection/object_detection_person.py
python3 "software/raspberry_pi/distance_estimation/camera distance estimation.py"
```

The NCNN model directory `yolo11n_ncnn_model` is external and must be created/downloaded separately.

### 3. Ultrasonic sensing

Run with Raspberry Pi system Python and gpiozero:

```bash
python3 software/raspberry_pi/ultrasonic_sensors/ultrasonic.py
```

### 4. Arduino serial motor test

Upload `software/arduino/motor_controller/motor_controller.ino` to the Arduino Uno. With wheels raised:

```bash
sudo apt install python3-serial
python3 software/raspberry_pi/motor_control/motor_test.py
```

### 5. Automatic forward/stop controller

Only after checking sensor, serial, direction, and stop conditions with wheels raised:

```bash
python3 software/raspberry_pi/motor_control/obstacle_motor_controller.py
```

## Documentation

See [Project overview](docs/project-overview.md), [System architecture](docs/system-architecture.md), [Hardware setup](docs/hardware-setup.md), [Software setup](docs/software-setup.md), [Camera calibration](calibration/camera/README.md), [Ultrasonic calibration](calibration/ultrasonic/README.md), and the [report alignment notes](docs/report-alignment.md).

## License

No open-source license is currently included. Unless and until a license is added, reuse is subject to default copyright law.
