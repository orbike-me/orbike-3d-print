# R16: Version 6 as a 1:10 model for 3D printing

*2026-12-23, model version 1.1.*

**Nobody has printed this model yet.** Every result below comes from the geometry and from a slicer. The fits have to be confirmed with `00_fit_test`.

## What was made

- 88 parts of 58 types on 7 plates. The model is 249 mm long, 68 mm wide and about 156 mm high with the rider.
- The rider is a separate figure in three parts. It sits on one peg, and the seat, grips and pedals are imprinted in it with 0.12 mm of clearance.
- Each sphere has two halves that go on from the sides of the finished model. The shape is the same as in version 6, slightly flattened at the sides.
- Dowels are Ø3 mm. Press-fit holes are 0.1 mm larger, turning fits 0.5 mm.

## The drive

The cranks turn a crown gear, a pinion and a shaft with a ball joint. The shaft passes through the hollow rear lean pivot to the rear axle, which is why the drive also works while leaning. Version 6 itself uses a generator and an electric motor; this mechanical drive was made for the model first, with gears sized for printing. [Version 7](https://github.com/orbike-me/docs/blob/main/reports/R18-version-7.md) of the full-size design now uses the same principle, with different parts.

## Differences from the full-size version 6

| Element | Version 6 | 1:10 model | Reason |
| --- | --- | --- | --- |
| Dots on the spheres | 1,965 front, 1,959 rear | 847 and 845 dimples, Ø2 × 0.7 mm | at full count the dots would merge with a 0.4 mm nozzle; the grid type is the same |
| Sphere wall | 4 mm | 2 mm, or 20 mm at full size | stiffness, thickened inwards |
| Cradle support | roller and carriage on a cam | two hangers and pins in curved slots | same motion with printable parts |
| Steering | cables from the handlebar to the knuckles | ball socket, two gears and a lever under the frame | works while leaning and lifting |
| Drive | pedals turn a generator, a motor drives the rear axle | pedals turn the rear axle mechanically, no motor | to show pedals that drive the wheels |
| Wheel turns per crank turn | about 4.1 | 1.43 | teeth large enough to print |
| Rear axle | details not designed yet | rigid, no freewheel or differential | simplicity |
| Handlebar, levers, fingers, covers | thinner | at least about 1 mm thick | 0.4 mm nozzle |
| Rider | legs pedal | fixed figure, left pedal up | take it off before turning the pedals or the handlebar |

## Checks

| What | Result |
| --- | --- |
| Watertight meshes after importing the STL files again (58 parts, 7 plates) | 65 of 65 |
| Dimensions after import, and fit on the bed with a 2 mm margin on each side | all match |
| Collisions in 45 positions of lean, steering and cranks, and their combinations | 0 |
| Assembly order: cradle, shaft, axle modules, crank, seat, spheres, rider | every path is free |
| Slicing in PrusaSlicer 2.9.8, 7 plates and 58 single parts | 65 of 65 without errors |
| Balance without the rider | stands over the whole range of lean |
| Balance with the rider | tips over from about 22°; use the stand (70) for deeper lean |

Collisions were measured as the shared volume of two bodies, with a threshold of 0.02 mm³. The motion between positions was not checked continuously. Balance was calculated with the same density for all parts; 20% infill will change it a little.

PrusaSlicer has no confirmed profile for the Creality Sermoon V1 Pro, so a custom one was used: a 175 × 175 × 165 mm bed, a 0.4 mm nozzle and PLA. The nozzle size is an assumption.

## Not checked yet

- Real fits, the strength of dowels and teeth, and the friction in the drive.
- How the surface looks where supports touched it.
- Printing with Creality Print.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
