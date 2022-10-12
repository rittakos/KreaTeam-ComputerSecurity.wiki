A tesztelés három különböző fajtára osztható. A funkcionális tesztelésre, a statikus tesztelésre és a dinamikus tesztelésre. Ezek mindegyike más szempontból ellenőrzi a programo. Más típusú hibákra és sérülékenységekre hivatott felhívni a figyelmet.

## Funkcionális tesztelés

A programrész logikailag helyes működését hivatott igazolni. A tesztelés Unit tesztek formájában fog megvalósulni. Elsorban minél kisebb egységek (függvények elvárt működését ellenőrzik).

Kiszűrhető:
- hibás működések
- memoria kezeléssel kapcsolatos hibák

## Statikus teszteles

A kódot és binárisokat elemzi, futtatás nélkül.

Eszközök:
- Spotbug
- manuálisan, egymás által írt kódot

Kiszűrhető:
- SQL Injection-t lehetővé tevő hiba
- memoriakezelési hibák

## Dinamikus teszteles

Futás közben elemzi a programot

Eszközök:
- AFL
- Valgrind

Kiszűrhető:
- memoriakezelési hibák
- crah-ek

---
Az alábbiakban szeretnénk kicsit kitérni a különálló rétegek tesztelésére.

## C++ parser

Elsősorban olyan hibákra fektetnék a hangsúlyt ami a memóriakezelésből, vagy a file olvasásából ered. Ilyen például a memória szivárgás, a nem kívánt crash-ek, vagy a nem megfelelő bemenetek rossz értelmezése. 

Erre a legjobb eszközök az AFL és a Valgrind. Ezen kívül szeretnénk minél nagyobb százalékát a forráskóddal unit tesztekkel lefedni.

## Backend

Ez a réteg az előzőnél jobban ki van téve a támadásoknak, így itt nagyobb hangsúlyt szeretnénk fektetni ezek védelmének ellenőrzésére. Szeretnénk elkerülni a databse injectionből fakadó hibákat, a jogosulatlan hozzáféréseket és az esetleges crash-eket is.

A leghasznosabb eszközök a spotbugs és ezt is szeretnénk alaposan lefedni unit tesztekkel, a funkcionális hibák elkerülésének érdekében.

## Frontend

Ezt a réteget is szeretnénk unit tesztekkel minél jobban lefedni, ezzel tesztelve a funkcionalitás. Fontos annak a tesztelése is, hogy a felhasználó, csak az elfogadható bemeneteket tudja megadni. Illetve, hogy ne tudjon nem megfelelő jogosultsághoz jutni.

## Általánosságban

Szeretnénk az összes réteget egyben is letesztelni. Itt egyrészt a felhasználóbarát szerkezetre szeretnénk figyelni. Másrészt nagy hangsúly van azon, hogy a felhasználó semmiképp ne férjen hozzá olyan adathoz, amihez nem kéne, ne tudja az adatokat kedve szerint manipulálni és ne tudja elérni, hogy az alkalmazás nem várt módon viselkedjen (crash, lefagyás, stb...)
