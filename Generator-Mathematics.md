# Generator mathematics and implementation

This page explains the calculations used by the primitive tilting-nozzle G-code generator. It describes the implementation as it exists in this repository; it is not a general description of every slicer or multi-axis printer.

## Using the generator

Open the [Primitive G-code Generator](https://crispybuttermilkchickensalad.github.io/6-axis-3dp-calibration/) in a browser. The static app has no build step or runtime dependencies.

To run a local copy, serve the repository root with a static HTTP server, for example:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000`. Run the generator tests with `npm test` using Node.js.

The generated download name can be edited in the preview panel. Enter the name without an extension; the app appends `.gcode`.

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

Sparse pattern definitions follow the descriptions in the [OrcaSlicer strength settings patterns guide](https://github.com/OrcaSlicer/OrcaSlicer/wiki/strength_settings_patterns), simplified for these primitive calibration specimens. Pattern cards use the same purple palette and show top-down toolpaths; layered patterns use subdued strokes for earlier layers and a stronger stroke for the current layer.

### Solid skin patterns

- **Monotonic** fills the interior with parallel lines at one line-width spacing. Rows alternate direction and are joined into a serpentine path to reduce separate travel moves. The direction alternates by 90 degrees on successive layers. The default base rotation is 45 degrees.
- **Concentric** repeatedly offsets the specimen outline inward by one line width, producing nested rectangular or polygonal circular loops. The infill rotation does not affect this pattern.

### Sparse patterns

- **Rectilinear** lays down one set of separate parallel scan lines per layer. The base angle alternates by 90 degrees on the next layer, so the line directions are perpendicular on successive layers.
- **Grid** combines two scan-line sets 90 degrees apart on each layer. The perpendicular pair repeats on the next layer, so it does not have rectilinear's single-direction 90-degree alternation.
- **Triangles** combines three scan-line sets at the configured base angle and 60 and 120 degrees from it. The same three directions are used on every layer; the pattern is not rotated by 90 degrees between layers.
- **Honeycomb** tiles regular hexagons with shared edges instead of drawing each cell as a separate, overlapping loop. For density fraction `d = densityPercent / 100`, the nominal cell radius is `r = 2 * lineWidth / (sqrt(3) * d)`, based on the approximate line length per area of a hexagonal grid. Cell centers are spaced `sqrt(3) * r` horizontally and `1.5 * r` vertically, with alternate rows offset by half the horizontal pitch; vertices are rotated 30 degrees. Duplicate shared edges are removed, then each remaining edge is clipped to the rectangle or circle at the infill inset. Since the inset includes the configured infill-to-wall overlap, boundary paths reach the intended wall overlap rather than stopping at the nearest complete hexagon. The density remains approximate because of clipping and shape boundaries.
- **Cubic · 3D** approximates a corner-down cubic lattice by slicing three line families at the configured base angle and 120 and 240 degrees from it. Each family uses the normal sparse-infill pitch, `spacing = lineWidth / (densityPercent / 100)`. At layer height `Z`, all three families shift by `Z / sqrt(2)` modulo that spacing. The continuously height-driven phase makes triangular cross-sections grow and shrink as the slices progress; it is not a fixed per-layer phase cycle and the pitch is not tripled. This is still a planar toolpath approximation of a three-dimensional lattice, not a volumetric mesh.
- **Gyroid · 3D** samples contours of the implicit gyroid surface `sin(X) cos(Y) + sin(Y) cos(Z) + sin(Z) cos(X) = 0` at each deposited Z height. X and Y are rotated by the configured infill angle; the gyroid cell period is `3 * lineWidth / sqrt(densityPercent / 100)`. Marching squares interpolates the zero crossings, connects adjacent contour segments, and clips them to the inset specimen. Grid sampling is limited to five million cells per generated model for safety. The density-to-period relation and discretization are approximations, but the paths follow a three-dimensional gyroid surface rather than independent sine-wave rails.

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

### Machine axes and rotary checkboxes

The **Rotary axis / rotation about** checkboxes follow the axis count. 3-axis: all unchecked and greyed out; tilt angle, orientation, angle mode and A/B/C limits are disabled, the tilt is treated as 0°, and no A, B or C words are generated. 4-axis: exactly one of A (X-axis) or B (Y-axis) can be selected; selecting one deselects the other. 5-axis: exactly two of A, B and C are selected (default A+B); ticking a third axis replaces the older pick and unchecking is not allowed. With A+B an **Absolute tilt about** select chooses the tilt axis; with A+C or B+C the tilt axis is the remaining A or B. Limits and the C-mode select are enabled only for axes that exist. 6-axis: A, B and C are checked and locked.

### Tool-centre-point assumption

The emitted XYZ is the point on the part where the nozzle tip should be, and A/B/C words are pure angles. The generator does not add XYZ offsets for tilt, so the machine must have tool-centre-point control (RTCP / TCP / G43.4 or a kinematic that pivots about the nozzle tip) enabled. Without it the tip drifts as the angle changes. The G-code header and page note state this assumption.

### Adaptive angle

Adaptive mode computes the two tilt components for each segment. Let `α` be the configured tilt angle and `φ = heading + orientationOffset`:

`A = α * sin(φ)`; `B = -α * cos(φ)`

For a 5-axis A+C machine the tilt axis is fixed at `A = α` and `C = wrapTo180(φ - 90°)`; for B+C it is `B = -α` and `C = wrapTo180(φ)`, so C swings the single tilt toward the bead-relative azimuth (tool or bed mode as in section 8). The implementation requires at least five axes for adaptive mode. These equations are the generator's selected coordinate convention, not a general inverse-kinematics solution. Axis signs and physical interpretation must be checked against the printer controller and mechanism.

## 8. Six-axis C rotation and limits

In six-axis adaptive mode, the generator also calculates a C heading by wrapping the orientation-adjusted heading into the range `[-180°, 180°)`:

`Crequested = wrapTo180(heading + orientationOffset + 180°)`

For **tool rotation**, the generator considers equivalent angles `Crequested + 360° * k` that fall inside the configured C minimum and maximum. It selects the candidate nearest the previous C position (starting from 0°). If no equivalent lies within the physical limits, generation fails with an error rather than bypassing the limit.

For **bed rotation**, the wrapped C value is emitted with the opposite sign. Tool C-axis limits are not applied in bed mode because they describe tool rotation, not the bed's mechanics. This does not mean bed travel is unlimited: the generator does not configure a bed travel range or check cable clearance.

Choosing the nearest equivalent within limits is not a machine-specific unwind planner. The generated path can still require motion that is impractical for a particular head, bed, cable bundle, or controller. The generator does not solve rotary-axis inverse kinematics, compensate XY for bed rotation, or plan a safe unwind and rewind. Check every axis move and the real machine envelope before printing.

## 9. Bed placement, skirt, and purge line

The specimen is centered at the configured print center. The origin can be interpreted at a bed corner or at its center. For rectangular beds, the specimen bounds plus configured skirt and purge-line bounds must fit within the selected bed limits. For circular beds, the generator checks the corners of the combined rectangular extents against the bed circle; this can conservatively reject placements that might fit if their exact shapes were considered.

Pre-print priming is controlled separately from the specimen walls. The optional purge-line setting makes two parallel passes at the start of the first layer. Each pass has length `max(minimumPurgeLength, specimen width)`; the default minimum is 30 mm per pass. Their centerlines use the first-layer Slic3r-compensated pitch, so the two deposited lines overlap slightly. The passes are connected at one end as a serpentine path to limit unnecessary travel. The priming extrusion multiplier `m` defaults to 150% and applies to purge, skirt and brim paths. The overlap is tied to it: priming line spacing is `m * (w - h(1 - pi/4))` (the normal first-layer pitch scaled by `m`), and priming bead width is that spacing plus `h(1 - pi/4)`. The second purge line, skirt loops and brim loops all use this spacing, so a larger multiplier spaces them further apart while commanding proportionally more flow.

Skirt priming is independently toggleable. Its loops are added to the first layer at the configured distance from the specimen and use the same compensated centerline spacing. Bed-fit checks include enabled purge lines and skirts. The optional **brim** adds `N` loops against the specimen on the first layer (printed outer to inner), spaced by the priming spacing; its width is `(N - 1) * spacing + beadWidth/2` and the width and line-count fields stay linked. The skirt and purge line are offset outward by the brim width. For several samples the brim must be narrower than half the sample spacing, otherwise generation fails.

## 10. G-code emission and print settings

After validation, the generator creates paths for every layer and checks that the complete toolpath stays within 50,000 paths and 500,000 moves. It emits absolute XYZ positioning (`G90`) and absolute extrusion (`M82`) in the default start block, optionally homes axes and heats the bed/hotend, selects a non-default tool, sets acceleration, applies the selected pressure-advance command, and resets E with `G92 E0`.

At each layer it emits the configured first-layer or regular fan speed. Travel to a new path uses `G0`; the generator retracts when the XY travel distance meets the configured threshold. Retraction can use firmware `G10`/`G11` or explicit E moves. Optional Z-hop raises travel Z during a qualifying retracted move, then lowers it before extrusion. Extrusion moves use `G1`; the configured speeds in mm/s are converted to G-code feed rates in mm/min by multiplying by 60.

Pressure advance output depends on the selected firmware dialect: Klipper `SET_PRESSURE_ADVANCE`, Marlin `M900`, RepRapFirmware `M572`, or a comment for generic mode. Firmware commands and retraction semantics vary by installation and configuration; these generated commands must be verified for the target firmware.

If custom start G-code is supplied, it replaces the generated start block; custom end G-code similarly replaces the generated end block. The placeholders `[BED_TEMP]`, `[HOTEND_TEMP]`, and `[TOOL_INDEX]` are substituted. The default end block retracts if configured, raises Z, disables hotend and bed heating, turns off the part-cooling fan (`M107`), and disables motors (`M84`).

The downloaded filename is user-editable; the `.gcode` extension is appended automatically.

## 11. Preview behavior

The slider can select any generated layer and marks the first, middle, and last layers as convenient anchors. The preview draws only the selected layer and all lower layers; higher layers are hidden, and the specimen body is shortened to the selected Z height. Lower-layer paths are batched without direction arrows and faded according to their height; the selected layer retains path-direction arrows. The first layer includes enabled purge and skirt paths. Toolpaths are colored by type by default (purge/skirt, walls, solid infill, and sparse infill), and the color-by-type option can be disabled to use one uniform path color. The nozzle's eight-sided tip face is inscribed in a circle whose diameter is the configured nozzle tip diameter. Its tapered body is illustrative; the preview does not simulate the nozzle hole, firmware motion, bead shape, collision, or multi-axis kinematics. The **Simulated solid** option draws each bead as a shaded tube (dark rim, body, highlight) to resemble a slicer's solid preview and to separate overlapping same-colour walls. It is off by default and shows a warning when enabled, because drawing every bead can slow the preview and the whole page for tall or dense specimens. Dragging the nozzle is a preview-only interaction and does not change generated G-code.

## 12. Mechanical samples

Print setup has a **Sample type** toggle. *Primitive samples* keeps the cube, cuboid and cylinder with their geometry inputs. *Mechanical samples* offers three labelled tests whose dimensions follow the ASTM or ISO standard chosen in the **Dimension standard** list. Specimens print flat with the long axis along X and the thickness along Z, centred on the origin. The geometry inputs are replaced by the standard dimensions, and selecting a mechanical sample sets sparse infill density to 100% (so the solid pattern is used); the previous value is restored when returning to primitive samples. Density can still be changed afterwards.

| Test | ASTM | ISO | Overall L × W × T (mm) | Key features |
|---|---|---|---|---|
| Tensile | D638 Type I | 527-2 Type 1A (general method ISO 527-1) | 165 × 19 × 3.2 / 170 × 20 × 4 | Narrow section 13 × 57 mm, shoulder R 76 mm, gauge 50 mm, grips 115 mm / narrow 10 × 80 mm, R 24 mm, gauge 75 mm, grips 115 mm |
| Flexural | D790 | 178 | 127 × 12.7 × 3.2 / 80 × 10 × 4 | Plain bar; three-point support span 16:1 of thickness (51.2 mm / 64 mm) |
| Impact | D256 (Izod, Notch A) | 180/1A | 63.5 × 12.7 × 3.2 / 80 × 10 × 4 | 45° V-notch, 0.25 mm tip radius, centred on the +Y edge; 2.54 mm deep (ASTM) / 2.0 mm deep (ISO) |

The ISO 527-1 standard defines the general principles; the Type 1A dog-bone geometry used here is the one tabulated in ISO 527-2. ISO 180 type 1A is the Izod notched specimen. Check the current edition of each standard before using results for qualification.

Because these outlines are not rectangles or circles, walls, skirt, solid and sparse infill use a polygon region. The outline is sampled into a signed-distance grid (positive inside). Walls and concentric infill are marching-squares contours of that field at the same offsets used for primitives (`lineWidth/2 + w·spacing`, then the infill inset). Straight scan lines (monotonic, rectilinear, grid, triangles, honeycomb, cubic, gyroid) are clipped to the points where the field is at least the inset deep. Simplification tolerance is 0.004 mm. The wall-count check uses the narrowest feature (neck width for tensile, remaining ligament for impact).

### Orientation, count and spacing

Three orientation toggles choose which specimen axis points along Z:

| Orientation | Footprint (X × Y) | Build height |
|---|---|---|
| Flat | length × width | thickness |
| Side (on its edge, notch facing up) | length × thickness | width |
| Upright (on its end) | width × thickness | length |

Side and upright samples are sliced at the mid-height of each layer: the specimen outline is intersected with that plane (even-odd edge crossings) giving one or more rectangles, and walls, skirt and infill use a rectangle-union region built from them. A side-orientation tensile bar therefore splits into two grip blocks above the neck width. Upright samples are tall (a 170 mm tensile bar needs roughly 850 layers) and are limited by the 2000-layer and path-count safeguards.

**Number of samples** (1 to 10) and **Sample spacing** (default 4 mm) place identical footprints on a row-major grid whose rows are centred on the group. The generator tries every column count, keeps the arrangements whose group footprint (plus skirt margin and the purge line) fits the bed, including the circular-bed corner test, and picks the smallest bounding-box area. If none fit, the error states the largest count that does. The purge line sits in front of the whole group, and a single skirt surrounds the group's bounding box rather than each sample.

### Automatic tensile support

Side-orientation tensile bars have an overhang: the neck is narrower than the grips, so it bridges the gap between them. For this case only, an **Automatic support** option (on by default) fills the space between the two grip blocks up to the neck underside. At each layer the support is the gap between the part's cross-section intervals taken at height z + interface spacing, shrunk by one line width of clearance on each side. This keeps the support clear of the part and leaves a vertical **support interface spacing** (default 0.5 mm, 0-5 mm) between the top of the support and the bridge above. Each region gets a perimeter loop plus a zigzag of ribs every ~3 mm. The **first layer** of the support is a solid raft: every support region is filled with solid monotonic lines at the normal line pitch (roof and rib settings apply from layer 2 up). The raft keeps one line width of clearance from the sample, and when a brim is enabled the brim is generated around the sample plus raft as one footprint, so the brim loops adjoin the raft edges. **Roof layers** (default 2 layers at 45% density, both editable; the checkbox turns them off) improve the overhang surface: for each layer, the part of the support that is not still covered by the support `roofLayers * layerHeight` higher is printed as a monotonic snake of solid lines instead of ribs, at spacing `(w - h(1 - pi/4)) / density`. The line direction alternates between X and Y each layer. Supports are not available for any other specimen or orientation.

## 13. Validation checklist and limitations

The generator rejects invalid dimensions and setting ranges, unsupported shape/pattern/mode values, impossible wall fits, non-finite values, layer heights below the nozzle-tip heuristic, bed-fit failures, unsupported tilt/axis combinations, and rotary moves outside the configured A/B or tool-C limits. It also limits layer count and generated path complexity.

Validation cannot prove a print is safe. Before running a generated file:

1. Confirm the firmware dialect, axis names, axis signs, home positions, and rotary kinematics.
2. Confirm the nozzle-tip and tool-body clearances throughout the full tilted motion, not just the layer-height heuristic.
3. Confirm the bed and the specimen, skirt, and purge line fit the actual reachable area.
4. Review start/end code, temperatures, tool selection, pressure advance, retraction, and fan commands for the installed firmware.
5. Inspect the output and perform a safe dry run with conservative motion settings before printing.

The generator does not import calibration-matrix results automatically. Layer height and extrusion multiplier are editable starting values; use measurements from the applicable nozzle/material/printer calibration to choose them.
