# Spacers for a 3D printer

![Both spacers in their places](printed-spacers.jpg)

Print them in **PETG or ASA**. No PLA, it goes soft in a hot cab, and nothing with carbon fibre, it conducts electricity. Layers of 0.2 mm,
filled 100 %, no support. Both files lie as they have to be printed.

## `um982-spacer.stl`: under the UM982 receiver

36.1 x 25.2 x 2.6 mm. The row of pins holds the receiver at one end only; this holds its four corners. The open side looks to the row of pins.

- **4 screws M2 x 8 and 4 nuts M2.** The screws go from above through the receiver, the spacer and the adapter, the nuts hold on the underside
  of the adapter. At 2.6 mm the spacer is too low for a screw from each side.
- It lifts the receiver as much as the plastic of its row of pins does.
- A heat pad or paste goes into the middle: a pad of 20 x 20 mm, 3 mm thick, or two of 1.5 mm. Paste has to be a thick gap filler here; the thin
  paste for processors runs out of a gap this high.
- In this order: spacer, pad or paste, receiver, screws, and then solder the pins. Afterwards the spacer does not go in any more.
- It needs the four holes of the present [UM982 adapter](../um982-adapter/README.md); the version in `earlier/` does not have them.

## `tm171-spacer.stl`: under the TM171 adapter

38.8 x 37.8 x 11.0 mm, in place of four metal spacers. Its frame is at the top, below the adapter; the four posts stand on the AiO board.

- **4 screws M2 x 6 from below, 4 screws M2 x 8 from above, 8 nuts M2.** Each post has two slots, open to the outside: push a nut into each of them
  from the side. A drop of glue keeps them there.
- The lower screws come through the V8, the upper ones through the sensor and the adapter. Each can be taken out without the other.
- **On a v4.5, without a hole in the board:** only the upper screws and nuts. The spacer stands on the board, and the pins of the adapter hold it.
- No longer screws: the two of a post could touch each other.

Brass or stainless screws and nuts: there is a compass in the sensor. Tighten them gently.

> Nobody has printed them yet. They were compared with the drawings of the boards and the makers' data sheets.
