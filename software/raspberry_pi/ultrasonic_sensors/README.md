# Ultrasonic sensors

The Raspberry Pi reads three HC-SR04 sensors sequentially using gpiozero and system Python. The sensors are mounted toward the front/centre, left, and right. These measurements are independent of YOLO person detections.

## GPIO mapping

BCM numbering:

| Sensor | Trigger | Echo | JSON key |
|---|---:|---:|---|
| Front/centre | GPIO 17 | GPIO 27 | `front_cm` |
| Right | GPIO 22 | GPIO 5 | `right_cm` |
| Left | GPIO 23 | GPIO 24 | `left_cm` |

## Measurement and output

Script: `ultrasonic.py`

The script averages up to 10 valid echo readings per sensor and writes timestamped data to:

```
/dev/shm/ultrasonic_distances.json
```

Example:

```json
{
  "front_cm": 73.0,
  "right_cm": 21.1,
  "left_cm": 31.4,
  "timestamp": 1794686682.74
}
```

A value of `-1.0` means no valid echo was recorded in that sensor's sampling attempts. The JSON file is replaced atomically.

Run using Raspberry Pi system Python:

```bash
python3 software/raspberry_pi/ultrasonic_sensors/ultrasonic.py
```

Keep this process separate from the camera/YOLO virtual environment.

## Calibration reported in the project report

The report gives the linear correction equation:

```
d_cal (cm) = 1.0346 × d_raw (cm) − 1.7707
```

Reported RMS calibration error is 0.99 cm (target 2 cm). This correction is **not applied by the current sensor script**, so obstacle thresholds operate on raw distance values. Dropouts were reported at some tested points (4 valid readings out of 20 at 30 cm and 11/20 at 125 cm). Repeatability and material dependence were not fully characterized.

## Current obstacle-control use

The Pi-side automatic motor controller currently uses only `front_cm`:

- ≤15 cm: STOP
- ≥25 cm: FORWARD
- 15–25 cm: retain the previous state
- invalid, missing, or stale data: STOP

Left and right values are written and available for monitoring, but side-sensor response and steering integration are not implemented in the current controller. The three-sensor averaging cycle is reported to take about 1.7–1.9 s, which limits the effective stop speed; the report estimates around 0.075–0.08 m/s for the 15 cm stop. This estimate is not a measured integrated stopping distance.

## Electrical warning

HC-SR04 ECHO may output 5 V. Raspberry Pi GPIO is 3.3 V only. Use a properly sized divider or level shifter on every ECHO line. Do not connect 5 V ECHO directly to the Pi.