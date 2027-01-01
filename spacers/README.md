# Spacers for a 3D printer

![Both spacers in their places](printed-spacers.jpg)

Print them in **PETG or ASA**. No PLA, it goes soft in a hot cab, and nothing with carbon fibre, it conducts electricity. Layers of 0.2 mm,
filled 100 %, no support. Both files lie as they have to be printed.

**No nuts.** The screws go straight into the plastic and cut their thread themselves; the holes are 1.7 mm for that. Both spacers together take
**8 screws M2 x 6 and 4 screws M2 x 8**. Screws made for plastic are best, ordinary M2 ones do as well. Their heads should be about 4 mm wide: the holes
of the UM982 receiver are 3 mm, and a smaller head could slip through. Brass or stainless, because there is a compass in the TM171.

Start them straight and tighten them gently: too much force tears the thread out of the plastic. If one goes in very hard, open the hole with a
drill of 1.7 mm.

## `um982-spacer.stl`: under the UM982 receiver

36.1 x 25.2 x 2.6 mm. The row of pins holds the receiver at one end only; this holds its four corners. The open side looks to the row of pins.

- **4 screws M2 x 6.** Two go in from above, through the receiver, at two opposite corners; they hold the receiver. Two go in from below, through
  the adapter, at the other two corners; they hold the adapter. At 2.6 mm the spacer is too low for two screws in one hole.
- It lifts the receiver as much as the plastic of its row of pins does.
- A heat pad or paste goes into the middle: a pad of 20 x 20 mm, 3 mm thick, or two of 1.5 mm. Paste has to be a thick gap filler here; the thin
  paste for processors runs out of a gap this high.
- In this order: spacer, pad or paste, receiver, screws, and then solder the pins. Afterwards the spacer does not go in any more.
- It needs the four holes of the present [UM982 adapter](../um982-adapter/README.md); the version in `earlier/` does not have them.

## `tm171-spacer.stl`: under the TM171 adapter

37.8 x 36.8 x 11.0 mm, in place of four metal spacers. Its frame is at the top, below the adapter; the four posts stand on the AiO board.

- **4 screws M2 x 6 from below, 4 screws M2 x 8 from above.** The lower ones come through the V8, the upper ones through the sensor and the adapter.
  Each can be taken out without the other.
- **On a v4.5, without a hole in the board:** only the upper screws. The spacer stands on the board, and the pins of the adapter hold it.
- No longer screws: the two of a post could touch each other.

> Nobody has printed them yet. They were compared with the drawings of the boards and the makers' data sheets.
