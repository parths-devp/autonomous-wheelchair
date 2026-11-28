# Integration tests

This is a staged integration checklist for the experimental wheelchair prototype. The report records calibration and regression results, but no integrated stopping-response result, motor-test result, or steering-test result. Do not mark stages as passed without dated measurements.

## Current system boundaries

- Vision pipeline: person detection and person-distance regression; separate from motor control.
- Ultrasonic pipeline: three sequential sensors and timestamped JSON data.
- Automatic motor controller: front sensor only, forward/stop behavior.
- Motor interface: Pi USB serial to Arduino Uno (not ESP32), then TB6600/NEMA 23.
- Steering: separate NEMA 17 gear/linkage assembly, not commanded by Pi.
- Dead reckoning: no pose-estimation implementation or drift measurement.

## Test sequence

1. Run YOLO person detection independently and confirm camera frame capture.
2. Train the distance model and confirm model artifact loads.
3. Check distance estimates against independent person/distance samples; record MAE, RMSE, bias, and maximum error.
4. Run the ultrasonic producer and verify all three values and timestamp update.
5. Test sensor dropouts, stale timestamps, invalid values, and JSON errors.
6. Test the Arduino F, B, and S commands using the manual motor test with wheels raised.
7. Verify heartbeat loss stops the motor.
8. Run the obstacle controller with motor power disabled or wheels raised.
9. Test ≤15 cm stop, ≥25 cm resume, hysteresis, missing/invalid/stale front readings, and serial failures.
10. Test the steering mechanism independently, measuring caster angles, skipped steps, and gear/linkage binding.
11. Only after all previous checks, run supervised unoccupied low-speed trials on a controlled floor, with a reachable physical power cut-off.

## Required failure cases

- Ultrasonic file missing or malformed.
- Required JSON field missing.
- Front range invalid (including -1 or zero).
- Timestamp stale.
- Sensor dropout or unexpected long sweep.
- USB serial disconnect.
- Arduino reset or watchdog timeout.
- Obstacle introduced while moving forward.
- Obstacle removed after STOP.
- Steering motor stall, skipped step, or linkage jam.

Record sensing update interval, command latency, physical stopping distance, measured stop response, floor/target conditions, and software revision. The 1.7–1.9 s sensor-sweep delay and approximately 0.075–0.08 m/s stop-speed estimate in the report are analytical limits, not integration-test measurements.

## Safety

The prototype has not been validated for occupied use, wheelchair-speed motion, ramp operation, or collision avoidance. Do not conduct occupied tests. Keep wheels raised for early motor testing, use a supervised low-speed controlled environment, and verify a reachable physical emergency-stop/power-cutoff arrangement.