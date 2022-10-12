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

