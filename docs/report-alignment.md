# Report-to-repository alignment

This page records the project-report values that should be treated as the documented baseline for the repository. It distinguishes reported calculations and calibration results from functions that are actually implemented or physically verified.

## Controller identification

The submitted report mentions an ESP32 in some sections. The actual prototype uses an **Arduino Uno** as the low-level motor controller. Repository firmware, wiring, and software documentation must therefore identify Arduino Uno, not ESP32.

## Vision and distance estimation

| Item | Reported/documented value |
|---|---|
| Main computer | Raspberry Pi 4 Model B Rev 1.5 |
| Camera | OV5647, Raspberry Pi Camera Module Rev 1.3 |
| Live camera resolution | 640 × 480 |
| Camera calibration resolution | 1296 × 972 |
| Checkerboard | 11 × 7 internal corners; 20 mm squares |
| Camera calibration RMS | 0.36 px (target ≤ 0.5 px) |
| Detector | YOLO11n NCNN; COCO person class only |
| Configured confidence | 0.3; report requirement 0.5 was not met |
| Distance features | Person bounding-box height and area |
| Dataset | 120 samples; 30 each at 1.0, 1.5, 2.0, 2.5 m |
| Evaluation split | 90 train / 30 held-out, drawn from the same four distance groups |
| Combined model MAE | 9.95 cm |
| Combined model RMSE | 12.0 cm |
| Combined model R² | 0.9539 |
| Held-out samples within 15 cm | 22/30 (73%) |
| Maximum held-out absolute error | 22.1 cm |

The report's predicted-minus-reference bias values are approximately −11.9 cm at 1.0 m, +18.6 cm at 1.5 m, +0.4 cm at 2.0 m, and −10.0 cm at 2.5 m. These results apply to the limited capture setup and four distance groups. They do not establish generalization to new people, unseen distances, lighting, camera poses, or environments.

The live inference script does not currently apply the stored camera intrinsic matrix or distortion correction.

## Ultrasonic calibration and sensing

The report gives the linear calibration correction:

~~~text
d_cal = 1.0346 × d_raw − 1.7707 cm
~~~

The reported calibration RMS error is 0.99 cm against a 2 cm target. The report also describes dropouts at some calibration points and incomplete repeatability/material characterization. Importantly, the current Raspberry Pi sensor program does **not** apply this correction; the obstacle controller receives raw HC-SR04 readings.

The sensor process reads three HC-SR04 modules sequentially and averages up to 10 valid echoes per sensor. The report estimates a full sequential sampling/averaging cycle of approximately 1.7–1.9 seconds. This delay limits the effective use of a 15 cm stop threshold to approximately 0.075–0.08 m/s by analysis. This is not a measured integrated stopping-distance result.

Current controller thresholds are STOP at or below 15 cm, FORWARD at or above 25 cm, retain state between thresholds, and STOP for missing/invalid/stale data. Only the front/centre sensor is used for automatic motion decisions. Side sensors are not used for steering.

## Drive and steering

- Pi-to-Arduino connection: USB serial, 115200 baud.
- Commands: F (forward), B (backward/manual test), S (stop), H (heartbeat).
- Arduino pins: D2 STEP, D3 DIR.
- Firmware pulse settings: 800 μs step interval, 5 μs pulse width.
- Heartbeat watchdog: 750 ms.
- Drive: TB6600 and NEMA 23; one rear wheel is driven.
- Steering: separate NEMA 17 with 20-tooth pinion and 78-tooth steering gear (nominal ratio 3.9:1), shaft and caster linkage.

The report does not record an integrated motor-test result, integrated obstacle-stop response measurement, or steering test result. The steering actuator is not commanded by the Pi obstacle controller. The caster geometry is described as Ackermann-type, but caster angles were not measured, so ideal Ackermann behaviour is not verified.

## Mechanical calculations (design estimates, not test results)

| Parameter | Report value |
|---|---:|
| Prototype mass used in load model | 7 kg |
| Wheelbase | 0.43 m |
| Track | 0.50 m |
| Wheel radius | 0.05 m |
| Level-floor traction torque, single driven wheel | 0.103 N·m |
| 8° ramp traction torque estimate | 0.58 N·m |
| Estimated steering motor torque required | 0.227 N·m |
| Steering design torque with factor 2.5 | 0.568 N·m |
| NEMA 17 holding torque used for comparison | 0.40 N·m |
| Calculated steering torque margin | 1.8 (below 2.5 target) |

The ramp calculation requires an estimated friction coefficient of approximately 0.68 at the single driven rear wheel, above the assumed smooth-floor plastic-wheel friction. Ramp operation is not demonstrated. Printed gear strength, wear, fatigue, and steering performance are not established by these calculations.

## Not implemented or not verified

- Camera-to-ultrasonic fusion or object association.
- Side-sensor-based obstacle avoidance or steering.
- Pi-controlled NEMA 17 steering.
- Autonomous path planning, localization, or dead reckoning.
- Encoder feedback, steering-angle feedback, or IMU pose tracking.
- Verified integrated stop latency or occupied-user braking performance.
- Detection confidence/FPS compliance with the report's stated target.
- Occupied operation or wheelchair safety certification.

When updating documentation, preserve these distinctions. Do not convert a calculation into a test result, a calibration-fit metric into a universal sensor guarantee, or subsystem code into proof of complete system integration.
