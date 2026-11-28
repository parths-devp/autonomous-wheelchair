# Person Object Detection

The current Raspberry Pi object-detection script is object_detection_person.py. It runs YOLO11n in NCNN format and filters detections to the COCO person class.

## Configuration

- Model: YOLO11n exported to NCNN format.
- Model directory: yolo11n_ncnn_model (external model artifact; not committed).
- Camera: OV5647 through Picamera2.
- Camera frame size: 640 × 480.
- YOLO inference image size: 320.
- Configured confidence threshold: 0.3.
- Class filter: COCO class 0 (person).

The script captures frames in a background thread, performs YOLO inference, draws detections, and displays an FPS estimate. Press Q to exit.

## Report requirement and limitation

The project report specified a confidence target of 0.5, while the current code is configured to 0.3. The report does not provide a documented test demonstrating that the confidence requirement was achieved. It also does not provide a formal measured result establishing the stated 30 FPS target. Do not claim either requirement as met.

The detector is person-only. It does not currently detect other planned obstacle classes such as chairs, tables, stairs, doors, poles, or vehicles. It does not perform depth estimation, ultrasonic fusion, obstacle-to-motor association, or motor control.

## Run

Activate the Raspberry Pi camera/YOLO virtual environment and run:

~~~bash
python3 software/raspberry_pi/object_detection/object_detection_person.py
~~~

The environment must provide Picamera2, Ultralytics with NCNN support, and OpenCV. Picamera2 is supplied through Raspberry Pi system packages in the current setup, so the virtual environment may need system site packages enabled.

## Validation still required

- Record precision/recall or detection success against a labelled test set.
- Test the target confidence threshold of 0.5 and report the effect on missed detections.
- Measure sustained end-to-end FPS on the actual Raspberry Pi, with the display and camera configuration documented.
- Test different people, distances, lighting, backgrounds, and partial occlusions.
- Keep person detection separate from claims of general obstacle detection or collision avoidance.
