# UM982 adapter

Puts a WitMotion UM982 receiver (WTRTK-982) into the F9P place of an AiO board: the v4.5 and the [V8](../aio-v8/README.md).

![The adapter with its receiver](pictures/assembled.jpg)

It goes into the lower place, *RIGHT (MOVING BASE) PVT*. Its rows of pins hold it in the AiO board. Four holes of 2.2 mm are
below the receiver's own, for the screws of the [printed parts](../spacers/README.md).

## Order it

`UM982-adapter-gerber.zip`, two layers, 1.6 mm, white. Nothing for the maker to solder: the rows of pins are soldered by hand. Push them into
the sockets of the AiO board, lay the adapter on them, and solder them like that: then everything is straight.

## Heat and hold of the receiver

Small holes under the receiver take its heat to the copper on the underside. It makes little heat (about 0.6 W), so the pad is only an extra
for hot summers:

- **The receiver lies flat on the adapter:** a soft heat pad of 0.5 mm, about 20 x 20 mm. Paste is good here, too, if it does not conduct
  electricity: no silver paste, no liquid metal.
- **The plastic of the row of pins lifts it by 2.5 mm:** a soft pad of 3 mm, or two of 1.5 mm on each other. Paste has to be a thick gap filler here.
  The printed spacer goes around it. There are two ways to screw it together: [all from above, or from both sides](../spacers/README.md).

For example ARCTIC TP-3, strips of 120 x 20 mm, which can be cut with scissors. Put the pad in before you solder the receiver.

**Heat sink on top.** Some sellers add a small aluminium heat sink to the WitMotion receiver, the one in the pictures. It is an extra, too. Clean the chip,
stick the heat sink on in the middle, and keep it about 1 mm away from the two aerial sockets and from the heads of the screws. Bought separately:
20 x 20 mm, 5 to 6 mm high, with its own adhesive; one of 22 mm does not fit between a screw head and an aerial socket. Its top is then about 25 mm
above the AiO board. The size in the pictures (20 x 21 x 5 mm) was measured in the maker's picture, nobody states it.

[Top](pictures/top.jpg) · [underside](pictures/bottom.jpg) · `earlier/` is the version before this one.
Every contact is where it was there, and on the same wire.

> Nobody has built this version yet.
