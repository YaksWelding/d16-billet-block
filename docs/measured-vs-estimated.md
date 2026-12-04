# Measured vs estimated

Every dimension in the model falls into one of these groups. Only **Measured** and **Stock spec** should be trusted.

## Measured (probed from a stock D16 block)

Digitized with a CNC touch probe. Effective tip diameter 0.1131 in (ring-gauge calibrated), so probe compensation is **0.0566 in (1.4376 mm) per side**: offset **inward** on outside profiles and **outward** on bores and pockets.

- Deck outline
- Water jacket outer wall
- Head bolt hole locations

Known issue: the deck outline has scan noise (some corners under 1 mm radius, a few 2–3 mm fins). Planned: keep it exact for the top 15–20 mm at the gasket area and smooth it below.

## Stock spec (published)

- Bore 75 mm, stroke 90 mm
- Deck height 212 mm (8.347 in)
- Bore spacing 84 mm
- Main journal 55 mm

## Design choices / placeholders (not D16 stock)

| Parameter | Value | Note |
|---|---|---|
| `sleeve_od` | 80 mm | Placeholder: set to actual sleeve OD minus press fit |
| `deck_thick` | 12.7 mm | Closed-deck plate thickness |
| `jacket_depth` | 110 mm | Too deep and narrow to machine conventionally. Open question |
| `main_bore` | 59 mm | Verify against bearing shells |
| `main_bolt_y` | ±42 mm | Main cap bolt spacing, verify |
| Main girdle | ±100 mm × 50 mm | Ladder design, not stock D16 |
| Oil gallery | Y −117, Z −160 | In the crankcase side wall, drilled from both ends |

## Estimated from photos (±3 mm or worse)

Scaled from photos of a stock block using the 84 mm bore spacing.

- Pan rail width (256 mm) and inner edge
- Oil pan bolt pattern (5 per side, M6)
- Lower transmission flange ears and holes
- Side bracket bosses, sensor boss, coolant drain boss, engine number pad
- Bulkhead drain notches
- Dipstick port

## Not modeled yet

- Transmission bellhousing bolt pattern
- Oil pump and water pump mounting faces and bolt patterns
- Rear main seal bore
- Engine mount bosses
