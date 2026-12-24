# Orbike 3D print model, version 7.1, scale 1:10

[![Model: v7.1-1.0](https://img.shields.io/badge/model-v7.1--1.0-ee7a14)](docs/R21-print-model-v7.1.md)
[![Updated: 2026-12-24](https://img.shields.io/badge/updated-2026--12--24-5a6270)](docs/R21-print-model-v7.1.md)
[![Hardware: CERN-OHL-S-2.0](https://img.shields.io/badge/hardware-CERN--OHL--S--2.0-b5efff)](LICENSE)
[![Discord](https://img.shields.io/badge/chat-Discord-5865f2)](https://discord.gg/kVjJN4uqZz)
[![Website](https://img.shields.io/badge/website-orbike.me-ee7a14)](https://orbike.me)

A printable model of [Orbike](https://orbike.me) version 7.1 that shows how the vehicle works: the rider's seat leans, the wheels stay flat, the handlebar steers the front wheels, and the pedals turn the rear ones through a shaft in the middle of the lean joint.

Looking for the simpler version 6? See [earlier versions](#earlier-versions).

![Render of the assembled model: a rider in a helmet above two black spheres with white dots](docs/images/model.jpg)

> **Nobody has printed this model yet.** On the computer nothing collides and every file slices, but fits on real plastic are untested. Expect mistakes, start with the [fit test](docs/assembly.md#1-fit-test), and please [tell us what happened](https://github.com/orbike-me/orbike-3d-print/issues/new?template=result.yml). The picture above is a render.

## What moves

| Motion | Range | Notes |
| --- | --- | --- |
| Leaning cradle | ±35° | rises by 2.2 mm on a cam, like 22 mm on the full-size vehicle |
| Front wheels steer with the handlebar | ±22° | the handlebar turns by about 15° |
| Pedals and rear wheels | full turn | 4.11 wheel turns per crank turn, the same as in version 7.1; works while leaning |
| Rear wheels | roll freely forwards | a ratchet in each wheel, so you can push the model without turning the pedals |
| Motor pinion | full turn | turns with the rear axle; there is no motor inside |
| Spheres | fixed | as in the real design; light imitates the rolling |

![The model leaning while both spheres stay level](docs/images/lean.jpg)

![The drive in orange, from the cranks to the rear axle, with the near halves of the spheres and body removed](docs/images/drive.jpg)

## Print it

| | |
| --- | --- |
| Parts | 102 parts of 70 types, on 8 plates |
| Size | 249 mm long, 68 mm wide, about 156 mm high with the rider |
| Printer bed | 175 × 175 × 165 mm or larger |
| Settings | 0.4 mm nozzle, 0.16 mm layers, 3 perimeters, 20% infill |
| Time and material | about 54 hours and 366 g with supports, estimated in PrusaSlicer |

1. Print the three `00_fit_test` files and check the fits.
2. Print the plates from [`plates`](plates), or single parts from [`stl`](stl). Do not scale or rotate them.
3. Follow the [assembly guide](docs/assembly.md). Build the rear axle, one rear wheel and the front gearbox first: they show quickly if your printer handles the gears and the ratchets.

| Plate | Contents | Supports | Time | Material | Suggested colour |
| --- | --- | --- | ---: | ---: | --- |
| [01](plates/plate_01_A.stl) | frame, axle modules, wheels, knuckles | yes | 8.3 h | 55 g | grey or metallic |
| [02](plates/plate_02_B.stl) | cockpit, column, seat, hanger, front gearbox, crank with gear, ball-ended shafts | yes | 3.8 h | 24 g | grey, paint the cockpit and seat |
| [03](plates/plate_03_C.stl) | right body half | yes | 2.5 h | 19 g | black or graphite |
| [04](plates/plate_04_C.stl) | left body half | yes | 2.4 h | 19 g | black or graphite |
| [05](plates/plate_05_D.stl) | rear sphere | yes | 11.7 h | 76 g | black |
| [06](plates/plate_06_D.stl) | front sphere | yes | 11.0 h | 71 g | black |
| [07](plates/plate_07_E.stl) | rider | yes | 9.5 h | 73 g | light grey |
| [08](plates/plate_08_P.stl) | pins, shafts, gears, hubs, pedals, stand, fit test | no | 5.2 h | 28 g | grey, best in PETG or strong PLA |

![The eight plates](docs/images/plates.jpg)

## Documents

- [Assembly guide](docs/assembly.md) with a drawing for each step
- [Parts list](docs/parts.md)
- [Design report R21](docs/R21-print-model-v7.1.md): calculations, differences from the full-size design, tests and limits
- [Version 7 of the full-size design](https://github.com/orbike-me/docs/blob/main/reports/R18-version-7.md)

## Earlier versions

| Print model | Parts | Drive | Files |
| --- | --- | --- | --- |
| **Version 7.1**, current | 102 parts on 8 plates | gears and three shafts, 4.11 wheel turns per crank turn, ratchets in the rear wheels | this page |
| Version 6 | 88 parts on 7 plates | crown gear and one shaft, 1.43 wheel turns per crank turn, no freewheel | [`v6` branch](https://github.com/orbike-me/orbike-3d-print/tree/v6) |

Version 6 is easier to build: it has fewer small gears, and its cranks need about a third of the force. Its spheres end 2 mm lower. The outside, the scale and the printing time are nearly the same. Nobody has printed either model yet.

Versions 1 to 5 of the vehicle have no print model. Their [design reports](https://github.com/orbike-me/docs/blob/main/reports/README.md) show how the design changed.

## Contribute

A photo of a failed print helps as much as a perfect one. See the [open tasks](https://github.com/orbike-me/orbike-3d-print/issues) and the [contributing guide](https://github.com/orbike-me/.github/blob/main/CONTRIBUTING.md), or show your print on [Discord](https://discord.gg/kVjJN4uqZz).

**No technical skills?** [Put yourself on an Orbike](https://orbike.me/make-a-film/): make a short film with your own photo, our pictures and your own scene, then [send us the link](https://github.com/orbike-me/orbike-web/issues/new?template=community-film.yml). See our films on [Higgsfield](https://higgsfield.ai/@prcznsk/projects/orbike).

The model is generated by Python scripts for Blender. They will be added here once their comments are translated into English.

## Licence

Copyright (C) 2026 [Visaroy](https://visaroy.com). Full notice: [NOTICE.md](NOTICE.md).

- Model files: [CERN-OHL-S-2.0](LICENSE).
- Texts and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Small parts are a choking hazard. Keep the model away from young children.

<sub>Designed by <a href="https://visaroy.com">Visaroy™</a>. Made with the help of AI, see the <a href="https://github.com/orbike-me/.github/blob/main/AI_POLICY.md">AI policy</a>.</sub>
