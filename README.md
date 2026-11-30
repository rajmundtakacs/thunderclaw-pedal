# Thunderclaw pedál

A Thunderclaw torzítópedál reprodukciója KiCad 10-ben. A cél egy megépíthető és bemérhető próbadarab.

## Fájlok

- A [KiCad-munkapéldány](kicad/Thunderclaw.kicad_pro) tartalmazza az aktuális kapcsolási rajzot és NYÁK-tervet.
- A [`source/`](source/) mappában van a kapott `Thunderclaw_2026_11_30` csomag eredeti példánya.

A panel 3D-nézetéhez nyisd meg a [NYÁK-tervet](kicad/Thunderclaw.kicad_pcb), majd válaszd a **View → 3D Viewer** menüpontot. Az alkatrészekhez a KiCad az elérhető 3D-modelleket tölti be.

## Állapot

A munkapéldány Balázs `Thunderclaw_2026_11_30_15_49` változatának NYÁK-tervére épül. Ez javította a C10 és C12 bekötését, valamint a C11 melletti távolságot, és tömörebb vezetősáv-elrendezést hozott. A KiCad 10.0.8 NYÁK-ellenőrzése nulla rövidzárat, nulla bekötetlen kapcsolatot és nulla eltérést jelzett a kapcsolási rajzhoz képest.

Az első erősítőfokozat R3 ellenállása **470 Ω** a visszafejtett kapcsolás alapján. Az LT1054 `OSC` és `VREF` lába szándékosan szabadon marad. A kapcsolásellenőrzés nulla hibát és 35 könyvtári figyelmeztetést jelez. [Aion FX visszafejtett kapcsolási rajz](https://aionfx.com/app/files/schematics/mr-black-thunderclaw-trace-schematic.pdf)

A potméterek felől nézve felül balra a Bass, jobbra a Treble van. Alul balra a Volume (`OUTPUT1`), jobbra a Distortion került. A vezetősávokat az új kiosztáshoz igazítottuk.

A panel mind a négy potmétere **Alpha RV16AF-41-15R1-B50K**, 50 kΩ lineáris, Conrad-cikkszáma `1697975`. Az [Alpha-footprint](kicad/Library.pretty/Potentiometer_Alpha_RV16AF-41.kicad_mod) 5 mm-es lábosztással és három 1,2 mm-es furattal készült. A tengely vetülete a középső lábtól 16 mm-re van. [Gyártói méretrajz](https://www.taiwanalpha.com/downloads?id=95&target=products)

## Hammond 1590N1 doboz

A 49 × 67 mm-es panel a Hammond 1590N1 dobozhoz készült. A gyári rajz 60,21 mm-es belső szélességet ad meg a szerelőlapnál. A tengelyoszlopok 40 mm-re vannak egymástól, így a 17 mm átmérőjű potitestek együtt 57 mm szélesek. Középre igazítva ez névleg 1,6 mm oldaltávolságot ad. [Hammond gyári méretrajz](https://www.hammfg.com/pdf/1590N1.pdf)

A tengelyek helye a NYÁK bal felső sarkától mérve, a potméterek felől nézve.

| Potméter | Bal széltől | Felső széltől |
| --- | ---: | ---: |
| Bass | 4,5 mm | 9,5 mm |
| Treble | 44,5 mm | 9,5 mm |
| Volume | 4,5 mm | 55,5 mm |
| Distortion | 44,5 mm | 55,5 mm |

A dobozbeli paneletolást a lábkapcsoló, a jackek és a tápcsatlakozó helyéhez kell véglegesíteni. A KiCad tíz átmenő furatos pontot jelez az alsó két poti helyigényén belül. A tényleges összeszereléshez ellenőrizni kell a potitestek és a kiálló lábak közötti magasságot.

## Kábelezés és próba

| Panelpont | Bekötés |
| --- | --- |
| `J1` · LED+ | LED anód. A 4,7 kΩ-os előtét a panelen van. |
| `J2` · +9V | A 9 V DC táp pozitív vezetéke. A visszavezetés a közös GND-re kerül. |
| `J3` · SWITCH-GND | A lábkapcsoló LED-et kapcsoló érintkezőjének földpontja. |
| `J4` · IN / `J5` · OUT | Az effekt bemenete és kimenete, a bypass kapcsolón keresztül a jackek jelérintkezőire. |
| `J6` · IN-GND / `J7` · OUT-GND | A bemeneti és kimeneti jack testérintkezői. |

Effekt állásban a 3PDT lábkapcsoló a jackeket a `J4` és `J5` pontokra kapcsolja, és a LED katódját a `J3`-ra köti. Bypass állásban közvetlenül összeköti a jackek jelérintkezőit, és bontja a LED földágát.

Az első bekapcsoláskor a közös GND-hez képest ellenőrizd a `TP1`-en a pozitív, a `TP2`-n a negatív tápfeszültséget. A próbadarabhoz még véglegesíteni kell az alkatrészlistát, valamint a lábkapcsoló és a csatlakozók típusát és dobozbeli helyét. A kapott könyvtártáblák egy külső `3PDT` könyvtárra hivatkoznak, amelynek fájljai hiányoznak a csomagból.
