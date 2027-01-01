# A 23 position plug for a 3D printer

The plug for the big connector of the AiO board (TE AMPSEAL, header 1-776087-1), in parts that an ordinary printer can make. It plugs into the original black header.
**The metal contacts are still bought**: TE 770854-1 (tin) or 770854-3 (gold), one for each wire, crimped.

![The plug beside the header of the board](plug.jpg)

> Nobody has printed it yet. It was compared with the maker's drawings of the header and of the contact. Print `9-trial-socket.stl` and the parts 1, 2 and 4 first and plug them together: this takes two hours and
> shows whether your printer's sizes are right. The trial socket is also a dust cap for the plug.

> **It does not replace the original outdoors.** The original plug is tight against water and proven against heat and shaking, a printed one is neither. Use it in the cab, on the bench or until the original arrives.
> For the wires that feed a motor take the original plug.

## Parts

![All the parts, numbered](parts.jpg)

| | File | What it is | Material |
| --- | --- | --- | --- |
| 1 | `1-body.stl` | body, holds everything | ASA, ABS or PETG |
| 2 | `2-nose.stl` | front part with the 23 holes | ASA, ABS or PETG |
| 3 | `3-lock.stl` | sliding plate that holds all the contacts | ASA, ABS or PETG |
| 4 | `4-latch.stl` | latch; slides in from behind, so it can be changed when it breaks | ASA, ABS or PETG |
| 5 | `5-rear-cap.stl` | presses the wire seal to the body | ASA, ABS or PETG |
| 6 | `6-wire-seal.stl` | seal with two lips round each wire | TPU 95A or softer |
| 7 | `7-ring-seal.stl` | seal between plug and header | TPU 95A or softer |
| 8 | `8-cable-cover-print-two.stl` | cover that holds the cable, in two halves: **print it twice** | ASA, ABS or PETG |
| 9 | `9-trial-socket.stl` | trial socket and dust cap | any of these |

A is the header on the board, K the bought contact. Screws, all countersunk with a cross head, for plastic, no nuts: 8 x 2 x 12 mm (nose and rear cap), 2 x 3 x 16 mm (cable cover).

![The two halves of the cable cover](cable-cover.jpg)

The cable cover has the shape of the maker's 776464-1, and by the maker's drawing it fits the original plug 770680-1 as well. Both halves are the same file.

## Printing

The files lie as they have to be printed; do not turn them. No supports. 0.4 mm nozzle, 0.20 mm layers, four walls for the parts 1 to 5 and 8, the latch solid, a brim for the latch and for the cable cover. No PLA, it goes soft in a hot cab.
Reckoned by Bambu Studio for a P2S with PETG and its ordinary settings: parts 1 to 5 together 1 h 41 min and 19 g, both halves of the cable cover 1 h 3 min and 14 g, trial socket 35 min and 7 g. The seals are about 2 g; TPU prints slower.

## Putting it together

![Section, and the lock open and closed](section.jpg)

1. Pull the ring seal (7) over the front of the body into its groove. Slide the latch (4) into the body from behind.
2. Lay the lock (3) on the front of the body, put the nose (2) over it and fasten it with four screws. Of the two deep notches of the nose, the one on the latch's side is to the right of the middle when you look at the front.
3. Put the wire seal (6) into the rear cap (5), its raised rim towards the body. Do not screw the cap on yet.
4. Push every wire from behind through its hole in the cap and the seal, and only then crimp its contact; a crimped contact can tear the lips. Wire insulation 1.7 to 2.7 mm, wire 0.5 to 1.5 mm².
   Seen from behind, the latch up: the upper row is 1 to 8 from left to right, the middle one 9 to 15, the lower one 16 to 23. A dimple in the cap marks contact 1.
5. Pull the lock down, away from the latch, until it stops: it stands out by 2 mm. Push each contact into the body until it stops, the open side of the crimp up or down, not sideways.
6. Push the lock in until it is flush. Pull at every wire. If the lock does not go in, one of the contacts is not all the way in; with the lock open the plug does not snap into the header either.
7. Slide the cap along the wires to the body and fasten it with four screws. It also keeps the latch in its place.
8. Put the two halves of the cable cover round the plug's rear; each has one screw. Put a tie between the two rims. To hold the wires themselves, lead it through the two slots and round the wires first.

To unplug, lift the latch with a flat screwdriver from behind, under the bridge.

The maker's own rear cover (776464-1) also fits on part 5 if its opening at the latch is made 1 mm wider on each side.

AMPSEAL is a trademark of TE Connectivity. These parts were drawn anew and have nothing to do with the company.
