# AiO V8

An AiO v4.5 Standard board with a second CAN for ISOBUS, its own fuse for the motor driver, and room for a UM982 and a TM171.

![What is what](pictures/parts.jpg)

> **Nobody has built one yet.** The drawing passed all checks. Look at the maker's preview before you order.

## What is new since the v4.5

- **Pins 18 and 19 are the second CAN**: 18 = CAN2 H, 19 = CAN2 L. The program of the Teensy does not use it yet.
- **Two fuses**, small blade fuses in sockets: F1 = the board, 5 A; F2 = the Cytron, 10 A.
- The Cytron gets its 12 V from pin 22, too. No wire has to be soldered for it.
- **TERM 120**: put a jumper on it if the board is at one end of the CAN2 cable, leave it open if it is not.
- The main plug has gold plated pins (TE 1-776087-1). A tin plated pin bears 8 A, a gold plated one 17 A, and the current of the board
  and of the Cytron comes in through one pin now.
- Four holes of 2.4 mm for the screws of the [spacer under the TM171](../spacers/README.md).
- The address pin of the ADS1115 (U20) is connected to ground. On the v4.5 it hung in the air.
- Clearer print, and every lamp has its name.

Everything else is connected as on the v4.5, in the same places.

## The plug

![The 23 pins](pictures/plug.png)

> **A cable made for a v4.5 has the 12 V of the Cytron in pin 18. Take it out before you plug the cable into a V8**, or the 12 V goes to the CAN.

- Pin 22: a wire of 1.5 mm², a thicker one does not go into the contact. Connect the grounds 21 and 23, both.
- Gold plated contacts for the plug of the cable: TE 770854-3. With tin plated ones pin 22 bears only 8 A: take 3 A for F1 and 5 A for F2 then.
- A fuse of 15 A at the battery.
- Pin 20 (12 V out) and pin 7 (LOCK) are fed from the 5 A of F1. Nothing large on them.
- Neither board protects the Cytron against a battery connected the wrong way round. Measure before the first start that plus is on pin 22.

## Order it

`AiO-V8-gerber.zip`, `AiO-V8-BOM.csv` and `AiO-V8-CPL.csv` for the maker. Colour black, 1.6 mm. Bought apart: the two fuses, a jumper of
2.54 mm if you need TERM 120, the contacts for the cable, and the modules you plug in.

The two fuse sockets hook into each other: slide them together first, then press both in at once. Solder the small parts first and the main
plug last. The sockets of the fuses are 16 mm high, and a little more with the fuses in. They fit into a Hammond 1455Q2201 and into the [printed cases](../cases/README.md).

## What can be plugged in

![Eight variants](pictures/variants.jpg)

- The **UM982 adapter** or an F9P goes into the lower place, *RIGHT (MOVING BASE) PVT*. The **TM171 adapter** goes into the upper one,
  *LEFT (ROVER) RelPosNED*. Beside a TM171 no BNO085 is needed.
- **Two F9P** give heading and roll with two aerials. Then there is no room for the TM171.
- An **Ardusimple F9P** needs rows of pins that point down, and its small switch on *5V=INPUT, IOREF=N/C*. Its aerial socket stands out about
  11 mm past the board; the cases have the room.
- The **long UM982EB board** needs another order: solder in the socket H20 (2 x 14, 2.00 mm) yourself, leave out the rows P8, H7, H13 and P6,
  which are in its way, and join the two points *solder for UM982 5V* on the underside.
- With a **Keya motor** the Cytron stays away, and F2 can stay empty.
- An **ADS1115 module** is only for a board without the chip U20. Both together answer to the same address and disturb each other.
- **BYNAV_ONLY** (U16) is a supply for ByNav receivers. It sits where one of the four new holes is, so the printed
  spacer does not fit beside it: take metal ones on the other three holes then.

The TM171 has not been tried on a tractor with this board. At the first start look in AgOpenGPS: the heading grows in a right turn, and the
roll is positive when the right side is lower.

[From behind](pictures/back.jpg) · [without the modules](pictures/bare.jpg) · [top](pictures/top.jpg) · [underside](pictures/bottom.jpg)
