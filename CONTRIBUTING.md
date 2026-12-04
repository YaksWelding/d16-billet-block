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

### 3D scans

Add scans to `scans/` through a pull request (or link them in an Issue if they're over 25 MB). Include:

- Scanner and software used, and its stated accuracy
- Engine code of the block (D16Z6, D16Y8, etc.)
- Whether the scan is scaled to real size, and how you checked it (for example: measured bore spacing in the scan = 84.0 mm)
- Units (mm preferred)
- Which surfaces were scanned and which were filled or guessed by the software

### Test-fit prints

If you print a fit-check model, open an Issue with:

- Which model, which printer, material, and whether you scaled it
- Photos of it sitting on your stock parts
- Where it's off and by how much (feeler gauge or calipers is fine)

## Changing the CAD

The Fusion model has one maintainer, who merges changes into the master model. To propose a geometry change:

1. Open an Issue describing the change and why.
2. If you modeled it, attach a STEP of just the changed area, or link a Fusion share.

Exports in `cad/` are regenerated from the master model on each release. Please don't edit them directly.
