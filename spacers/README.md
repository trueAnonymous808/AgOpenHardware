# Spacers for a 3D printer

Print them in **PETG or ASA**. No PLA, it goes soft in a hot cab, and nothing with carbon fibre, it conducts electricity. Layers of 0.2 mm,
filled 100 %, no support. The files lie as they have to be printed.

**No nuts.** The screws go straight into the plastic and cut their thread themselves; where they bite, the holes are 1.7 mm. Which screws
you need stands at each part below. Screws made for plastic are best, ordinary M2 ones do as well. Their heads should be about 4 mm wide: the holes
of the UM982 receiver are 3 mm, and a smaller head could slip through. Brass or stainless, because there is a compass in the TM171.

Start them straight and tighten them gently: too much force tears the thread out of the plastic. If one goes in very hard, open the hole with a
drill of 1.7 mm.

## For the UM982 receiver: take one of the two ways

![Both ways for the UM982](um982.jpg)

The row of pins holds the receiver at one end only; both ways hold its four corners. They need the four holes of the present
[UM982 adapter](../um982-adapter/README.md); the version in `earlier/` does not have them.

### Way 1: all the screws from above

Print `um982-1-spacer.stl` (36.1 x 25.2 x 2.6 mm, between receiver and adapter) and `um982-1-plate.stl` (36.1 x 25.2 x 5.0 mm, below the adapter).
The better one if nothing speaks for the other: each screw holds in almost 4 mm of plastic, in way 2 only in 2 mm.

- **4 screws M2 x 10, all from above** (12 mm fits, too): through the receiver, the spacer and the adapter into the plate. No screw from below.
- The holes of this spacer are 2.4 mm, the screws only pass through them. They bite into the plate.
- The thick corners of the plate look down, to the AiO board; about 6 mm stay free below it.
- In this order: spacer, pad or paste, receiver, plate from below, screws, and then solder the pins.
- The plate is less than 1 mm away from the nearest pin, and a soldering iron melts it. Solder two pins in the middle first, take the plate off, solder the others,
  and put the plate back.
- To take it apart later, pull the adapter out of the AiO board first. Otherwise the plate falls onto the board.

### Way 2: two screws from above, two from below

Print `um982-2-spacer.stl` only (36.1 x 25.2 x 2.6 mm, between receiver and adapter).

- **4 screws M2 x 6**, no longer ones. Two go in from above, through the receiver, at two opposite corners; they hold the receiver. Two go in from below, through
  the adapter, at the other two corners; they hold the adapter. At 2.6 mm the spacer is too low for two screws in one hole.
- In this order: spacer, pad or paste, receiver, screws, and then solder the pins.

### Both ways

- **Do not mix up the two spacers.** They look the same, but in the one of way 1 a screw finds no hold: its holes are wider.
- The open side looks to the row of pins of the receiver, that of the plate, too.
- The spacer lifts the receiver as much as the plastic of its row of pins does. Once the pins are soldered, it does not go in any more.
- A heat pad or paste goes into the middle: a pad of 20 x 20 mm, 3 mm thick, or two of 1.5 mm. Paste has to be a thick gap filler here; the thin
  paste for processors runs out of a gap this high.

## `tm171-spacer.stl`: under the TM171 adapter

![The spacer under the TM171](tm171.jpg)

37.8 x 36.8 x 11.0 mm, in place of four metal spacers. Its frame is at the top, below the adapter; the four posts stand on the AiO board.

- **4 screws M2 x 6 from below, 4 screws M2 x 8 from above.** The lower ones come through the V8, the upper ones through the sensor and the adapter.
  Each can be taken out without the other.
- **On a v4.5, without a hole in the board:** only the upper screws. The spacer stands on the board, and the pins of the adapter hold it.
- No longer screws: the two of a post could touch each other.

## For the modules on the AiO V8

![The spacers under the Cytron, the BNO085 and two F9P](modules.jpg)

All are 11.0 mm high. Each post takes one screw from below, through the V8, and one from above, through the module.

| File | For | Screws |
| --- | --- | --- |
| `cytron-spacer.stl`, **print two** | Cytron MD13S, one under each long side | 8 x M2.5 x 6 |
| `bno085-spacer.stl` | BNO085 | 8 x M2 x 6 |
| `ads1115-spacer.stl` | a separate ADS1115 module | 4 x M2 x 6 |
| `f9p-spacer.stl`, one for each | Ardusimple F9P, in either place | 4 x M2.5 x 6 |

- The holes are 1.7 mm for M2 and 2.1 mm for M2.5.
- No M3 for the Cytron and the F9P: its head would lie on one of their parts.
- The Teensy has no holes, and the long UM982EB board is held by its own socket; there are no spacers for them.

> Nobody has printed them yet. They were compared with the drawings of the boards and the makers' data sheets.
