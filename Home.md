# 6-axis 3D-printing calibration

This wiki documents the primitive tilting-nozzle G-code generator in this repository. The generator creates cube, cuboid, and cylinder calibration specimens with configurable walls, skins, infill, nozzle tilt, and machine settings.

## Documentation

- [Generator mathematics and implementation](Generator-Mathematics) — coordinate conventions, layer construction, infill and extrusion equations, nozzle orientation, rotary motion, G-code sequencing, validation, and limitations.

The wall-to-wall overlap compensation is based on the [Slic3r flow math guide](https://manual.slic3r.org/advanced/flow-math), linked and explained in the generator guide.

## Important safety note

Generated G-code is a calibration starting point, not a universal slicer output. Axis letters, signs, kinematics, firmware commands, clearances, and rotary behavior must be checked against the actual printer. Inspect and dry-run a file safely before printing.

The cubic and gyroid choices are lightweight planar approximations, not true volumetric infill structures. The generator does not solve machine-specific inverse kinematics, moving-bed XY compensation, or a C-axis unwind plan.
