# Contributing

## Sending measurements

Open an **Issue** with:

1. What you measured (for example: "trans bellhousing bolt pattern")
2. The block it came from (engine code, for example D16Z6, D16Y8)
3. How you measured it (CMM, CNC probe, calipers, scan)
4. Your numbers, with units, relative to a clear datum (bore 1 center, deck face, crank centerline)
5. Photos with a scale reference if you can

### CNC probe data

Raw digitize files go in `probe-data/` through a pull request. In the same PR, include:

- Probe tip effective diameter, and how it was calibrated
- Whether the file is the raw ball-center path (no compensation) or already compensated

## Changing the CAD

The Fusion model has one maintainer, who merges changes into the master model. To propose a geometry change:

1. Open an Issue describing the change and why.
2. If you modeled it, attach a STEP of just the changed area, or link a Fusion share.

Exports in `cad/` are regenerated from the master model on each release. Please don't edit them directly.
