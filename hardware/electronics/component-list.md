# Component List

| Component | Qty. | Function / recorded detail |
|---|---:|---|
| Raspberry Pi 4 Model B Rev 1.5 | 1 | Main computer; Debian 13 (Trixie), Python 3.13.5 in recorded development environment |
| Raspberry Pi Camera Module Rev 1.3 (OV5647) | 1 | Person detection and person-distance estimate |
| HC-SR04 ultrasonic sensor | 3 | Front/centre, left, right; connected to Pi GPIO |
| Arduino Uno | 1 | Serial command receiver and STEP/DIR pulse generator (actual controller; not ESP32) |
| TB6600 stepper driver | 1 | Drive motor interface; 12 V supply used in prototype testing |
| NEMA 23 stepper motor | 1 | Traction; drives right rear wheel directly |
| NEMA 17 stepper motor | 1 | Separate steering actuator for gear/linkage mechanism; not Pi-integrated |
| PLA printed steering gears and links | 1 set | FDM print; 15 mm gear face width and 15% rectilinear infill were used/discussed |
| Steel tube chassis and plywood deck | 1 assembly | Reduced-scale unoccupied prototype |
| Power supplies / converter / wiring | As required | Confirm actual voltage, current, fuse, gauge, connector and isolation ratings on hardware |

## Recorded architecture

Pi camera and YOLO person-distance inference are independent of the three-sensor ultrasonic program. The ultrasonic program writes timestamped readings to shared-memory JSON. The current obstacle motor controller uses front-sensor stop/resume logic and communicates to the Arduino Uno over USB serial at 115200 baud.

## Arduino-to-TB6600 signal wiring

| Arduino Uno | TB6600 |
|---|---|
| D2 | PUL+ (STEP) |
| D3 | DIR+ |
| GND | PUL− and DIR− |

ENA is disconnected in the current test wiring. The driver has a separate 12 V supply. Check actual terminal markings, polarity, current setting, microstep setting, and grounding before energizing.

## Report-derived mechanical details (design estimates)

- Prototype mass model: 7 kg
- Wheelbase: 0.43 m
- Track: 0.50 m
- Wheel radius: 0.05 m
- One rear wheel driven; the other rear wheel is free-running
- Estimated traction torque: 0.103 N·m on level floor and 0.58 N·m on an 8° ramp
- Steering gear: 20-tooth pinion / 78-tooth gear, nominal 3.9:1
- Estimated motor steering torque: 0.227 N·m; design target with 2.5 safety factor: 0.568 N·m, above the NEMA 17 holding torque of about 0.40 N·m (reported margin 1.8)

These are calculations and component assumptions, not validated load, ramp, or steering performance.

## Open hardware documentation

Record exact motor model and ratings, driver switches, power-supply ratings, fuse and emergency-stop details, connector/wire specifications, sensor mounting dimensions, and final drawings after checking the physical build. Do not infer ratings from nominal component names.