# TM171 adapter

Puts a SYD Dynamics TM171 inclination sensor into the second F9P place of an AiO board: the v4.5 and the [V8](../aio-v8/README.md).

![The adapter with its sensor](pictures/assembled.jpg)

It goes into the upper place, *LEFT (ROVER) RelPosNED*. The arrow *FRONT* points to the main plug of the AiO board. If that side looks to the
front of the tractor, the sensor's own direction is right. Otherwise change the axis or the direction of the roll in AgOpenGPS: it has to be
positive when the right side is lower.

## Order it

`TM171-adapter-gerber.zip`, two layers, 1.6 mm, white. The rows of pins are soldered by hand, and so is the green terminal, which is only needed
to lead the sensor out on a cable. The maker can solder the terminal, too: that is what `TM171-adapter-BOM.csv` and `TM171-adapter-CPL.csv` are for.

## How it is held

From below to above: AiO board, spacer, adapter, sensor. Take brass or stainless steel: there is a compass in the sensor.

- **V8 or v4.5 with the printed spacer:** [see there](../spacers/README.md) for its screws and nuts. This is what the pictures show. On the v4.5
  nothing has to be drilled, and nothing may be: a wire runs at one of the places.
- **V8 with metal spacers:** 4 spacers M2, 11 mm, threaded at both ends (if they are hexagonal, 4 mm across at most), 4 screws M2 x 5 from below,
  4 screws M2 x 6 from above.
- **v4.5 without a spacer:** 4 screws M2 x 6 and nuts, which only join the sensor and the adapter.

The 11 mm are right for sockets of 8.5 mm and rows of pins with 2.5 mm of plastic. If yours are others, measure the gap.

1. Put the spacer on the board before it goes into its case.
2. Push the rows of pins into the sockets, lay the adapter on them and on the spacer, and solder them like that.
3. Lay the sensor flat on the adapter and tighten the screws gently.
4. Solder its five contacts at the edge to the adapter: GND, GND, VCC, TX, RX. The ones at the corners are not needed.

If your sensor already has a row of pins, its plastic lifts it by 2.5 mm. Then sleeves of 2.5 mm belong between the adapter and the sensor, and the screws
have to be longer by as much. Without them the screws would bend the board of the sensor.

[Top](pictures/top.jpg) · [underside](pictures/bottom.jpg) · `earlier/` is the version before this one.
Every contact is where it was there, and on the same wire.

> Nobody has built this version yet. The places of the four holes are from the maker's data sheet: print the board 1:1 and lay your sensor on it before you order.
