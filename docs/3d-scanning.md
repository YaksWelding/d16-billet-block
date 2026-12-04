# 3D scanning

Scans are reference data. They tell us where features are on a stock D16 block; the CAD is then modeled from clean geometry (lines, arcs, holes) placed to match. Scan meshes never go straight into the final model.

## What's most useful right now

In order of priority:

1. **Transmission face**: bellhousing bolt pattern and dowels
2. **Front (timing) face**: oil pump and water pump mounting faces and bolt patterns
3. **Oil pan rail**: outline and bolt holes
4. **Both long sides**: bracket bosses, mounts, sensor and drain ports
5. **Whole block**, for overall shape

A partial scan of one face is very useful. It doesn't need to be the whole block.

## Getting a usable scan

- **Clean the block** and remove loose parts. Bare aluminum is shiny, so use scanning spray or a light dusting of developer/dry shampoo on reflective areas.
- **Use targets or markers** if your scanner supports them, especially on big flat faces.
- **Check the scale.** Measure something known in the scan: bore spacing should be 84.0 mm, bore 75 mm (stock). Note the result when you submit.
- **Scan holes from straight on.** Bolt holes are where most scans go soft. Calipers on hole spacing are a good cross-check.
- **Don't let the software fill holes** on features we care about. Leave gaps open.

## Formats

- Mesh: STL, OBJ or PLY, in **millimeters**
- Keep the raw scan, plus the cleaned version if you made one
- Over 25 MB: link it in an Issue (Google Drive, Dropbox, etc.) instead of committing it

## Aligning to the model

The model's coordinate system:

- Z = 0 at the deck face, Z up
- X along the crank, +X toward the transmission
- Origin on the deck, on the bore centerline, centered between cylinders 2 and 3

If you align your scan to this before sending it, say so. If not, that's fine; we'll align it.

## Accuracy

Phone and hobby scanners are usually good to about ±0.5 mm or worse. That's fine for finding where a boss is, but **bolt patterns and anything that seals should be confirmed with a probe, calipers, or a CMM** before anyone machines from them.
