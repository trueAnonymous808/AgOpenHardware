# AgOpenHardware

**English** · [Magyar](README.hu.md) · [Русский](README.ru.md)

Boards, adapters and 3D printed parts for automatic steering with [AgOpenGPS](https://github.com/trueAnonymous808/AgOpenGPS),
[AgOpenWeb](https://github.com/trueAnonymous808/AgOpenWeb) and [AgOpenOS](https://github.com/trueAnonymous808/AgOpenOS).

![The AiO V8 with both adapters](aio-v8/pictures/front.jpg)

| | What it is | State |
| --- | --- | --- |
| [AiO V8](aio-v8/README.md) | The steering board: an AiO v4.5 with a second CAN for ISOBUS and a fuse each for the board and the motor driver | new, not built yet |
| [UM982 adapter](um982-adapter/README.md) | Puts a WitMotion UM982 receiver into the F9P place of an AiO board | new version, not built yet |
| [TM171 adapter](tm171-adapter/README.md) | Puts a SYD Dynamics TM171 inclination sensor into the second F9P place | new version, not built yet |
| [Spacers](spacers/README.md) | Parts for a 3D printer that hold the receiver, the sensor and the other modules | new, not printed yet |
| [Cases](cases/README.md) | Three cases for the AiO board and a small one for a single UM982, for a 3D printer | new, not printed yet |
| [23 position plug](ampseal-23/README.md) | The plug for the big connector of the AiO board, in parts for a 3D printer | new, not printed yet |
| [Implement box](implement-box/README.md) | Makes an ISOBUS implement of a plain one, up to 16 outputs | an experiment, not built yet |
| [Faceplate](hammond-faceplate/README.md) | The front of a Hammond case for the AiO board, for one or two antennas, as a circuit board or printed | two antennas and printed: new |
| [AiO v4.5](aio-v4.5/) | The earlier modified board | |

> **Not built yet** means: the drawing passed all checks of the design program, but nobody has held one in hand. A first board can need a
> correction. Look at the maker's preview before you order, and order few.

## How to order a board

The files are made for [JLCPCB](https://jlcpcb.com/); other makers take them, too.

1. Upload the file that ends in `-gerber.zip`. Thickness 1.6 mm, two layers (the implement box: `gerbers.zip`, four layers).
2. Choose the colour, it is not in the files: black for the AiO V8, white for the adapters. The print turns white or black by itself.
3. If the maker is to solder the parts on, upload the files that end in `-BOM.csv` and `-CPL.csv`, too.

## The most important points

- **A cable made for the v4.5 has the Cytron's 12 V on contact 18. Take it out before you plug the cable into a V8**, or the 12 V goes onto the CAN.
- The UM982 adapter goes into the lower place (*RIGHT (MOVING BASE) PVT*), the TM171 adapter into the upper one (*LEFT (ROVER) RelPosNED*).
- The TM171 is built up like this, from the bottom: AiO board, spacer, adapter, sensor.
- Print the spacers in PETG or ASA. PLA goes soft in the heat of a cab.

## License

The files in this repository are licensed under the [GNU General Public License v3.0](LICENSE), except the faceplate, which is under the
[CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENSES/CERN-OHL-S-2.0.txt), and the implement box, which is under the
[Apache License 2.0](LICENSES/Apache-2.0.txt).

| Folder | Based on | License |
| --- | --- | --- |
| `aio-v8`, `aio-v4.5` | AiO v4.5 Standard board from [AgOpenGPS-Official/Boards](https://github.com/AgOpenGPS-Official/Boards), modified in 2026 by byTEK | GPL-3.0 |
| `um982-adapter`, `tm171-adapter`, `spacers`, `cases`, `ampseal-23` | | GPL-3.0 |
| `hammond-faceplate` | [WildBuckwheat/AIO-Standard-Hammond-Faceplate](https://github.com/WildBuckwheat/AIO-Standard-Hammond-Faceplate), modified in 2026 and 2027 by byTEK | CERN-OHL-S-2.0 |
| `implement-box` | [AgOpenOS](https://github.com/trueAnonymous808/AgOpenOS) | Apache-2.0 |

The hardware is provided without any warranty.

<pre>
Szia!
Hello!
Привет!

⠀⣠⠀⣾⣇⡀⠀⠀⢩⠁⢠⡄⠒⠈⠉⠀⠀⠀⠀⠁⠁⠐⠂⠠⢍⡑⠒⠤⠄⢀
⠤⠟⢰⣿⣷⠄⠀⠀⠀⠆⠀⢿⣿⣦⣄⠀⠀⠀⠀⠀⠀⠀⠀⠁⠢⢀⠁⠢⣀⣀
⠀⠀⣸⣿⣿⣧⠀⢢⡀⢸⠀⠸⣿⡿⣿⣷⡄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠑⢄⠀⠙
⠀⡰⠙⣿⣿⣿⣧⢸⢡⠌⠂⠤⣿⠇⠀⠙⠻⣦⡀⠀⠀⠐⢄⡀⠀⠀⠀⠀⠡⠀
⢠⠃⠀⠙⢿⣿⠏⠉⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠑⢄⠀⠀⠀⠹⡢⡀⠀⠀⠀⠀
⢸⠀⠀⠀⠀⢩⡶⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⠀⣠⠢⡀⠀⠀⠡⠐⠄⠀⠀⠀
⠈⢆⠀⠀⡔⢡⠁⢀⡤⠔⢒⣲⣿⣷⡒⢒⠖⠃⢰⣷⣷⡕⢄⠀⠀⢃⠈⢆⠀⠀
⠀⢀⡷⠊⠀⠀⢧⠤⢧⣾⡿⡿⢿⠿⣿⣾⡀⠀⢿⡿⣿⠞⣯⠕⠀⡈⡄⠀⢢          Anonymous808
⠒⣧⣤⣀⡀⠀⠰⣓⠀⠀⠉⠙⠓⠊⠀⠛⠀⠀⠈⠙⠃⠠⢿⡒⠀⠈⠁⠀⠈⠑            ByTEK
⠀⠀⠉⠉⠓⢢⠤⣀⠑⢠⡀⠀⠀⠀⠀⠀⠀⠀⠀⠶⣾⣿⣿⠃⠀⠀⠀⠀⠰⠀
⠀⠀⠀⠀⠀⠀⠱⡀⠁⠢⢕⡄⠀⢀⣀⣀⡀⠀⢀⠤⡀⠖⠁⠀⠀⠁⠀⢀⠆⠀
⠀⠀⠀⠀⠀⠀⠀⢃⠀⣠⣾⣿⡤⣾⢷⡦⢀⣈⠉⠉⠀⠀⠀⠀⠀⡇⢀⠎⠀⠀
⠀⠀⠀⠀⠀⠀⠀⡸⠊⠀⠀⠙⠍⠉⣽⢍⠀⠉⠐⢄⠀⠀⠀⠀⡘⣇⠎⠀⠀⠀
⠀⠀⠀⠀⠀⢠⠊⠀⠀⠀⠀⠀⢸⡐⠢⣌⢒⠤⢄⡠⢓⣤⣀⠜⠀⠁⠀⠀⠀⠀
⠀⠀⠀⠀⣰⣧⣤⣼⣤⡤⠤⠒⢉⣡⣀⣆⣹⣖⢋⣠⠼⠚⠉⠲⢄⡀⠀⢀⡀
</pre>
