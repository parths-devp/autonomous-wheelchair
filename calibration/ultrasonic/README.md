# Ultrasonic calibration

Three HC-SR04 sensors are mounted to measure the front/centre, left, and right directions.

## Sensor positions and GPIO

| Direction | Trigger (BCM) | Echo (BCM) |
|---|---:|---:|
| Front/centre | 17 | 27 |
| Right | 22 | 5 |
| Left | 23 | 24 |

## Reported calibration result

The project report describes a linear calibration using the raw echo distance and tape-measured reference distance:

```
d_cal (cm) = 1.0346 × d_raw (cm) − 1.7707
```

Reported RMS error: **0.99 cm** (target ≤ 2 cm).

The report also records incomplete echo availability at some points: 4 of 20 valid readings at 30 cm and 11 of 20 at 125 cm. Repeatability (standard deviation and coefficient of variation) and target-material dependence were not fully measured. Calibration performance therefore does not imply reliable ranging for every target.

**Important implementation gap:** The calibration constants are documented but are not applied in the current `ultrasonic.py` program. The motor controller thresholds operate on raw measurements. The sensor sweep is reported to take approximately 1.7–1.9 seconds.

## Calibration procedure

1. Mount each sensor in its final position, with the face perpendicular to the target.
2. Measure the reference distance with a tape measure.
3. Collect repeated raw readings at several distances.
4. Record valid echo count, mean, RMS error, maximum error, standard deviation and %CV separately for each sensor.
5. Repeat with representative target materials, angles, and sizes.
6. Fit and evaluate the correction independently for each sensor; do not assume identical behaviour.
7. Document mounting offsets, supply voltage, date, target, and any correction coefficients.
8. Re-test using data not used to fit the correction.

Keep the raw readings as well as corrected values.

## Electrical safety

HC-SR04 ECHO is a 5 V signal. Use a voltage divider or level shifter on every ECHO before connecting it to the Raspberry Pi. Never connect ECHO directly to a Pi GPIO input.