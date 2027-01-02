# paperclip

A small CoreXY 3D printer inspired by the [Voron V0](https://vorondesign.com/voron0.2), built for speed and power efficiency. It has two power sources: USB-C for low-power printing with the bed off, and a 24 V supply for full power.

![paperclip, front view](images/front.png)

## Specs

| | |
|---|---|
| Motion | CoreXY |
| Bed | 120 × 120 mm, heated |
| Frame | 1515 aluminium extrusion, 220 mm |
| Rails | MGN9 linear rails on X, Y and Z |
| Z axis | Belt driven, 3:1 reduction |
| Extruder | ProtoXtruder 2.0, direct drive |
| Hotend | TZ V6 2.0 |
| Mainboard | BTT SKR Pico |
| Host | Raspberry Pi Zero 2 W running Klipper |
| Printed parts | Yellow ABS |

## Two ways to power it

I'm designing a custom power board that takes either input and feeds the printer:

- **USB-C:** up to 100 W (20 V, 5 A). The heated bed stays off in this mode.
- **24 V power supply:** up to 300 W, with everything running.

The board tells the Pi which source is connected, so Klipper knows whether it can use the bed. The KiCad files are in [`src`](src).

## Motor mounts

![paperclip, back view](images/back.png)

The XY motor shafts are held by a second bearing above the pulley, so the belts can be tight without bending the shaft.

## Status

- [x] Gantry, belt path and Z axis designed
- [x] Power board schematic
- [ ] Power board layout
- [ ] Electronics mounts
- [ ] Order parts
- [ ] Build and first print

The full build log is in [journal.md](journal.md).
