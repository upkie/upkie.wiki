3D printing project (3MF) files are provided for each part. They include all configuration details (speed, infill, layer height, etc.) required for printing. All parts were printed multiple times with a [Prusa i3 MK3S+](https://www.prusa3d.com/product/original-prusa-i3-mk3s-kit-3/).

Parts should be printed in PETG (which has better impact resistance than PLA) with a 0.2 mm layer height. Infill varies from 15% to 30%, but most of these values are guesstimates that don't come from observing parts breaking after robot falls. The only exception to this is the wheel hub, where there is an explicit infill modifier on the hex coupler connector.

| Part name                     | Infill |
|-------------------------------|--------|
| Back cover (bottom)           | 20% |
| Back cover (top)              | 20% |
| Back plate (bottom)           | 60% |
| Back plate (top)              | 60% |
| Battery shore plug (optional) | 40% |
| Battery stud (left)           | 30% |
| Battery stud (right)          | 30% |
| Bottom plate                  | 40% |
| Face plate                    | 60% |
| Head plate                    | 40%, cones 100% |
| Side plate                    | 60% |
| Stiffener (bottom)            | 20% |
| Stiffener (top)               | 20% |

## 2.1) Torso

Print all torso parts from [3d\_printing/torso](https://github.com/tasts-robots/upkie/tree/main/3d_printing/torso).

<sub>Ask questions about this step in [3D printing discussions](https://github.com/tasts-robots/upkie/discussions/categories/3d-printing).</sub>

## 2.2) Legs

Print all leg parts from [3d\_printing/legs/hollow](https://github.com/tasts-robots/upkie/tree/main/3d_printing/legs/hollow). (Optionally, if you don't mind hanging cables and prefer a lower print time, you can print [wooden leg](https://github.com/tasts-robots/upkie/tree/main/3d_printing/legs/wooden) parts instead.)

<sub>Ask questions about this step in [3D printing discussions](https://github.com/tasts-robots/upkie/discussions/categories/3d-printing).</sub>

## 2.3) Battery stud

1. Solder a red power cable to a battery spring
2. Solder a black power cable to another battery spring
3. Insert the red-cable battery spring inside the battery stud parts mating with the **positive** pole of the battery
4. Same with the black-cable spring inside the part that mates with the **negative** pole
5. Solder the red and black cable into the XT90-S connector
6. Insert two M3x5x4 heat-set inserts in the corresponding holes of each battery stud half
7. Use two M3x8 screws to assemble the two battery stud halves together

TODO: upload pictures.

<sub>Ask questions about this step in [3D printing discussions](https://github.com/tasts-robots/upkie/discussions/categories/3d-printing).</sub>

## 2.4) Heat-set inserts

Check out [Threading 3D Printed Parts: How To Use Heat-Set Inserts](https://hackaday.com/2019/02/28/threading-3d-printed-parts-how-to-use-heat-set-inserts/) if it is your first time with heat-set inserts. Once you're ready, proceed to insert them into the following parts:

| Part               | Insert type (screw x OD x depth) | Number of inserts |
|--------------------|----------------------------------|-------------------|
| Battery stud left  | M3x5x4 | 1 |
| Battery stud right | M3x5x4 | 1 |
| Tibia | M3x5x4 | 4 |
| Femur | M3x5x4 | 4 |

<sub>Ask questions about this step in [3D printing discussions](https://github.com/tasts-robots/upkie/discussions/categories/3d-printing).</sub>

---

**Next: [[3) Raspberry Pi setup]]**
