# R21: Version 7.1 as a 1:10 model for 3D printing

*2026-12-24, model version 7.1-1.0.*

**Nobody has printed this model yet.** Every result below comes from the geometry and from a slicer. The fits have to be confirmed with `00_fit_test`.

## What was made

- 102 parts of 70 types on 8 plates. The model is 249 mm long, 68 mm wide and about 156 mm high with the rider.
- The drive is new. It follows the drive of [version 7.1](https://github.com/orbike-me/docs/blob/main/reports/R18-version-7.md): the same path, the same total ratio of 4.11, a shaft through the centre of the lean joint, a motor on the shared axle gear, and one-way clutches in the rear wheels.
- The lower edge of both spheres is 7 mm above the road, like 7 cm in version 7.1.
- The spheres are slightly flattened at the sides, as in version 7.1. Full spheres are planned for version 8.
- The rider is a separate figure in three parts. It sits on one peg, and the seat, grips and pedals are imprinted in it with 0.12 mm of clearance.
- Dowels are Ø3 mm. Press-fit holes are 0.1 mm larger, turning fits 0.5 mm.

![The drive from the cranks to the rear axle, with the near halves of the spheres and body removed](images/drive.jpg)

## The drive

1. **Cranks.** The right crank carries an 18-tooth gear that turns a 7-tooth gear. This pair replaces the chain.
2. **Front bevel gears**, 16 and 10 teeth, in a gearbox that hangs in the body and leans with the rider.
3. **Front shaft** with a ball-and-pin joint at each end. It slides in its cups and follows the lean.
4. **Shaft on the lean axis.** It turns inside the hollow rear pivot, so leaning does not move it off its axis.
5. **Rear shaft** with two more joints. It leads up to the rear axle.
6. **Rear axle.** The pedals drive the axle gear from the front. An identical pinion sits behind it in the place of the motor; it turns, but there is no motor inside. Each rear wheel has a ratchet with two spring pawls.

### Calculations

| Quantity | Version 7.1 | 1:10 model |
| --- | --- | --- |
| Cranks to input shaft | 36/14 = 2.571 | 18/7 = 2.571 |
| Front bevel gears | 32/20 = 1.6 | 16/10 = 1.6 |
| Rear bevel gears | 1 | 10/10 = 1 |
| **Wheel turns per crank turn** | **4.11** | **4.11** |
| Front joint angle, upright | 5.3° | 9.1° |
| Front joint angle at 20° of lean | 6.4° | 10.7° |
| Front joint angle at 35° of lean | 8.5° | 13.9° |
| Rear joint angle | changes with the suspension | 12.8°, constant |
| Length change of the front shaft at 35° | 2.6 mm | 0.43 mm (4.3 mm at full size) |
| Crank movement caused by 35° of lean, wheels standing still | up to 8.5° | up to 8.5°, from the same ratio |

The joint angles are larger than in version 7.1 because printable cups and gears are longer than the scale allows. They take up part of the space between the gearboxes and the lean joint, so the shafts are shorter and steeper. The joints turn freely at all of these angles in the model.

The backlash of each gear pair, measured on the geometry, is 5.7–5.9° for the crank pair, 3.8–3.9° for the front bevel gears and 3.6–3.7° for both rear ones.

The clutch pawls are 0.85 mm thick. A simple beam estimate gives a strain of about 0.3% when they bend, and a drag of about 1.5 Nmm against about 8 Nmm of grip at the wheels. These are estimates, not test results. If a clutch does not work in your material, glue the hub into the wheel.

## Differences from the full-size version 7.1

| Element | Version 7.1 | 1:10 model | Reason |
| --- | --- | --- | --- |
| Crank drive | chain with 36 and 14 teeth | gears with 18 and 7 teeth | a chain this small cannot be printed; the ratio is the same |
| Freewheel | in the small sprocket and in both rear wheels | only in the rear wheels | no room at the small gear |
| Motor | 250 W with its own clutch | housing and pinion only | the model has no electronics |
| Input shaft | under the hull | 7 mm further back (7 cm at full size) and with larger gears | teeth large enough to print |
| Joints | universal joints | ball and pin in a slotted cup | they print in one piece and slide |
| Rear lean lugs | — | about 12 mm further back than the scale gives (12 cm at full size) | room for the longer cups |
| Suspension, battery, controller, parking disc | present | left out | too small, not needed to show the motion |
| Cradle support | roller and carriage on a cam | two hangers and pins in curved slots | same motion with printable parts |
| Steering | cables from the handlebar to the knuckles | ball socket, two gears and a lever under the frame | works while leaning and lifting |
| Dots on the spheres | 1,965 front, 1,959 rear | 828 and 825 dimples, Ø2 × 0.7 mm | at full count the dots would merge with a 0.4 mm nozzle; the grid type is the same |
| Sphere wall | 4 mm | 2 mm, or 20 mm at full size | stiffness, thickened inwards |
| Handlebar, levers, fingers, covers | thinner | at least about 1 mm thick | 0.4 mm nozzle |
| Rider | legs pedal | fixed figure, left pedal up | take it off before turning the pedals or the handlebar |

## What changed from the version 6 print model

| | Version 6 | Version 7.1 |
| --- | --- | --- |
| Parts, types, plates | 88, 58, 7 | 102, 70, 8 |
| Wheel turns per crank turn | 1.43 | 4.11 |
| Drive | crown gear and one shaft | gear pair, two bevel gearboxes and three shafts |
| Freewheel | none | ratchets in the rear wheels |
| Body | one plate | two plates, with a guard ring for the crank gear on the right half |
| Lower edge of the spheres | 5 mm | 7 mm |

The [version 6 model](https://github.com/orbike-me/orbike-3d-print/tree/v6) stays available on the `v6` branch, with its own [report R16](https://github.com/orbike-me/orbike-3d-print/blob/v6/docs/R16-print-model.md).

## Checks

| What | Result |
| --- | --- |
| Watertight meshes after importing the STL files again (70 parts, 8 plates) | 78 of 78 |
| Dimensions after import, and fit on the bed with a 2 mm margin on each side | all match |
| Collisions in 45 positions of lean, steering and cranks, and their combinations | 0 |
| Gear meshing over a full tooth cycle, four pairs | teeth do not cut into each other |
| Shaft joints over a full turn at 0, 20 and ±35° of lean (96 positions) | 0 collisions |
| Direction: cranks forwards turn the wheels forwards | confirmed |
| Direction of the ratchets in both rear wheels | they lock when the axle turns forwards and slip the other way |
| Assembly order: axles, gearbox, body, cradle, shafts, axle modules, spheres, rider | every path is free |
| Taking the front shaft out again | free, if it is tilted by up to 9.6° |
| Slicing in PrusaSlicer 2.9.8, 8 plates and 70 single parts | 78 of 78 sliced |
| Balance without the rider | stands over the whole range of lean |
| Balance with the rider | tips over from about 22°; use the stand (70) for deeper lean |

Collisions were measured as the shared volume of two bodies, with a threshold of 0.02 mm³. The motion between positions was not checked continuously, except for the gears and joints, which were turned in small steps. Balance was calculated with the same density for all parts; 20% infill will change it a little.

PrusaSlicer suggests supports for the steering cup (07) and the steering lever (09). Both have a short bridge over a recess, 6 to 7 mm wide, and are meant to print without supports. Clean the recess with a knife if it sags. The same two parts were in the version 6 model.

PrusaSlicer has no confirmed profile for the Creality Sermoon V1 Pro, so a custom one was used: a 175 × 175 × 165 mm bed, a 0.4 mm nozzle and PLA. The nozzle size is an assumption.

## Not checked yet

- Real fits, the strength of dowels, teeth and pawls, and the friction in the drive. With a ratio of 4.11 the cranks need about three times more force than in the version 6 model.
- Whether the clutches click and hold in real plastic.
- How the surface looks where supports touched it.
- Printing with Creality Print.

---

<sub>Copyright (C) 2026 [Visaroy](https://visaroy.com). Text and pictures: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Design: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt).</sub>
