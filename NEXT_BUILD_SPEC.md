# Next Build Specification

## Goal
Upgrade the Mapper into a reliable spatial venue-data authoring tool, managed through GitHub and compatible with the future simulation engine.

## 1. GitHub foundation
Preserve the v3.5 baseline, use commits/tags for stable milestones, and avoid destructive changes. Maintain compatibility with existing venue JSON where possible.

## 2. Water-boundary constraint
Water polygons define the valid underwater area. Depth zones, transitions and underwater features should be validated against water. Prefer constrained drawing or clipping; at minimum, flag invalid geometry and report/block it during export.

## 3. Depth gradient model
Depth zone polygons remain source data. Add transition data and derive a continuous spatial depth surface. Gradients may be enabled between selected adjacent zones, with configurable width and method. Sharp drop-offs must remain possible. Gradients must stay inside mapped water. Coordinate queries must return numerical depth. Store zones and transition parameters, not only colours.

## 4. Depth colour overlay
Display the calculated depth surface within water using a shallow-to-deep palette, legend/units, optional depth labels and overlay toggle. Update as source depth and transitions change.

## 5. Multiple pegs per venue
Keep shared venue data separate from peg data. Support multiple pegs, each with ID/name, angler position, direction, sector/access area, casting limit, restrictions/obstacles and optional notes.

## 6. Underwater features
Interpret weed and bottom data against local calculated depth. Weed height is measured upward from bed; weed polygons may cross depth zones, and local depth is evaluated spatially.

## 7. Export package
Eventually include venue metadata/photo/dimensions, surface, depth zones/transitions/queryable surface, bottom, weed, habitat, obstacles, stocks, pegs and validation.

## 8. Regression testing
Use the test peg and inspect coordinates, round trip, feature geometry/counts, stock data, depth/gradient results, water constraint, peg data and mobile usability.

## Build order
1. GitHub migration/baseline. 2. Data model/validation. 3. Water constraint. 4. Depth transitions and query. 5. Gradient overlay/legend. 6. Peg architecture. 7. Weed/local-depth integration. 8. Portable export and regression tests.

## Status
This is a specification. These features are not implemented in the preserved baseline.
