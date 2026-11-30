# Thunderclaw pedál

A Thunderclaw torzítópedál reprodukciója KiCad 10-ben. A cél egy megépíthető és bemérhető próbadarab.

## Fájlok

- A [KiCad-munkapéldány](kicad/Thunderclaw.kicad_pro) tartalmazza az aktuális kapcsolási rajzot és NYÁK-tervet.
- A [`source/`](source/) mappában van a kapott `Thunderclaw_2026_11_30` csomag eredeti példánya.

## Állapot

A C10 és C12 beültetési rajza most illeszkedik a vezetősávokhoz. A C11 mellett korrigáltuk a kimeneti sáv távolságát. A KiCad 10.0.8 NYÁK-ellenőrzése ezek után nulla rövidzárat, nulla bekötetlen kapcsolatot és nulla eltérést jelzett a kapcsolási rajzhoz képest.

A potméterek felől nézve felül balra a Bass, jobbra a Treble van. Alul balra a Volume (`OUTPUT1`), jobbra a Distortion került. A vezetősávokat az új kiosztáshoz igazítottuk.

A panel próbadarabhoz készül. A négy `Alps RK163` potméter-footprint ideiglenes. A végleges potméter típusa vagy méretrajza alapján kell elkészíteni a helyes footprintet és ellenőrizni a panel illeszkedését a dobozba. A KiCad még jelez helyigénybeli ütközéseket és könyvtár-, illetve feliratozási figyelmeztetéseket.

Gyártás előtt ellenőrizni kell a tápáramkört és a kapcsolási rajz jelzéseit, véglegesíteni az alkatrészlistát, valamint dokumentálni a lábkapcsoló, a jackek, a LED és a tápcsatlakozó bekötését. A csomag könyvtártáblái külső `3PDT` fájlokra hivatkoznak, amelyek nem szerepelnek a csomagban.
