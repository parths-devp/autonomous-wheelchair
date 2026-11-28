# Hardware tests

Record each test date, hardware revision, setup, raw readings, measured result, and pass/fail decision. The report records calibration results for the camera, ultrasonic sensors, and person-distance regression, but it does not record integrated drive, steering, or obstacle-stop test results.

## HC-SR04 sensors

- Confirm trigger/echo pin mapping and level conversion.
- Compare each sensor with tape-measured distances.
- Record valid echoes and invalid attempts, not only averages.
- The report's calibration fit is 0.99 cm RMS; correction constants are not yet applied in the sensor code.
- Reported dropout examples: 4/20 valid at 30 cm, 11/20 at 125 cm.
- Repeatability, %CV, target material, target angle, and individual sensor correction require further testing.

## Camera

- Verify OV5647 detection and frame dimensions.
- Checkerboard calibration was performed at 1296 × 972 px using 11 × 7 internal corners and 20 mm squares.
- Reported RMS reprojection error: 0.36 px.
- The calibration is not currently applied by the person-distance script.

## Person-distance model

- Dataset: 120 samples at 1.0/1.5/2.0/2.5 m, 30 each.
- Reported held-out: MAE 9.95 cm, RMSE 12 cm, R² 0.9539.
- 22/30 samples within 15 cm; maximum error 22.1 cm.
- Validate on new people, distances, environments, lighting, and camera poses before claiming general accuracy.

## Arduino and TB6600

- Check supply, driver settings, wiring, and common/reference arrangement.
- Verify Arduino Uno D2 STEP and D3 DIR, with PUL−/DIR− to Arduino GND in the current test wiring.
- Test F/B/S and heartbeat timeout with drive wheels raised.
- Measure motor response, stop behaviour, and physical emergency-stop operation.
- No recorded motor test result is available in the report.

## Steering and mechanical tests

- Sweep the NEMA 17 steering mechanism through its range and check for binding/skipped steps.
- Measure actual caster angles and compare against the intended Ackermann geometry.
- Confirm gear mesh, shaft, links, fasteners, and printed-part wear.
- The report's calculated steering margin is 1.8 versus a target of 2.5; it requires validation.

## Safety

No occupied test is supported. Use raised-wheel checks first and supervised, controlled, low-speed tests only. The prototype has not demonstrated occupant-safe braking or a validated integrated emergency stop.