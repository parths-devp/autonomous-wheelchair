# Steering Mechanism CAD

This directory is for the front-caster steering assembly, linkage, steering shaft, printed gears, and NEMA 17 motor mount.

## Reported mechanism

- Steering actuator: separate NEMA 17 stepper motor.
- Gear pair: 20-tooth pinion driving a 78-tooth steering gear.
- Nominal gear ratio: 78/20 = 3.9:1.
- The gear drives a central steering shaft connected to the two front swivel casters through a linkage.
- The report describes the geometry as Ackermann-type, but caster angles were not measured; ideal Ackermann steering behaviour is therefore not verified.
- PLA FDM printed gears were used; the report records 15% rectilinear infill.

The report's mechanical model uses a 7 kg prototype, 0.43 m wheelbase, 0.50 m track, and 0.05 m wheel radius. Confirm these calculation inputs against the physical build before using them in revised designs.

## Reported steering calculation

- Estimated steering motor torque required: 0.227 N·m.
- Design torque using a factor of 2.5: 0.568 N·m.
- NEMA 17 holding torque used for comparison: 0.40 N·m.
- Calculated torque margin: 1.8, below the stated 2.5 design target.

These are design calculations, not a measured steering test. The report does not record a verified steering-angle range, loaded torque test, repeatability test, or integration with the Raspberry Pi obstacle controller. The NEMA 17 steering motor is not currently commanded by the automatic motor-control software.

## Files to add

Include the native CAD design, STEP export, gear drawings, linkage dimensions, shaft dimensions, motor mounting details, and a calculation sheet covering torque, tooth strength, shaft loading, and printed-part limitations.

PLA printed gears are sensitive to temperature, layer orientation, infill, and impact. The current print settings and calculated torque do not establish a safe load rating. Verify gear engagement, mechanical stops, steering travel, backlash, and fastener retention on the physical prototype before operation.
