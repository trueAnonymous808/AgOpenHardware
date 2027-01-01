# Cases for a 3D printer

Three cases for the AiO board and a small one for a single UM982 receiver. Print them in **PETG or ASA**. No PLA, it goes soft in a hot cab.
The files lie as they have to be printed; do not turn them.

> Nobody has printed them yet. They were compared with the drawings of the board and with the metal case. Print the [faceplate](../hammond-faceplate/README.md)
> first and hold it against your board: it takes half an hour and shows whether the sizes are right.

The AiO V8 fits into all three with any of its modules (UM982, one or two F9P, the long UM982EB, a separate ADS1115), and so do their [spacers](../spacers/README.md).

## 1. The Hammond shape in one piece

![The one-piece case, the board half pulled out](one-piece.jpg)

`hammond-one-piece.stl`, 128.6 x 55.1 x 227 mm. It has the shape of the metal case, but no joints and no gaps, and its underside is one flat plane. The board slides in from the front, into the second
slot from below, and the faceplate closes it.

## 2. The Hammond shape in parts

![All the parts](parts.jpg)

`hammond-parts/`: the tube, the bottom plate that slides into it, the frame (**print two**) and the rear panel. They go together like the metal ones. Between the tube
and the bottom plate there is a gap of 0.15 mm, or it would not slide in. The two frames stand out 2 mm at the bottom, as on the metal case.

## 3. A case with a lid

![The case with a lid](lidded.jpg)

`lidded/`, 223.6 x 157 x 48.7 mm with its four ears. You get at the board from above without pulling it out.

## Printing

Reckoned by Bambu Studio for a P2S with the 0.4 mm nozzle, Bambu PETG Basic and 0.20 mm Standard.

| File | Time | Weight | |
| --- | --- | --- | --- |
| `hammond-one-piece.stl` | 7 h 24 min | 227 g | no support; stands on its rear, 227 mm high, give it a brim of 5 mm |
| `hammond-parts/tube.stl` | 8 h 16 min | 163 g | no support; brim of 5 mm |
| `hammond-parts/bottom-plate.stl` | 1 h 17 min | 52 g | no support |
| `hammond-parts/end-frame-print-two.stl` | 28 min each | 9 g | **support, only from the build plate** |
| `hammond-parts/rear-panel.stl` | 22 min | 12 g | no support |
| `lidded/box.stl` | 3 h 48 min | 148 g | no support |
| `lidded/lid.stl` | 1 h 54 min | 75 g | no support |
| `um982-box/box.stl` | 50 min | 20 g | no support |

## Screws

All with a cross head, and no nuts: they cut their thread in the plastic. Tighten them gently.

| Case | Screws |
| --- | --- |
| 1 | 4 x #6 x 3/8", countersunk (3.5 x 9.5 mm), the ones that come with the metal case |
| 2 | 8 of the same, four at each end |
| 3 | faceplate 4 x M3 x 8 countersunk, board 4 x M3 x 8 with washers, lid 6 x M3 x 12 countersunk |

The big plug is held to the faceplate by four smaller ones with a pan head, for plastic, 2.5 to 3 mm thick and about 8 mm long.

From the receiver to the faceplate goes a cable of about 20 cm: MMCX right-angle plug to SMA bulkhead socket.

**Heat:** the metal case cools what is in it, a plastic one does not. With a Cytron motor driver inside, feel how warm it gets on the first day.

## A small case for one UM982

![The small case](um982-box.jpg)

`um982-box/`: a WitMotion UM982 receiver with its heat sink, USB at one end, the antenna at the other. There are two places for the antenna socket, one in line with
each MMCX socket of the receiver. A wall of 0.8 mm closes both; drill out the one you need to 7 mm. The cable inside: MMCX right-angle plug to SMA bulkhead socket, 5 to 10 cm.

These are not products of Hammond Manufacturing. The name only says which metal case the shape follows (1455Q2201).
