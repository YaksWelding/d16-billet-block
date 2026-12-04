# D16 Billet Block

An open-source billet aluminum engine block for the Honda D-series (D16), designed to be machined on a 3-axis CNC mill.

![D16 billet block](images/render-iso.png)

> **Status: early design (v0.1). Not ready to machine.** Many dimensions are still estimates. Read [docs/measured-vs-estimated.md](docs/measured-vs-estimated.md) before trusting any number in this model.

## What's here

| Folder | Contents |
|---|---|
| `cad/` | STEP (any CAD) and F3D (Fusion) exports of the current model |
| `drawings/` | PDF drawings |
| `probe-data/` | Raw CNC12 digitize files from a stock D16 block |
| `scans/` | 3D scans of stock D16 blocks and parts (STL/OBJ/PLY) |
| `print/` | 3D-printable test-fit models, templates and jigs |
| `docs/` | Design notes, what's measured vs estimated, machining notes |

**View in your browser (no account needed, downloads allowed):** https://a360.co/4jX587b

**Download:** [STEP](cad/d16-billet-block.step) (any CAD) · [F3D](cad/d16-billet-block.f3d) (Fusion)

| | |
|---|---|
| ![Other side](images/render-iso-2.png) | ![Underside](images/render-bottom-iso.png) |

## Basic specs

| | |
|---|---|
| Bore | 75 mm (stock), dry sleeves |
| Stroke | 90 mm |
| Deck height | 212 mm (8.347 in) |
| Bore spacing | 84 mm |
| Main journals | 55 mm |
| Deck | Closed, 12.7 mm bolt-in deck plate |
| Bottom end | Main girdle (ladder) |

Model units are millimeters. Origin is the deck surface (Z = 0), crank centerline is at Z = −212, +X is the transmission end.

## How to help

The most useful contributions right now are **real measurements from stock D16 blocks**, especially:

- Transmission bellhousing bolt pattern
- Oil pump and water pump bolt patterns
- Oil pan rail outline and bolt pattern
- Engine mount and bracket boss locations
- **3D scans** of a stock D16 block (whole block or just the transmission face, front face, oil pan rail or sides)
- **Test prints** of the fit-check models: print one, try it on your stock parts, and report what doesn't line up

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to send them in.

## 3D scanning and 3D printing

**Scans** fill in what the probe data doesn't cover yet. They're used as reference to trace and check the CAD, not as final geometry: a scan tells us where a feature is, then the feature gets modeled cleanly. See [docs/3d-scanning.md](docs/3d-scanning.md).

**Printed parts** are for checking fit before cutting aluminum: deck and pan rail templates, bolt pattern checkers, and a scale model of the block. **Printed parts are not engine parts.** See [docs/3d-printing.md](docs/3d-printing.md).

## License

Hardware design files are licensed under the **CERN Open Hardware Licence v2 – Strongly Reciprocal (CERN-OHL-S-2.0)**. See [License](License).

## Disclaimer

This is an experimental engine component. Use at your own risk. Verify every dimension against your own parts before machining.
