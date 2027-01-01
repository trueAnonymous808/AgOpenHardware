# The board of the implement box

Makes an ISOBUS implement of a plain one: it switches up to 16 outputs, measures each of them, and talks to the tablet over an ISOBUS cable or a
network cable.

![The board](picture.png)

These are the files to order it with. The drawing for KiCad, the program, the guides and how to join it are in AgOpenOS, in the branch
[implement-box](https://github.com/trueAnonymous808/AgOpenOS/tree/implement-box/implement-box/board).

| File | |
| --- | --- |
| `gerbers.zip` | the board, 200 x 110 mm, four layers |
| `parts-16.csv`, `places-16.csv` | parts and places for 16 outputs |
| `parts-8.csv`, `places-8.csv` | the same for 8 outputs |
| `by-hand.csv` | the parts that are soldered by hand, and the plugs that go into them |

> **An experiment, nobody has made one yet.** A first board nearly always needs a correction. Read
> [what has to be looked at before the first one is ordered](https://github.com/trueAnonymous808/AgOpenOS/tree/implement-box/implement-box/board#before-the-first-one-is-ordered).
