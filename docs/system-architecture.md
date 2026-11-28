# System Architecture

The prototype is composed of separate vision, proximity-sensing, and motor-control paths. They are not yet a unified autonomous navigation system.

## Vision path

1. OV5647 camera and Picamera2 capture 640 × 480 frames.
2. YOLO11n NCNN detects the COCO person class (confidence setting 0.3 in the scripts).
3. Bounding-box height and area are used by a trained linear-regression model to estimate person distance.
4. The distance model is intended for 1.0–2.5 m and is trained from 120 samples at four reference distances.

Camera estimates are not fused with ultrasonic readings. The person-distance inference script does not apply the documented intrinsic camera calibration/distortion correction.

## Ultrasonic path

1. Three HC-SR04 sensors are read sequentially by the Raspberry Pi using gpiozero/system Python.
2. Front/centre, left, and right readings are averaged from up to 10 valid echoes.
3. A timestamped JSON file is written atomically to `/dev/shm/ultrasonic_distances.json`.
4. The calibration report's correction equation is `d_cal = 1.0346 × d_raw − 1.7707 cm` with 0.99 cm RMS, but this correction is not applied in the current sensor program.

## Drive-control path

1. `obstacle_motor_controller.py` reads `front_cm` and the timestamp.
2. Front distance ≤15 cm causes STOP.
3. Front distance ≥25 cm causes FORWARD.
4. Between thresholds the previous state is retained.
5. Missing, invalid, or stale data causes STOP.
6. Pi sends F/B/S and heartbeat H over USB serial (115200 baud) to **Arduino Uno**.
7. The Uno generates STEP and DIR signals (D2 and D3) to the TB6600 driver for the NEMA 23 traction motor.

The Arduino sketch uses an 800 µs step interval, 5 µs pulse width, and a 750 ms heartbeat timeout. The automatic obstacle controller currently sends forward/stop; backward is available in the manual test utility.

## Steering mechanism (not integrated)

A separate NEMA 17 stepper drives a 20-tooth pinion and 78-tooth steering gear (3.9:1), connected to a central shaft and caster linkage. The mechanism was built but steering angles and command execution were not measured. The Pi does not currently command the steering motor.

## Mechanical model and unverified design assumptions

The report uses a 7 kg prototype, 0.43 m wheelbase, 0.50 m track, and 0.05 m wheel radius. It estimates 0.103 N·m traction torque for level-floor travel and 0.58 N·m for an 8° ramp. Only one rear wheel is driven; the report estimates a required friction coefficient of 0.68 for the ramp case, which is not demonstrated. The steering estimate is 0.227 N·m at the motor and a 0.568 N·m design target with a 2.5 factor, exceeding the cited 0.40 N·m holding torque; the calculated margin is 1.8.

## Status and limitations

- Person-only detection; other object classes are not detected.
- The camera distance regression is limited to a small dataset and has distance-dependent bias.
- Side sensors are not used for obstacle response or steering in the current controller.
- Ultrasonic correction coefficients are documented but unapplied.
- Sensor sweep delay is reported at about 1.7–1.9 s, limiting the 15 cm stop to approximately 0.075–0.08 m/s by analysis.
- Open-loop stepper actuation: no encoders, steering-angle sensor, or IMU pose estimate.
- No integrated hard-stop response, motor test, steering test, or occupied operation is validated.

Verify all thresholds, wiring, motor direction, emergency-stop and failure responses before unoccupied low-speed controlled tests.