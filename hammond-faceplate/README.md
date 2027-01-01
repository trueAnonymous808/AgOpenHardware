# Faceplate

The front of a Hammond 1455Q2201 case for the AiO board, for one antenna or for two. It also closes the [printed cases](../cases/README.md).

![Both faceplates](faceplates.jpg)

## As a circuit board

| File | |
| --- | --- |
| `Gerber_PCB_AIO_Hammond_Faceplate.zip` | one antenna |
| `Gerber_PCB_AIO_Hammond_Faceplate_2_antenna.zip` | two antennas, 15 mm apart, marked 1 and 2. Everything else is the same |

1.6 mm thick, black. The corner holes are plain and 3.4 mm wide: the head of a countersunk screw stands out about 1.5 mm unless you countersink them.

## Printed

`printed-1-antenna.stl` or `printed-2-antenna.stl`, PETG or ASA, half an hour, no support, the face down. The corner holes are countersunk.

- **Two colours:** open the `-second-colour` file together with it and say yes when the slicer asks whether they are parts of one object.
- **One colour:** print the plate alone, the picture is then sunk into it.
- In front of the three lamps the second colour is only 0.4 mm thick and lets the light through.

> The plate for two antennas and the printed ones have not been made yet.

Based on [WildBuckwheat/AIO-Standard-Hammond-Faceplate](https://github.com/WildBuckwheat/AIO-Standard-Hammond-Faceplate), modified in 2026 and 2027 by byTEK,
[CERN-OHL-S-2.0](../LICENSES/CERN-OHL-S-2.0.txt).
