# AgOpenHardware

[English](README.md) · **Magyar** · [Русский](README.ru.md)

Panelek, adapterek és 3D nyomtatható alkatrészek az automata kormányzáshoz, az [AgOpenGPS](https://github.com/trueAnonymous808/AgOpenGPS),
az [AgOpenWeb](https://github.com/trueAnonymous808/AgOpenWeb) és az [AgOpenOS](https://github.com/trueAnonymous808/AgOpenOS) mellé.

![Az AiO V8 a két adapterrel](aio-v8/pictures/front.jpg)

| | Mi ez | Hol tart |
| --- | --- | --- |
| [AiO V8](aio-v8/README.md) | A kormányzás panelje: AiO v4.5 második CAN-nel az ISOBUS-hoz, külön biztosítékkal a panelnek és a motorvezérlőnek | új, még nem készült el |
| [UM982 adapter](um982-adapter/README.md) | WitMotion UM982 vevő az AiO panel F9P-helyére | új változat, még nem készült el |
| [TM171 adapter](tm171-adapter/README.md) | SYD Dynamics TM171 dőlésérzékelő a másik F9P-helyre | új változat, még nem készült el |
| [Távtartók](spacers/README.md) | Nyomtatható alkatrészek, amik a vevőt, az érzékelőt és a többi modult tartják | új, még nem volt kinyomtatva |
| [Dobozok](cases/README.md) | Három nyomtatható doboz az AiO panelhez, és egy kicsi egyetlen UM982-höz | új, még nem volt kinyomtatva |
| [23-as dugó](ampseal-23/README.md) | Az AiO panel nagy csatlakozójának dugója, darabonként nyomtatható | új, még nem volt kinyomtatva |
| [Munkagép-doboz](implement-box/README.md) | Sima munkagépből ISOBUS-osat csinál, legfeljebb 16 kimenettel | kísérlet, még nem készült el |
| [Előlap](hammond-faceplate/README.md) | Hammond doboz előlapja az AiO panelhez, egy vagy két antennához, NYÁK-ból vagy nyomtatva | a két antennás és a nyomtatott: új |
| [AiO v4.5](aio-v4.5/) | A korábbi módosított panel | |

> **Még nem készült el:** a rajz a tervezőprogram minden ellenőrzésén átment, de kézben még senki nem tartotta. Az első panelen kiderülhet hiba.
> Rendelés előtt nézd át a gyártó előnézetét, és keveset rendelj.

## Hogyan rendelj panelt

A fájlok a [JLCPCB](https://jlcpcb.com/)-hez készültek, de más gyártó is elfogadja őket.

1. Töltsd fel a `-gerber.zip` végű fájlt. Vastagság 1,6 mm, két réteg (a munkagép-doboz: `gerbers.zip`, négy réteg).
2. Válaszd ki a színt, mert az nincs benne a fájlban: az AiO V8 fekete, az adapterek fehérek. A felirat magától fehér vagy fekete lesz.
3. Ha az alkatrészeket is a gyártó ültesse be, töltsd fel a `-BOM.csv` és a `-CPL.csv` végű fájlt is.

## A legfontosabbak

- **A v4.5-höz készült kábelben a 18-as érintkezőn a Cytron 12 V-ja van. Vedd ki, mielőtt a kábelt V8-ra dugod**, különben a 12 V a CAN-re megy.
- Az UM982 adapter az alsó helyre megy (*RIGHT (MOVING BASE) PVT*), a TM171 adapter a felsőre (*LEFT (ROVER) RelPosNED*).
- A TM171 így épül fel, alulról felfelé: AiO panel, távtartó, adapter, érzékelő.
- A távtartókat PETG-ből vagy ASA-ból nyomtasd. A PLA a fülke melegében meglágyul.

A részletes leírások az egyes mappákban vannak, angolul.

## Licenc

| Mappa | Mi alapján | Licenc |
| --- | --- | --- |
| `aio-v8`, `aio-v4.5` | az [AgOpenGPS-Official/Boards](https://github.com/AgOpenGPS-Official/Boards) AiO v4.5 Standard panelje, 2026-ban módosította byTEK | GPL-3.0 |
| `um982-adapter`, `tm171-adapter`, `spacers`, `cases`, `ampseal-23` | | GPL-3.0 |
| `hammond-faceplate` | [WildBuckwheat/AIO-Standard-Hammond-Faceplate](https://github.com/WildBuckwheat/AIO-Standard-Hammond-Faceplate), 2026-ban és 2027-ben módosította byTEK | CERN-OHL-S-2.0 |
| `implement-box` | [AgOpenOS](https://github.com/trueAnonymous808/AgOpenOS) | Apache-2.0 |

A licencek szövege: [GPL-3.0](LICENSE), [CERN-OHL-S-2.0](LICENSES/CERN-OHL-S-2.0.txt), [Apache-2.0](LICENSES/Apache-2.0.txt). A hardverre nincs semmilyen garancia.
