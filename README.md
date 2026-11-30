# Thunderclaw pedál

A Thunderclaw torzítópedál reprodukciója KiCad 10-ben. A cél egy megépíthető és bemérhető próbadarab.

## Próbadarab állapota

**A nyers próbapanel rendelhető a [friss Gerber ZIP-ből](output/thunderclaw-prototipus-gerber.zip).** A panel körvonala 49 × 67 mm, a gyártási csomag 91 galvanizált furatot tartalmaz. A KiCad NYÁK-ellenőrzése nulla rövidzárat, bekötetlen kapcsolatot és kapcsolás–NYÁK eltérést jelzett.

Az első beültetés, a Hammond 1590N1 dobozba illesztés és a működési próba még hátravan. A KiCad ellenőrzésében 30 könyvtári figyelmeztetés maradt. A mechanikai és a feliratozási ellenőrzés mindkét oldalon jelzés nélkül futott le.

## Az első próbadarab lépései

1. **Rendeld meg a nyers NYÁK-ot.** Töltsd fel a ZIP-et a gyártóhoz. A beállítás 49 × 67 mm, 2 rétegű FR-4, 1,6 mm vastagság, oldalanként 35 µm (1 oz) réz. A próbához ólommentes HASL felület választható, gyári beültetés nélkül. A gyártói előnézetben ellenőrizd a panel körvonalát, a furatképet és a két oldalt. [Gerber ZIP](output/thunderclaw-prototipus-gerber.zip)
2. **Próbáld össze a panelt és a dobozt fúrás előtt.** Nyomtasd a sablont 100%-os méretben, és mérd vissza az 50 mm-es jelet. A tényleges potikkal, jackekkel, tápaljzattal, kapcsolóval és LED-lencsével ellenőrizd a panel helyét, a forrasztófülek körüli helyet és hogy a fedél becsukható-e. [1:1 furatsablon](output/pdf/thunderclaw-1590n1-furatsablon.pdf)
3. **Ültesd be az alkatrészeket.** R3 értéke 470 Ω, C7 értéke 1 µF, RLED1 értéke 4,7 kΩ. A C7 és az RLED1 1206-os SMD, a D1 és Z1 SMA. A C10 és C12 a potioldalon, a C11 az alkatrészoldalon fekszik. Ellenőrizd az elkók polaritását és a C10/C12 alatt a helyet és a szigetelést az U3 forrasztásainál. [Alkatrészlista](output/thunderclaw-prototipus-bom.csv) · [Doboz és magasság](#hammond-1590n1-doboz)
4. **Kösd be a doboz alkatrészeit.** A 3PDT, a jackek, a LED és a középnegatív 9 V-os tápaljzat bekötéséhez kövesd a rajzot. Táp nélkül ellenőrizd a polaritást és hogy a +9 V és a GND között nincs tartós rövidzár. [Bekötési és próbalap](output/pdf/thunderclaw-bekotes-es-proba.pdf)
5. **Mérd be és próbáld ki.** Az első bekapcsoláskor mérd meg a GND-hez képest a TP1 pozitív és a TP2 negatív tápfeszültségét. Utána ellenőrizd a bypass és az effekt hangját, a LED-et és mind a négy poti működését. Jegyezd fel a két mért feszültséget és az esetleges mechanikai vagy hangbeli problémákat a következő revízióhoz.

## Fájlok

- A [KiCad-munkapéldány](kicad/Thunderclaw.kicad_pro) tartalmazza az aktuális kapcsolási rajzot és NYÁK-tervet.
- A [`source/`](source/) mappában van a kapott `Thunderclaw_2026_11_30` csomag eredeti példánya.
- A [próbadarab alkatrészlistája](output/thunderclaw-prototipus-bom.csv) tartalmazza a mennyiségeket, a cikkszámokat és a méreteket.
- A [próba-NYÁK gyártási csomagja](output/thunderclaw-prototipus-gerber.zip) tartalmazza a Gerber- és furatfájlokat.
- A [bekötési és próbalap](output/pdf/thunderclaw-bekotes-es-proba.pdf) mutatja a 3PDT füleinek kiosztását és az első méréseket.

A kapott könyvtártáblák egy külső `3PDT` könyvtárra hivatkoznak, amelynek fájljai hiányoznak a csomagból. A lábkapcsoló vezetékkel csatlakozik a panelhez.

A panel 3D-nézetéhez nyisd meg a [NYÁK-tervet](kicad/Thunderclaw.kicad_pcb), majd válaszd a **View → 3D Viewer** menüpontot. A Viewerben a **View → View Bottom** mutatja a potméterek felőli oldalt. Mind a négy Alpha poti a méretrajz alapján készült, egyszerűsített [3D-modellt](kicad/Library.3dshapes/Alpha_RV16AF-41-15R1.wrl) használja.

## A KiCad-terv részletei

A munkapéldány Balázs `Thunderclaw_2026_11_30_15_49` változatának NYÁK-tervére épül. Ez javította a C10 és C12 bekötését, valamint a C11 melletti távolságot, és tömörebb vezetősáv-elrendezést hozott. A terv ellenőrzése KiCad 10.0.8-ban történt.

Az első erősítőfokozat R3 ellenállása **470 Ω** a visszafejtett kapcsolás alapján. Az LT1054 `OSC` és `VREF` lába szándékosan szabadon marad. A kapcsolásellenőrzés nulla hibát és 34 könyvtári figyelmeztetést jelez. [Aion FX visszafejtett kapcsolási rajz](https://aionfx.com/app/files/schematics/mr-black-thunderclaw-trace-schematic.pdf)

A potméterek felől nézve felül balra a Bass, jobbra a Treble van. Alul balra a Volume (`OUTPUT1`), jobbra a Distortion került. A vezetősávokat az új kiosztáshoz igazítottuk.

A panel mind a négy potmétere **Alpha RV16AF-41-15R1-B50K**, 50 kΩ lineáris, Conrad-cikkszáma `1697975`. Az [Alpha-footprint](kicad/Library.pretty/Potentiometer_Alpha_RV16AF-41.kicad_mod) 5 mm-es lábosztással és három 1,2 mm-es furattal készült. A tengely vetülete a középső lábtól 16 mm-re van. [Gyártói méretrajz](https://www.taiwanalpha.com/downloads?id=95&target=products)

### Elrendezés ellenőrzése

A panel elrendezése megfelelő az első próbadarabhoz. A vezetékpadok a peremről elérhetők, a bemenet és a kimenet átellenes oldalon van, és mindkét rétegen van földkitöltés. A töltésszivattyú elkói az U3 körül vannak. Az U1 és U2 tápszűrő kondenzátorai csoportban vannak. A megfelelő tápág legközelebbi 100 nF-os kondenzátora a négy táplábtól légvonalban kb. 11–42 mm-re esik. Az első hangpróbán maximális Distortion mellett is figyeld a háttérzajt és a sípolást. Egy következő revízióban a helyi tápszűrő kondenzátorokat érdemes közvetlenül az erősítők táplábai mellé tenni. [Texas Instruments elrendezési útmutató](https://e2e.ti.com/blogs_/archives/b/precisionhub/posts/the-basics-how-to-layout-a-pcb-for-an-op-amp)

## Próba-NYÁK gyártása

A gyártási csomag 49 × 67 mm-es, kétrétegű, 1,6 mm vastag FR-4 panelhez készült. A névleges rézvastagság oldalanként 35 µm. A ZIP-ben a két rézréteg, a két forrasztásgátló maszk, a két feliratréteg és a körvonal van, valamint a Gerber job és a 91 galvanizált furatot tartalmazó Excellon fájl.

A `D1` és `Z1` csíkos végét az SMA-footprint katódjelölése mutatja. A két vágódióda csíkos végét `K` betű jelöli. A `D2` csíkos vége az `U2`, a `D3` csíkos vége az `R3` felé néz. [KiCad Gerber export](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html#plotting)

Mindkét oldali GND rézkitöltés 0,30 mm-es minimális szélességgel készült. Újratöltés után a KiCad nulla szűk rézkapcsolatot, nulla bekötetlen kapcsolatot és nulla kapcsolás–NYÁK eltérést jelzett. Az SMA diódák és a fekvő C11 miatt a réz- és furatfájlok is frissültek.

## Hammond 1590N1 doboz

A 49 × 67 mm-es panel a Hammond 1590N1 dobozhoz készült. A gyári rajz 60,21 mm-es belső szélességet ad meg a szerelőlapnál. A tengelyoszlopok 40 mm-re vannak egymástól, így a 17 mm átmérőjű potitestek együtt 57 mm szélesek. Középre igazítva ez névleg 1,6 mm oldaltávolságot ad. [Hammond gyári méretrajz](https://www.hammfg.com/pdf/1590N1.pdf)

A tengelyek helye a NYÁK bal felső sarkától mérve, a potméterek felől nézve.

| Potméter | Bal széltől | Felső széltől |
| --- | ---: | ---: |
| Bass | 4,5 mm | 9,5 mm |
| Treble | 44,5 mm | 9,5 mm |
| Volume | 4,5 mm | 55,5 mm |
| Distortion | 44,5 mm | 55,5 mm |

Az [A4-es, 1:1-es furatsablon](output/pdf/thunderclaw-1590n1-furatsablon.pdf) a NYÁK-ot szélességben középre, a doboz felső szélétől 31 mm-re teszi. A kezelőfelületre kerül a négy poti, a 3PDT és a LED lencséje. A két jack és a tápaljzat a felső rövid falra kerül. A sablont 100%-os méretben kell nyomtatni és az 50 mm-es jellel ellenőrizni.

| Dobozra szerelt alkatrész | Típus | Furat vagy kivágás |
| --- | --- | --- |
| Lábkapcsoló | Alpha `SF17020F-0302-21R-L`, forrasztófüles 3PDT | Ø12,2 mm tervezett furat M12 menethez |
| 9 V DC | Kobiconn `163-4302A-E`, 2,1 mm-es csatlakozóhoz | 13,0 mm magas, 12,0 mm széles a két lapolásnál |
| Bemeneti jack | Switchcraft `112BX` (Mouser `502-112BX`), TRS | Ø9,525 mm (3/8″) |
| Kimeneti jack | Switchcraft `111X` (Mouser `502-111X`), TS | Ø9,525 mm (3/8″) |
| LED | VCC `4304H1` piros LED, `CLB_300_CTP` lencse és `SPC_125` távtartó | Ø6,35 mm a lencséhez |

A kivágások a gyártói méretekből, a furatközéppontok a próbadarab elrendezéséből származnak. A vékony Hammond előlaphoz a LED távtartója belülre kerül. Fúrás előtt ellenőrizni kell a csatlakozók forrasztófüleinek és a lábkapcsolónak a helyét a dobozban. [Alpha lábkapcsoló](https://www.taiwanalpha.com/downloads?id=243&target=products), [Kobiconn méretrajz](https://www.mouser.com/datasheet/2/253/Marushin_Electric_KC_301339-3225618.pdf), [Switchcraft 112BX](https://www.switchcraft.com/double-open-circuit-solder-lug-termination/112bx/), [Switchcraft 111X](https://www.switchcraft.com/open-circuit-solder-lug-termination/111x/), [VCC lencse és távtartó](https://vcc.co/wp-content/uploads/products/CLB_300_CTP/datasheet/CLB_300.pdf)

A potioldali `C10` és `C12` elkók fekve kerülnek be. A KiCad 3D-nézetében mindkét 6,3 mm átmérőjű test a Bass és Treble potik felé fekszik. A modell 1,2 mm távolságot feltételez a testek és a NYÁK között. A névleges 10,7 mm-es előlap–NYÁK távolságból így 3,2 mm marad a kondenzátorok felett. Próbaillesztéskor ellenőrizd ezt a helyet, valamint az elkók és az alattuk lévő `U3` forrasztásai közötti távolságot és szigetelést. [Alpha méretrajz](https://www.taiwanalpha.com/downloads?id=95&target=products), [Panasonic C10](https://industrial.panasonic.com/ww/products/pt/aluminum-cap-lead/models/EEAGA1H100), [Jamicon C12](https://jamicon.teapo.com/upload/Capacitor/Series/SH%26S7.pdf)

A `C11` az alkatrészoldalon fekszik az `U3` fölött. A 6,3 × 11,2 mm-es test a modellezett 1,2 mm szerelési hézaggal 7,5 mm-re áll ki a NYÁK síkjától. A pozitív láb a GND-re, a negatív a −VA-ra kerül. [Panasonic C11](https://industrial.panasonic.com/ww/products/pt/aluminum-cap-lead/models/EEUFR1H470)

A Hammond belső magassága névleg 35,3 mm. Az előlap belső síkjától a potioldali NYÁK-felületig a modell 10,7 mm-rel számol. Az 1,6 mm-es NYÁK után így 23,0 mm marad az alkatrészoldaltól a fedélig. A fekvő C11 fölött ebből 15,5 mm marad. A foglalatos IC-kre 10 mm szerelési magassággal számolva a teljes panel az előlap belső síkjától mérve 22,3 mm, így névleg 13,0 mm marad a fedélig. A valódi alkatrészekkel ellenőrizd a foglalatok magasságát, a vezetékíveket és a fedél zárását. [Hammond méretrajz](https://www.hammfg.com/pdf/1590N1.pdf) · [Alpha méretrajz](https://www.taiwanalpha.com/downloads?id=95&target=products) · [TI RC4558](https://www.ti.com/lit/ds/symlink/rc4558.pdf) · [Mill-Max foglalat](https://static6.arrow.com/aropdfconversion/765acc0cf75e6b8680a9f10efdc08ffb22479b45/110-47-308-41-001000.pdf)

A `J1` (LED+), `J2` (+9 V) és `J3` (SWITCH-GND) pad a panel alsó szélén van. A `J4` (IN) és a `J6` (IN-GND) a bemeneti oldal szélén, a Distortion poti felett kapott helyet. Az IN-GND felirat mindkét oldalon 90°-kal elfordítva áll a pad mellett.

## Alkatrészlista

Az Aion FX Taranis BOM-ja érték- és alkatrészreferencia. Balázs a jelút ellenállásait és a legtöbb kis kondenzátort 1206 SMD-re tervezte át. A próbadarab mennyiségei és cikkszámai a KiCad munkapéldányt követik. A C9 10 µF-os értéke megegyezik az eredeti visszafejtett kapcsolás kimeneti csatolókondenzátorának értékével. [Aion FX Taranis projekt](https://aionfx.com/project/taranis-dynamic-distortion/), [eredeti kapcsolás](https://aionfx.com/app/files/schematics/mr-black-thunderclaw-trace-schematic.pdf)

| Alkatrészek | Aion FX Taranis BOM | Thunderclaw KiCad |
| --- | --- | --- |
| Jelút ellenállásai és a legtöbb kis kondenzátor | Lábas ellenállások, fólia- és kerámiakondenzátorok | 1206 SMD |
| C7 | 1 µF fólia | 1 µF, 50 V, 1206 X7R, a C2-vel azonos típus |
| C9 | 1 µF fólia | 10 µF radiális elkó, Ø5 mm, 2 mm lábosztás |
| C10, C11 | Ø5 mm-es elkók | Ø6,3 mm-es footprint, 2,5 mm lábosztás |
| LED-előtét | 10 kΩ (`LEDR`) | 4,7 kΩ, 1206 SMD (`RLED1`) |

A `D1` típusa `SS12` Schottky (20 V, 1 A), a `Z1` típusa `1SMA4742` Zener (12 V). Mindkettő SMA SMD. A `D2` és `D3` DO-41 lábas dióda 7,62 mm-es lábosztással és 1,1 mm-es furatokkal. A felső `C7` 1206-os padja és a Bass poti szomszédos forrasztási padja között a terven legalább 1,1 mm hely van. A `C9` footprintje az 5 mm-es radiális elkóhoz igazodik. [SS12 adatlap](https://services.taiwansemi.com/storage/resources/datasheet/SS12%20SERIES_R2305.pdf) · [1SMA4742 adatlap](https://services.taiwansemi.com/storage/resources/datasheet/1SMA4737%20SERIES_P2102.pdf)

## Kábelezés és próba

| Panelpont | Bekötés |
| --- | --- |
| `J1` · LED+ | LED anód. A 4,7 kΩ-os előtét a panelen van. |
| `J2` · +9V | A középnegatív 9 V DC aljzat külső érintkezője. A középérintkező a közös GND-re kerül. |
| `J3` · SWITCH-GND | A lábkapcsoló LED-et kapcsoló érintkezőjének földpontja. |
| `J4` · IN / `J5` · OUT | Az effekt bemenete és kimenete, a bypass kapcsolón keresztül a jackek jelérintkezőire. |
| `J6` · IN-GND / `J7` · OUT-GND | A bemeneti és kimeneti jack testérintkezői. |

Effekt állásban a 3PDT lábkapcsoló a jackeket a `J4` és `J5` pontokra kapcsolja, és a LED katódját a `J3`-ra köti. Bypass állásban közvetlenül összeköti a jackek jelérintkezőit, és bontja a LED földágát.

A próbadarab külső, stabilizált, középnegatív 9 V DC tápról működik. A bemeneti 112BX Tip érintkezője viszi a jelet, a Sleeve a közös GND-re megy, a Ring szabadon marad. Az első bekapcsoláskor a közös GND-hez képest ellenőrizd a `TP1`-en a pozitív, a `TP2`-n a negatív tápfeszültséget.
