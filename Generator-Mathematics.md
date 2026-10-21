# Generator mathematics and implementation

This page explains the calculations used by the primitive tilting-nozzle G-code generator. It describes the implementation as it exists in this repository; it is not a general description of every slicer or multi-axis printer.

## 1. Scope and coordinate system

The generator builds a two-dimensional toolpath for each horizontal layer, then emits those paths at increasing Z heights.

- A **cube** uses the configured width for both X and Y.
- A **cuboid** uses separate X width and Y depth.
- A **cylinder** uses its diameter for both footprint dimensions.
- Shape paths are generated around a local origin at the specimen center. The configured print-center X and Y are added to every path point when producing machine coordinates.
- Z is the cumulative height of the layers already deposited.

The geometry is intentionally limited to these simple, vertical-sided primitives. It does not model overhangs, meshes, support material, or variable cross-sections.

## 2. Layer heights and skins

Layer 0 uses the configured first-layer height. Each later layer uses the regular layer height, except that the final layer is shortened when necessary so the requested model height is not exceeded:

`h[i] = min(regularLayerHeight, modelHeight - sum(h[0..i-1]))`

The Z coordinate for layer `i` is the sum of all layer heights through `i`. The generator stops when that sum reaches the requested height and rejects models that exceed 2,000 layers.

A layer is treated as solid if it is within either the bottom or top skin range:

`solid(i) = (i < bottomLayerCount) OR (i >= totalLayerCount - topLayerCount)`

Otherwise it receives sparse infill, unless the sparse-infill density is zero. Setting both skin counts to zero disables skins; setting wall count to zero disables perimeter walls. The UI links each skin thickness to its count using the **regular** layer height; entering thickness rounds to the nearest whole regular layer. First-layer extrusion still uses the actual first-layer height.

## 3. Walls, infill boundary, and overlap

Wall-to-wall path spacing follows the normal overlap compensation described in the [Slic3r flow math guide](https://manual.slic3r.org/advanced/flow-math). The guide assumes an overlap factor of 1, which gives:

`wallOverlap = layerHeight * (1 - π/4)`; `wallPathSpacing = extrusionWidth - wallOverlap`

The generator uses its configured line width as `extrusionWidth` (the UI default is 0.42 mm). Since `1 - π/4` is approximately 0.2146, the spacing subtracts about 21.46% of the layer height from the line width. For a 0.45 mm line width and 0.20 mm layer height, the nominal wall overlap is about 0.0429 mm and the wall-centerline pitch is about 0.4071 mm.

The first wall centerline is placed half a line width inside the specimen boundary. Each following wall is placed one compensated pitch inward:

`wallInset(i) = lineWidth / 2 + i * wallPathSpacing`, for wall index `i` starting at zero.

This pitch is recalculated for each layer using that layer's actual height, including the first layer and a shortened final layer. The formula is for adjacent extrusions deposited on a surface; it is not intended for free-air bridging. If the calculated pitch is not positive, generation is rejected.

The separate **infill-to-wall overlap** control specifies the desired geometric overlap of solid infill with the innermost wall as a percentage of line width. If there are `N > 0` walls, their innermost centerline inset is `lineWidth / 2 + (N - 1) * wallPathSpacing`; the solid-infill boundary is positioned so its nominal first-line center is one line width minus the requested overlap from that wall centerline. A minimum half-line-width boundary inset is retained. With zero walls, the same minimum inset prevents paths from reaching the exact specimen boundary.

This infill overlap control is an offset, not a flow-rate or volumetric overlap calculation. For sparse infill, the wider spacing means the actual overlap of the first scanline with a wall is not guaranteed to equal the control value. Wall count and line width are validated against the specimen footprint.

Rectangular paths use straight edges. Circular walls and concentric outlines are represented by 64-segment polygons, so they are approximations of circles.

## 4. Infill spacing and path patterns

For sparse patterns based on parallel scan lines, line spacing is derived from the requested density:

`spacing = lineWidth * 100 / densityPercent`

For example, at 0.45 mm line width and 15% density, spacing is 3 mm. This is a simple spacing rule, not a measurement of the final material fraction. Clipping, overlaps, walls, pattern intersections, and specimen shape all affect actual material use. At zero density, sparse infill is omitted.

The pattern cards use top-down diagrams to show generated layer patterns; pale strokes indicate preceding-layer directions and the stronger stroke indicates the current layer. Triangles shows its three scan directions on one layer. Cubic and gyroid show the layer-to-layer directional and phase changes used by this generator, rather than a misleading volumetric rendering.

### Solid skin patterns

- **Monotonic** fills the interior with parallel lines at one line-width spacing. Rows alternate direction and are joined into a serpentine path to reduce separate travel moves. The direction alternates by 90 degrees on successive layers. The default base rotation is 45 degrees.
- **Concentric** repeatedly offsets the specimen outline inward by one line width, producing nested rectangular or polygonal circular loops. The infill rotation does not affect this pattern.

### Sparse patterns

- **Rectilinear** lays down one set of parallel scan lines per layer. The base angle alternates by 90 degrees on the next layer; adjacent lines are connected in alternating directions.
- **Grid** combines two scan-line sets 90 degrees apart on each layer.
- **Triangles** combines three scan-line sets at 0, 60, and 120 degrees relative to the layer angle.
- **Honeycomb** lays out hexagonal cells. The nominal cell radius is `2 * lineWidth / sqrt(densityPercent / 100)`. Cells are retained only when all six vertices fit within the inset specimen. This cell-size rule and whole-cell clipping make the resulting density approximate.
- **Cubic · 3D** rotates a planar scan direction by 45 degrees per layer. It is a simple layer-to-layer directional approximation, not a 3D cubic lattice.
- **Gyroid · 3D** offsets sampled scan lines with a sine wave. For spacing `s`, the implementation uses amplitude `0.22 * s`, wavelength `2.5 * s`, and layer phase `layerIndex * π / 3`. Sample spacing is `max(lineWidth / 2, 0.25 mm)`. Paths are clipped to the inset specimen. This is a 2D, phase-shifted wave approximation, not a true implicit gyroid surface or volumetric gyroid toolpath.

The scan-line patterns are clipped against a rectangle or circular cross-section. Cylinder scan lines are chords calculated from the circle equation; their half-length at perpendicular offset `d` from the center is `sqrt(radius² - d²)`.

## 5. Extrusion calculation

The bead cross-section is approximated as a rectangle with semicircular ends:

`beadArea = (lineWidth - layerHeight) * layerHeight + π * (layerHeight / 2)²`

The filament cross-section is circular:

`filamentArea = π * (filamentDiameter / 2)²`

For a planar path segment of XY length `L`, the commanded filament increment is:

`ΔE = beadArea * extrusionMultiplier * L / filamentArea`

The UI expresses the extrusion multiplier as a percentage; the calculation converts it to a factor (for example, 100% becomes 1.0). E values are accumulated in absolute mode after the initial `G92 E0`. The reported filament length is the sum of positive path extrusion increments; its volume estimate is that length times filament cross-sectional area. Retraction changes the emitted E position but is not included as newly deposited filament in that metric.

**Example:** with 0.45 mm line width, 0.20 mm layer height, 1.75 mm filament, 100% multiplier, and a 10 mm segment:

- Bead area ≈ `(0.45 - 0.20) * 0.20 + π * 0.10²` = 0.0814 mm²
- Filament area ≈ `π * 0.875²` = 2.4053 mm²
- Extrusion increment ≈ `0.0814 * 10 / 2.4053` = 0.3385 mm of filament

The same formula is used for first-layer paths with the configured first-layer height. This model does not account for material-specific flow behavior, pressure-dependent extrusion, die swell, or a measured bead profile.

## 6. Nozzle-tip clearance heuristic

The generator checks layer height against a geometric minimum based on nozzle tip diameter and the absolute tilt angle:

`minimumLayerHeight = (tipDiameter / 2) * sin(abs(tiltAngle))`

The angle is converted from degrees to radians for the sine calculation. For a 0.8 mm tip tilted 30 degrees, the minimum is 0.2 mm. Both regular and first-layer heights must meet the calculated minimum.

This is a simplified tip-clearance heuristic. It does not model the complete nozzle body, the deposited bead, surrounding geometry, the machine's linkages, or collision-free motion in the printer's actual kinematics. The nozzle-hole diameter is separately used to constrain the accepted layer-height range; it is not substituted for the physical tip diameter in the clearance calculation.

## 7. Nozzle orientation and tilt axes

For each directed extrusion segment from `(x1, y1)` to `(x2, y2)`, the in-plane heading is:

`heading = atan2(y2 - y1, x2 - x1)`

The selected orientation adds an offset to that heading:

| Orientation | Offset |
| --- | ---: |
| Leading edge | 0° |
| Trailing edge | 180° |
| Adjacent | 90° |
| Hybrid · trailing | 135° |
| Hybrid · leading | 45° |

### Absolute angle

Absolute mode emits the selected A or B tilt axis at the configured tilt angle, independent of the segment heading and orientation offset. It does not calculate bead-relative tilt or emit C-axis heading. The chosen tilt axis must be supported by a machine with at least four axes when tilt is nonzero.

### Adaptive angle

Adaptive mode computes the two tilt components for each segment. Let `α` be the configured tilt angle and `φ = heading + orientationOffset`:

`A = α * sin(φ)`; `B = -α * cos(φ)`

The implementation requires at least five axes for adaptive mode. These equations are the generator's selected coordinate convention, not a general inverse-kinematics solution. Axis signs and physical interpretation must be checked against the printer controller and mechanism.

## 8. Six-axis C rotation and limits

In six-axis adaptive mode, the generator also calculates a C heading by wrapping the orientation-adjusted heading into the range `[-180°, 180°)`:

`Crequested = wrapTo180(heading + orientationOffset + 180°)`

For **tool rotation**, the generator considers equivalent angles `Crequested + 360° * k` that fall inside the configured C minimum and maximum. It selects the candidate nearest the previous C position (starting from 0°). If no equivalent lies within the physical limits, generation fails with an error rather than bypassing the limit.

For **bed rotation**, the wrapped C value is emitted with the opposite sign. Tool C-axis limits are not applied in bed mode because they describe tool rotation, not the bed's mechanics. This does not mean bed travel is unlimited: the generator does not configure a bed travel range or check cable clearance.

Choosing the nearest equivalent within limits is not a machine-specific unwind planner. The generated path can still require motion that is impractical for a particular head, bed, cable bundle, or controller. The generator does not solve rotary-axis inverse kinematics, compensate XY for bed rotation, or plan a safe unwind and rewind. Check every axis move and the real machine envelope before printing.

## 9. Bed placement, skirt, and purge line

The specimen is centered at the configured print center. The origin can be interpreted at a bed corner or at its center. For rectangular beds, the specimen bounds plus configured skirt and purge-line bounds must fit within the selected bed limits. For circular beds, the generator checks the corners of the combined rectangular extents against the bed circle; this can conservatively reject placements that might fit if their exact shapes were considered.

Pre-print priming is controlled separately from the specimen walls. The optional purge-line setting makes two parallel passes at the start of the first layer. Each pass has length `max(minimumPurgeLength, specimen width)`; the default minimum is 30 mm per pass. Their centerlines use the first-layer Slic3r-compensated pitch, so the two deposited lines overlap slightly. The passes are connected at one end as a serpentine path to limit unnecessary travel. The configurable priming extrusion multiplier defaults to 200% and applies to both purge paths and skirt paths; this is a commanded flow multiplier, not a claim that the physical line width doubles.

Skirt priming is independently toggleable. Its loops are added to the first layer at the configured distance from the specimen and use the same compensated centerline spacing. Bed-fit checks include enabled purge lines and skirts. A skirt is not a brim: it does not attach to the specimen footprint.

## 10. G-code emission and print settings

After validation, the generator creates paths for every layer and checks that the complete toolpath stays within 50,000 paths and 500,000 moves. It emits absolute XYZ positioning (`G90`) and absolute extrusion (`M82`) in the default start block, optionally homes axes and heats the bed/hotend, selects a non-default tool, sets acceleration, applies the selected pressure-advance command, and resets E with `G92 E0`.

At each layer it emits the configured first-layer or regular fan speed. Travel to a new path uses `G0`; the generator retracts when the XY travel distance meets the configured threshold. Retraction can use firmware `G10`/`G11` or explicit E moves. Optional Z-hop raises travel Z during a qualifying retracted move, then lowers it before extrusion. Extrusion moves use `G1`; the configured speeds in mm/s are converted to G-code feed rates in mm/min by multiplying by 60.

Pressure advance output depends on the selected firmware dialect: Klipper `SET_PRESSURE_ADVANCE`, Marlin `M900`, RepRapFirmware `M572`, or a comment for generic mode. Firmware commands and retraction semantics vary by installation and configuration; these generated commands must be verified for the target firmware.

If custom start G-code is supplied, it replaces the generated start block; custom end G-code similarly replaces the generated end block. The placeholders `[BED_TEMP]`, `[HOTEND_TEMP]`, and `[TOOL_INDEX]` are substituted. The default end block retracts if configured, raises Z, disables hotend and bed heating, turns off the part-cooling fan (`M107`), and disables motors (`M84`).

## 11. Preview behavior

The slider can select any generated layer and marks the first, middle, and last layers as convenient anchors. The preview draws only the selected layer and all lower layers; higher layers are hidden, and the specimen body is shortened to the selected Z height. Lower-layer paths are batched without direction arrows and faded according to their height; the selected layer retains path-direction arrows. The first layer includes enabled purge and skirt paths. Toolpaths are colored by type by default (purge/skirt, walls, solid infill, and sparse infill), and the color-by-type option can be disabled to use one uniform path color. The nozzle model helps explain tilt, but the visualization is not a simulation of firmware motion, bead shape, collision, or multi-axis kinematics. Dragging the nozzle is a preview-only interaction and does not change generated G-code.

## 12. Validation checklist and limitations

The generator rejects invalid dimensions and setting ranges, unsupported shape/pattern/mode values, impossible wall fits, non-finite values, layer heights below the nozzle-tip heuristic, bed-fit failures, unsupported tilt/axis combinations, and rotary moves outside the configured A/B or tool-C limits. It also limits layer count and generated path complexity.

Validation cannot prove a print is safe. Before running a generated file:

1. Confirm the firmware dialect, axis names, axis signs, home positions, and rotary kinematics.
2. Confirm the nozzle-tip and tool-body clearances throughout the full tilted motion, not just the layer-height heuristic.
3. Confirm the bed and the specimen, skirt, and purge line fit the actual reachable area.
4. Review start/end code, temperatures, tool selection, pressure advance, retraction, and fan commands for the installed firmware.
5. Inspect the output and perform a safe dry run with conservative motion settings before printing.

The generator does not import calibration-matrix results automatically. Layer height and extrusion multiplier are editable starting values; use measurements from the applicable nozzle/material/printer calibration to choose them.
