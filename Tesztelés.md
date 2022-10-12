# Tesztelés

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

Elsősorban olyan hibákra fektetnék a hangsúlyt ami a memóriakezelésből, vagy a file olvasásából ered. Ilyen például a memória szivárgás, a nem kívánt crashek, vagy a nem megfelelő bemenetek rossz értelmezése. 

Erre a legjobb eszközök az AFL és a Valgrind. Ezen kívül szeretnénk minél nagyobb százalékát a forráskóddal unit tesztekkel lefedni.

## Backend

Szeretnénk ezt a rlóéteget is alaposan letesztelni. Ez a réteg az előzőnél jobban ki van téve a támadásoknak, így itt nagyobb hangsúlyt szeretnénk fektetni ezek védelmének ellenőrzésére. Szeretnénk elkerülni a databse injectionből fakadó hibákat, a jogosulatlan hozzáféréseket és az esetleges chras-eket is.

A legjobb eszközök a spotbugs és ezt is szeretnénk alaposan lefedni unit tesztekkel, a funkcionális hibák elkerülésének érdekében.

## Frontend

## Összes
