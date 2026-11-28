# Motor Mount CAD

Keep motor mounting designs, drawings, and manufacturing exports here. The prototype has two distinct motor roles.

## Drive motor

- NEMA 23 stepper motor.
- TB6600 driver.
- One rear wheel is driven directly in the reported prototype layout.
- Raspberry Pi commands the Arduino Uno over USB serial; the Uno generates STEP/DIR signals for the TB6600.
- Current Arduino test wiring uses D2 for STEP/PUL+, D3 for DIR/DIR+, and GND for PUL−/DIR−. ENA is disconnected in the documented setup.

## Steering actuator

- Separate NEMA 17 stepper motor.
- 20-tooth pinion drives a 78-tooth steering gear (nominal ratio 3.9:1).
- Gear drives a central steering shaft and linkage connected to the front swivel casters.
- The steering actuator is not currently commanded by the Pi obstacle-control software.

## Reported mechanical assumptions

The report's mechanical model uses a 7 kg prototype, 0.43 m wheelbase, 0.50 m track, and 0.05 m wheel radius. The reported steering torque estimate is 0.227 N·m, with a 0.568 N·m design target using a 2.5 factor. The NEMA 17 holding torque used for comparison is approximately 0.40 N·m, giving a calculated margin of 1.8, below the target. These are calculations, not verified motor-load tests.

For each mount, record the exact motor model, mounting-hole spacing, shaft centre height, material, thickness, fasteners, vibration restraint, and load assumptions. Check shaft alignment, gear engagement, clearances, access for maintenance, and the ability to isolate motor power.

No verified final motor-mount CAD files have been committed yet. Do not infer a safe load rating from the motor family name or the report's calculated torque alone.
