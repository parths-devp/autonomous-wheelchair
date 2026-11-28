# Sensor Calibration

This directory is for measured calibration records for the camera and three HC-SR04 sensors. The report's recorded results and implementation gaps are summarized below.

## Camera

- Camera: OV5647, Raspberry Pi Camera Module Rev 1.3.
- Calibration resolution: 1296 × 972 pixels.
- Checkerboard: 11 × 7 internal corners, 20 mm squares.
- RMS reprojection error: approximately 0.36 px (report target ≤ 0.5 px).
- Intrinsic matrix and distortion coefficients: see calibration/camera/README.md.
- The live person-distance inference script does not currently apply these parameters.

## Ultrasonic sensors

- Three HC-SR04 modules: front/centre, left, and right.
- Reported linear correction: d_cal = 1.0346 × d_raw − 1.7707 cm.
- Reported calibration RMS error: approximately 0.99 cm (target ≤ 2 cm).
- Reported echo dropouts include only 4/20 valid readings at 30 cm and 11/20 at 125 cm for the documented calibration samples.
- Repeatability (%CV), material dependence, and per-sensor correction were not fully characterized.
- The current sensor program does not apply the correction; control thresholds use raw measurements.
- Sequential sampling/averaging cycle is reported at approximately 1.7–1.9 seconds.

## Records to maintain

For each sensor, record:

- Sensor identifier and physical mounting position.
- GPIO trigger and echo pins.
- Reference distance measured with a tape.
- Raw repeated readings in centimetres, including missed echoes.
- Valid echo count, corrected readings (if correction is implemented), and correction version.
- Mean error, RMS error, maximum error, standard deviation, and coefficient of variation.
- Target material, target angle, and environmental conditions.
- Date, supply voltage, and code revision.

Do not infer per-sensor accuracy from a single reported calibration RMS value. Keep raw measurements as well as calculated results so correction methods can be independently reviewed.
