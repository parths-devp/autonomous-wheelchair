# Person distance estimation

This subsystem estimates the distance of a detected person from the Raspberry Pi camera using YOLO bounding-box features and a regression model. It is not a general depth sensor and is not fused with the HC-SR04 measurements.

## Dataset / training

Dataset: `machine_learning/datasets/person_distance_training.csv`

There are 120 samples total: 30 each at 1.0, 1.5, 2.0, and 2.5 m. The training script evaluates linear regression using height, area, and combined bounding-box features with a held-out split.

From the repository root:

```bash
python3 machine_learning/training/training.py
```

The script saves the selected model as `person_distance_model.pkl` in the repository root.

## Reported evaluation

The report used 90 training samples and 30 held-out samples drawn from the same four distance groups. The combined feature model was selected.

| Metric | Report result |
|---|---:|
| MAE | 9.95 cm |
| RMSE | 12.0 cm |
| R² | 0.9539 |
| Held-out samples within 15 cm | 22/30 (73%) |
| Maximum absolute error | 22.1 cm |

The report describes systematic bias: predicted-minus-reference errors of approximately −11.9 cm at 1.0 m, +18.6 cm at 1.5 m, +0.4 cm at 2.0 m, and −10.0 cm at 2.5 m. The result is therefore not uniform across the tested distances.

## Inference

Script: `camera distance estimation.py`

The current script uses COCO class 0 (person), 640 × 480 camera frames, YOLO image size 320, and the configured confidence threshold 0.3. It requires Picamera2, OpenCV, Ultralytics, joblib, pandas, and the external `yolo11n_ncnn_model` folder.

```bash
python3 "software/raspberry_pi/distance_estimation/camera distance estimation.py"
```

The script currently does not load/apply the documented camera intrinsic matrix or distortion correction.

## Limits

- Person only, fixed-camera capture conditions.
- Only four reference distances (1.0–2.5 m).
- The held-out samples share the same distance groups and capture setup as training.
- Maximum reported absolute error was 22.1 cm; only 22/30 held-out samples were within 15 cm.
- The distance estimate is not fused or associated with any individual ultrasonic sensor return.
- This is not a collision-safety measurement.

Collect additional distances, people, orientations, lighting and independent test scenes before making stronger claims.