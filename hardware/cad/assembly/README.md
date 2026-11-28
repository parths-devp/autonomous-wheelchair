# Assembly CAD

This directory is reserved for the complete reduced-scale wheelchair prototype assembly and its subassemblies.

## Reported assembly layout

- Approximate prototype mass used in the report's load model: 7 kg.
- Steel-tube rectangular frame approximately 50 × 30 cm with a plywood deck.
- Four wheels: two front swivel casters linked to a central steering shaft, and two rear wheels.
- One rear wheel is driven by a NEMA 23 stepper through a TB6600 driver; the other rear wheel is free-running.
- A separate NEMA 17 stepper drives a 20-tooth pinion and 78-tooth steering gear (nominal 3.9:1), connected to the front-caster linkage.
- Raspberry Pi, OV5647 camera, three HC-SR04 sensors, Arduino Uno, motor driver, and power components are mounted on the prototype.

These are report descriptions and model inputs, not a verified released assembly drawing. Confirm all dimensions, mounting positions, centre of gravity, cable routing, and clearances against the physical prototype.

## Suggested CAD deliverables

- Native CAD assembly file and neutral STEP export.
- Exploded assembly view and bill of materials.
- Dimensioned chassis, drive, steering, electronics, and sensor subassemblies.
- Fastener sizes, material specifications, and critical tolerances.
- Wheel travel, steering travel, gear engagement, cable routing, and emergency-stop access.

Keep the steering mechanism, drive motor, motor mounts, chassis, and sensor brackets as identifiable components. Use consistent component names and units.

No complete assembly CAD file has been committed yet. A reduced-scale 7 kg prototype and report calculations do not establish full-size wheelchair strength, stability, or occupied-use safety.
