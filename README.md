# D16 Billet Block

An open-source billet aluminum engine block for the Honda D-series (D16), designed to be machined on a 3-axis CNC mill.

> **Status: early design (v0.1). Not ready to machine.** Many dimensions are still estimates. Read [docs/measured-vs-estimated.md](docs/measured-vs-estimated.md) before trusting any number in this model.

## What's here

| Folder | Contents |
|---|---|
| `cad/` | STEP (any CAD) and F3D (Fusion) exports of the current model |
| `drawings/` | PDF drawings |
| `probe-data/` | Raw CNC12 digitize files from a stock D16 block |
| `docs/` | Design notes, what's measured vs estimated, machining notes |

**View in browser:** _(Fusion public link goes here)_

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

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to send them in.

## License

Hardware design files are licensed under the **CERN Open Hardware Licence v2 – Strongly Reciprocal (CERN-OHL-S-2.0)**. See [License](License).

## Disclaimer

This is an experimental engine component. Use at your own risk. Verify every dimension against your own parts before machining.
