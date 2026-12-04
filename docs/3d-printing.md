# 3D printing

> **Printed parts are for test-fitting and planning only. Do not run a printed part on an engine.**

Printing is the cheap way to catch mistakes before cutting a block out of aluminum. Files go in `print/` as STL (mm) plus the source in Fusion or STEP.

## Fit-check models

| Model | What it checks |
|---|---|
| **Deck template**: 3 mm plate of the deck outline with bores and head bolt holes | Lay it on a stock block or a head gasket. Bores and bolt holes should line up |
| **Pan rail template**: thin outline of the rail with pan bolt holes | Lay it on a stock pan or block. Checks the photo-estimated rail and bolt pattern |
| **Transmission face template** (once modeled) | Hold against a transmission or stock block. Bolt holes and dowels should line up |
| **Front face template** (once modeled) | Checks oil pump and water pump bolt patterns |
| **Scale model**: whole block at 1:4 or 1:2 | Overall look, setups and fixturing planning |

Templates only need to be 2–3 mm thick. Print them flat, at 100% scale, and **measure one known dimension first** (bore spacing 84 mm). Printers shrink and stretch a little, so check before deciding the CAD is wrong.

## Print settings (suggested)

- PLA or PETG, 0.2 mm layers, 3+ walls, 20% infill is plenty
- Templates: print flat on the bed, no supports
- Large templates may need to be split into pieces; add alignment pins or a dovetail so they go back together square

## Shop aids

Printed jigs and helpers that are fine to use in the shop:

- Drill and tap guides for the side bosses
- Probe and fixture locating aids
- Soft-jaw inserts and protective covers for machined faces

## Reporting results

Open an Issue with photos of the print on your stock parts, which model, your printer and material, and where it's off and by how much.
