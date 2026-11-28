# Software tests

Use repeatable test data and record software versions, date, configuration, and measured output with each result.

## Distance-model training

- Confirm the CSV path and expected columns.
- Check the dataset shape and distribution: 120 samples across 1.0, 1.5, 2.0, and 2.5 m.
- Record MAE, RMSE, and R² for height, area, and combined features.
- Compare against the report's combined-model result (MAE 9.95 cm, RMSE 12.0 cm, R² 0.9539 on 30 held-out samples); note that this is a limited same-distance-group split.
- Confirm the pickle file can be loaded.

## Object detection

- Confirm NCNN model and camera are available.
- Verify class filter is person only and confidence is configured to 0.3.
- Record confidence, frame rate, inference time, camera resolution, and environmental conditions.
- Do not claim the report's confidence ≥0.5 or 30 FPS target is met; those were not measured.

## Ultrasonic JSON interface

- Confirm all three distance fields and timestamp are present.
- Verify centimetre units and `-1.0` invalid-measurement handling.
- Confirm atomic file replacement and freshness.
- Test dropout handling and confirm the calibration equation is not silently assumed to be applied.

## Motor-control software

- Test F, B, and S serial commands with wheels raised.
- Test missing, malformed, invalid, and stale data.
- Confirm stop at ≤15 cm, resume at ≥25 cm, and state retention in the hysteresis zone.
- Confirm heartbeat timeout causes the Uno to stop when communication is lost.

The repository does not yet contain a complete automated test suite for hardware interfaces. Manual results should be stored with dates and conditions.