# Implementáció

A teljes rendszert Docker segítségével lehet a legegyszerűbben futtatni, az egyes részek külön konténerekben szeparáltan futnak, külön alhálózaton, így minden mástól el vannak szigetelve.

Felépítés:
* Frontend: Angular-ban készült
* Backend: Spring Boot-ban készült
* Adatbázis: MySQL

A Docker-es környezetben a rendszert kívülről csak meghatározott elérési utakon lehet elérni, hogy esetleges támadás esetén ne lehessen hozzáférni semmi olyanhoz amit nem publikáltunk a külvilág felé. Ez egy API gateway (Traefik) segítségével van megoldva, ami csak a /api/* kéréseket továbbítja a backend felé, a / kérésre az index.html-t adja vissza és csak a /*.css, /*.js, /*.ico, /*.html és /assets/* utakon érhető el a statikus fájlokat kiszolgáló szerver, minden másra 404-es hibát küld vissza.
A Traefik, Spring-es backend és a statikus szerver egy belső hálózaton osztozik, továbbá a Spring-es szerver és az adatbázis egy másikon is, így biztosítva hogy az adatbázist ne is érjék el más komponensek, ezzel ki van zárva az is, hogy az API gateway-en keresztül bármi módon hozzáférjenek.

## Futtatás

Ha csak ki szeretnénk próbálni a rendszert akkor a legegyszerűbb, ha dockerrel futtatjuk a dev verziót. Ekkor a Webshop mappába kell navigálni és kiadni a `docker-compose -f .\docker-compose-dev.yaml up -d` parancsot, a szerver el is fog indulni. Ebben az esetben a backendet maven fogja buildelni majd futtatni. A parser és a frontend build is konténerek által van buildelve.

Ha nem szeretnénk hogy minden újrainduláskor buildeljen a backend akkor a `docker-compose -f .\docker-compose-prod.yaml up -d` parancs kiadására van szökség. Ebben az esetben egy jre-s konténer fogja futtatni az előre buildelt backendet. Itt fontos hogy előtte futtassuk a `mvnw clean package -DskipTests` parancsot, hogy a build-elt backend jar már rendelkezésre álljon.

További infó: [https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/Webshop/README.md](https://github.com/rittakos/KreaTeam-ComputerSecurity/blob/main/Webshop/README.md)

## Backend

A backend Spring Boot felhasználásával készült. A biztonság szempontjából a kontrollerek, servicek és a Spring security felhasználásával készült autentikáció fontos

### Spring security

Az autentikáció és autorizáció Spring security segítségével lett megoldva. A konfigurációban megadott elérési utak elérhetőek bejelentkezés nélkül, minden más automatikusan bejelentkezést igényel. Ezzel biztosított, hogy nem felejtünk el levédeni valami API-t. Az autentikáció és autorizáció JSON Web Token segítségével van megoldva. A tokenben szerepelnek a felhasználó azonosításához szükséges adatok és egy digitális aláírás ami biztosítja, hogy a felhasználói adatokat ne lehessen átírni. Két féle token van, egy rövidbb lejáratú access token ami minden kéréssel elküldésre kerül és egy hosszabb lejáratú refresh token, ami segítségével új token kérhető, ha az access token lejár.

### Kontrollerek

A Spring security támogatja a role alapú autentikációt, ami a rendszernél ki is lett használva. A felhasználóknak vannak role-jaik, ami lehet user vagy admin. A kontrollerek elláthatók @PreAuthorize annotációkkal, amik esetén a spring security ellenőrzi a felhasználó szerepköreit és ha nincs meg a megfelelő akkor el sem jut a hívás a kontrollerhez. Egy példa admin role-ra: `@PreAuthorize("hasRole('ADMIN')")`

### Service-k

A service rétegben már biztosak lehetünk abban a korábbi védelmek miatt, hogy a felhasználó be van lépve és az eléréshez van joga. Itt már csak néhány plusz logika van a hozzáférés ellenőrzésére, példák a teljesség igénye nélkül:
* Törlésnél ellenőrizzük, hogy a felhasználó a saját feltöltését törli-e vagy rendelkezik-e admin joggal, ebben a két esetben megengedett a művelet
* Caff fájl letöltésénél a felhasználó megvásárolta-e a fájlt vagy a sajátja vagy admin

### Parser

A parser dokumentációja itt érhető el: [Parser](https://github.com/rittakos/KreaTeam-ComputerSecurity/wiki/Parser)

Az a beadás óta meg lett változtatva a file adatainak kiírása. Mostmár JSON formátumbe lehet kiírni a standard outputra vagy fileba. Egy példa itt látható:

```
{
        "File": "C:\Projects\KreaTeam-ComputerSecurity\ExampleFiles\1.caff",
        "Creator": "Test Creator",
        "Creation Time": "2020.7.2. 14:50",
        "Animation Count": "2",
        "Duration": "2000",
        "Width": "1000",
        "Height": "667",
        "Captions":
        [
                "Beautiful scenery"
        ],
        "Tags":
        [
                "landscape",
                "sunset",
                "mountains"
        ]
}
```



## Frontend

Frontenden a hozzáféréskezelés szempontjából a user service, api interceptor és a path-okhoz tartozó access guard fontos. Továbbá a regisztrációnál és a fájlok feltöltésénél található input validáció segíti a megfelelő inputok beérkezését. 

### User service

Ebben a service-ben tartjuk számon a belépett felhasználóhoz köthető adatokat. Amikor a felhasználó accessToken-je közelít a lejárathoz, vagy az oldal betöltésekor lejárt, akkor újat kérünk a backend-től a refresh token segítségével. Ha az új token kérés sikertelen (például mert már a refresh token is lejárt, vagy próbálta átírni a token tartalmát) akkor kiléptetjük a felhasználót. A komponensek ettől a service-től kérhetik le a belépett felhasználó adatait és jogait.

### API interceptor

Ez egy http interceptor, ami módosítani tudja a http kéréseket. Amikor kiküldünk egy kérést a backend felé, akkor header-ben beállítja a user service-től lekért access token-t és így továbbítja a kérést a backend felé. Így nem kell a fejlesztőnek minden alkalommal kézzel megadnia ezt, minden automatikusan megy.

### Access guard

A frontend routing-ban megadható egy canActivate paraméter, ami segítségével ellenőrizhetjük, hogy a felhasználó elérheti-e az adott oldalt. Továnni információkat adunk meg a data paraméternél, amik segítségével a guard dolgozik. Az egyik, hogy milyen fajta hozzáférés kell, a másik pedig hogy hova irányítson át a komponens, ha ez nincs meg a felhasználónak. 3 féle hozzáférés lehet:
* requiresLogout: a felhasználó kijelentkezve érheti csak el
* requiresLogin: csak bejelentkezett felhasználó érheti el
* requiresAdmin: csak admin joggal rendelkező felhasználó érheti el

Ha a felhasználó nem felel meg akritéruimnak akkor a redirectTo paraméterben megadott helyre lesz átirányítva.

### Input validációk

A Regisztrációs oldalon minden input mezőt validáció segít. Ennek célja azt segíteni, hogy megfelelő adatok érkezzenek be a rendszerbe. Ha valamilyen validációs szempontnak nem felelnek meg a beérkezett értékek, akkor erről egy felirat tájékoztatja a felhasználót. Ilyen validációk a megfelelő jelszó, felhasználó név és név hosszúság, illetve a megfellelő email cím formátum ellenőrzése. Valamint a mezők kötelezővé tétele, így nem marad ki olyan adat, amelyre szükség van a későbbi felhasználás szempontjából.
A Regisztrációs oldal mellett a Fájlok feltöltése oldalon is megtalálható validáció. Itt ami kiemelendő, az a feltöltendő fájlt formátumának ellenőrzése. Mivel a rendszer csak .caff fájlokat fogad el, így más megadott fájl esetén a feltöltés gomb letiltásra kerül, ezzel védve a további rendszereket esetleges kártékony fájloktól. 