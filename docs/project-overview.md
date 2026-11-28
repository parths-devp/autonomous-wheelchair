# Project Overview

## Purpose

This mini project explores a low-cost assistive wheelchair prototype for visually impaired users by combining person detection, camera-based distance estimation, ultrasonic proximity sensing, and a stepper-driven test platform. The prototype is intended for controlled, unoccupied indoor experiments; it is not a certified mobility device.

## Hardware platform

- Raspberry Pi 4 Model B Rev 1.5 (main computer)
- OV5647 Raspberry Pi Camera Module Rev 1.3
- Three HC-SR04 ultrasonic sensors (front/centre, left, right)
- Arduino Uno (serial motor interface)
- TB6600 stepper driver and NEMA 23 traction stepper
- Separate NEMA 17 steering stepper, printed gears, steering shaft, and linkage
- Four-wheel prototype chassis, about 7 kg in the report's load model

**Controller correction:** The report text mentions an ESP32 in several places, but the actual prototype's low-level motor interface is an **Arduino Uno**. Repository documentation and firmware use Arduino Uno.

## System components and software

1. **Camera capture:** Picamera2 captures 640 × 480 frames from the OV5647 on the Raspberry Pi.
2. **Person detection:** YOLO11n exported to NCNN detects COCO class 0 (person) only. Current configured confidence threshold is 0.3.
3. **Person-distance regression:** Bounding-box height and area are used as features for linear regression. The training data covers 1.0, 1.5, 2.0, and 2.5 m.
4. **Ultrasonic sensing:** Three HC-SR04 sensors are read sequentially via gpiozero. Latest distances and timestamp are written to `/dev/shm/ultrasonic_distances.json`.
5. **Obstacle control:** The Pi-side controller currently uses the front sensor only. Stop at ≤15 cm, resume at ≥25 cm, retain state between thresholds, and stop for invalid/stale data.
6. **Drive interface:** USB serial at 115200 baud sends F/B/S and heartbeat H to the Arduino Uno. The Uno generates STEP/DIR signals for the TB6600/NEMA 23.
7. **Steering:** The separate NEMA 17 drives a 20-tooth pinion and 78-tooth gear (3.9:1) connected to a central steering shaft and caster linkage. Steering control from the Pi is not integrated or tested.

## Reported calibration and model results

- Camera checkerboard calibration: 11 × 7 inner corners, 20 mm squares, 20 captures, 1296 × 972 px; RMS reprojection error 0.36 px (target 0.5 px).
- Ultrasonic linear calibration: RMS error 0.99 cm (target 2 cm). Reported correction is `d_cal = 1.0346 × d_raw − 1.7707 cm`; the current sensor code does not apply it and uses raw measurements.
- Person-distance model: 120 samples (30 at each of four distances), 90 training and 30 held-out; combined features gave MAE 9.95 cm, RMSE 12.0 cm, R² 0.9539. Only 22/30 held-out samples were within 15 cm and maximum absolute error was 22.1 cm. The split was among samples from the same four distance groups, so it is not independent validation across people, environments, or new distances.

## Current integration status

The Pi vision pipeline and ultrasonic pipeline are separate. Camera detections are not fused with ultrasonic ranges and do not directly command movement. The automatic motor controller is a front-sensor forward/stop program; side-sensor response and steering integration are not implemented. The Arduino motor firmware and Pi control utilities are integration-stage code and have not been fully validated as a complete system.

No integrated stopping-response result, measured detection FPS/confidence validation against requirements, motor test result, steering test result, or dead-reckoning pose estimate is recorded in the report.

## Repository entry points

- `software/raspberry_pi/object_detection/object_detection_person.py` — person detection
- `machine_learning/training/training.py` — train/evaluate distance regression
- `software/raspberry_pi/distance_estimation/camera distance estimation.py` — person distance inference
- `software/raspberry_pi/ultrasonic_sensors/ultrasonic.py` — three sensor reader
- `software/raspberry_pi/motor_control/obstacle_motor_controller.py` — front-sensor stop/resume controller
- `software/raspberry_pi/motor_control/motor_test.py` — manual serial test
- `software/arduino/motor_controller/motor_controller.ino` — Uno firmware

## Safety and development priorities

The prototype has no occupant-safe braking validation, no verified integrated emergency stop, no encoder/steering feedback or IMU-based localization. Use raised-wheel initial tests and controlled, supervised, low-speed unoccupied tests only. Priority work is to finish subsystem/integration testing, shorten sensor latency, apply calibration, improve distance-model coverage, validate the steering mechanism, and add feedback/localization before any scaled-up or occupied design.